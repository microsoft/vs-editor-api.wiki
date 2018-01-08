* Feature Team: Editor 	
* Owner: Oleg Tkachenko 
* Document Type: Dev Design Doc 
* Release: 15.6 

This is an update to the original Modern Editor Commanding spec, containing revisions that are necessary to stabilize and adopt modern commanding in VS and VS for Mac.

Major changes to the original spec:
1.	Optional support for chained command handlers
2.	Contained language support (Venus/Razor)
3.	API changes for optimal performance
4.	Custom commands
5.	Cancellability

## Overview

[IOleCommandTarget](https://msdn.microsoft.com/en-us/library/windows/desktop/ms683797(v=vs.85).aspx) is a command dispatching strategy that originated in Windows. The editor uses this interface to build up a chain of IOleCommandTargets. The Visual Studio shell translates keystrokes into commands and sends them to the first command target in our chain. The command is then passed along the chain one command target at a time. Commands often pass through command targets that have no interest in the given command at all.

Handling keystrokes can be a challenge for extenders who aren’t familiar with this interface. The simplest sample I found is located [here on GitHub](https://github.com/SergeyVinyar/VSBookmarks/blob/1cefa5b562d4d4c1d789ed75da71dacdb05ad548/VSBookmarks/CommandFilter.cs). Because extenders are inserting themselves into the editor’s command chain they can slow down every keystroke in Visual Studio without realizing it. There’s another example of handling commands [in PTVS](https://github.com/Microsoft/PTVS/blob/f71df86801f4bb1b75deaff2e874b73442be9c4d/Python/Product/PythonTools/PythonTools/Navigation/EditFilter.cs) worth looking at.

Another downside is that it is difficult for us (the Editor Team) to accurately measure performance in a fine-grained manner. For example, currently we can see that a TypeChar was slow within Roslyn’s command target, but the only way to find out which exactly Roslyn command handler was to blame is to analyze traces, which doesn't scale for dynamic performance diagnostics purposes.

## Goals

We would like to redesign commanding in the Editor with the following goals:
-	Do not require IOleCommandTarget from command handlers
-	It should be possible to reuse command handlers in VS for Mac and EditorTestApp
-	We must be able to measure the performance of individual command handlers
-	We must be able to conditionally disable command handlers
-	We should be able to conditionally cancel command handlers
-	Declarative: Handlers specify exactly which commands they’re interested in
-	Orderable
-	No chaining of command handlers is required (but possible when necessary)
-	Performance must not degrade
-	It’s easy to migrate existing command filters
-	It’s easy to migrate existing Roslyn command handlers

## Non-goals

We have the following non-goals from our redesigned commanding system:
-	We are not trying to entirely replace IOleCommandTarget. It’s expected that customers could still use this interface if they require it. We will start deprecating it though, pushing internal partners towards modern command handlers first.
-	We are not trying to noticeably improve performance of base installs of Visual Studio. Although the chaining is inefficient, most of our internal command targets are good citizens and the chain is not the source of typing delays. 
-	The command handlers will not run on the background thread or asynchronously.

## High level architecture

The modern editor commanding API consists of several components:

#### Command Identifier
A command is uniquely identified by a unique strong name class derived from CommandArgs.

#### Command Binding
A command binding is host specific way to bind command identifiers to host specific commands and shortcuts. For example in VS a command binding maps (guid, id) pair uniquely identifying VS command to a command identifier.

#### Command Handler
A command handler handles one or more commands uniquely identified by command identifiers.

#### Command Handler Service
A command handler service exposes command handlers for a given context (for example editor command handlers for a given text view).

#### Command Target Adapter
A command handler adapter exposes modern editor commanding to a different commanding system, for example IOleCommandTarget based commanding in VS and as such allows inter command system integration (for example whole editor being a single IOleCommandTarget node in VS commanding).

#### CommandArgs
CommandArgs serves as both unique command identifier and a container for command specific arguments.

CommandArgs is an abstract base class all command specific command args derive from:
```
public abstract class CommandArgs
{
}    	
```

EditorCommandArgs is an abstract base class all editor command args derive from. It contains common properties such as target text view and buffer.

```
public abstract class EditorCommandArgs : CommandArgs
{
    public ITextBuffer SubjectBuffer { get; }
    public ITextView TextView { get; }
    public EditorCommandArgs(ITextView textView, ITextBuffer subjectBuffer)
    {
        this.TextView = textView ?? throw new ArgumentNullException(nameof(textView));
        this.SubjectBuffer = subjectBuffer ?? throw new ArgumentNullException(nameof(subjectBuffer));
    }
}
```
Specific CommandArgs types can optionally contain command specific properties, e.g.:

```
public class TypeCharCommandArgs : EditorCommandArgs
{
    public char TypedChar { get; }
    public TypeCharCommandArgs(ITextView textView, ITextBuffer subjectBuffer, char typedChar) : base(textView, subjectBuffer)
    {
        TypedChar = typedChar;
    }
}
```

The editor defines unique CommandArgs types for all common editor commands, but editor extensions can define custom CommandArgs types for custom commands.

Command handlers

ICommandHandler is an empty interface used for MEF export purposes. All command handlers indirectly implement it and 
exported via typeof(ICommandHandler) MEF contract.

```
public interface ICommandHandler
{
}
```

Stated goals contain a conflict between simplicity of implementing a command handler and migrating existing command filters and handlers. On one hand we want to provide a simple way to handle commands, on the other hand there is existing rich command filter/handler ecosystem that was built on top of IOleCommandTarget and requires advanced functionality such as augmenting existing command handlers. Per Roslyn adoption of the modern commanding  (Web view), about half of Roslyn command handlers are standalone handlers handling their own commands. But the rest half of them are handling common commands they don’t exclusively own (typically editor commands like Return or Delete) – in a sense they are customizing/augmenting those commands and implemented using command handler chaining.
To address this dichotomy, modern editor commanding supports 2 similar but distinct kinds of command handlers: simple (ICommandHandler<T>) and chained (IChainedCommandHandler<T>). Simple command handlers are intended for a common case when a command handler handles its own command and has no dependencies on the rest of command handlers. Chained command handlers are intended for advanced cases of customizing/augmenting common commands such Return.
A command handler can handle multiple commands by simply inheriting from multiple ICommandHandler<T> or IChainedCommandHandler<T> where each T represents each command that they handle. A command handler will only be called for commands that it has declared interest in.

A command handler is a singleton across the Visual Studio process. Any state that it stores will be visible when receiving commands from any relevant text view. If state must be associated with a given text view or text buffer, it must be stored on the text view or buffer itself. The state can then be examined by looking at the CommandArgs passed to the handler.

A command handler is exported with metadata containing:
1.	Unique command handler name for ordering purposes
2.	Content types it supports
3.	Text view roles it supports
4.	Ordering relatively to other command handlers
5.	Command identifiers it handles

When a command is invoked or displayed in host UI (such as context menu), command handlers matching file content type, text view role and command identifier are instantiated and ordered into an implicit chain based on their specified order.
CommandState is a struct representing current command state (e.g. whether a command is enabled) as returned by a command handler at a given time:

```
public struct CommandState
{
    /// <summary>
    /// If true, the command state is undetermined and should not be taken into account.
    /// </summary>
    public bool IsUndetermined { get; }

    /// <summary>
    /// If true, the command should be visible and enabled in the UI.
    /// </summary>
    public bool IsAvailable { get; }

    /// <summary>
    /// If true, the command should appear as checked (i.e. toggled) in the UI.
    /// </summary>
    public bool IsChecked { get; }

    /// <summary>
    /// If specified, returns the custom text that should be displayed in the UI.
    /// </summary>
    public string DisplayText { get; }

    public CommandState(bool isAvailable = false, bool isChecked = false, string displayText = null, bool isUndetermined = false)
    {
        this.IsAvailable = isAvailable;
        this.IsChecked = isChecked;
        this.IsUndetermined = isUndetermined;
        this.DisplayText = displayText;
    }

    /// <summary>
    /// A helper singleton representing an available command state.
    /// </summary>
    public static CommandState CommandIsAvailable { get; } = new CommandState(isAvailable: true);

    /// <summary>
    /// A helper singleton representing an unavailable command state.
    /// </summary>
    public static CommandState CommandIsUnavailable { get; } = new CommandState(isAvailable: false);

    /// <summary>
    /// A helper singleton representing an undetermined command state.
    /// </summary>
    public static CommandState Undetermined { get; } = new CommandState(isUndetermined: true);
}
```
When a command is about to be displayed in host UI (such as context menu), command handlers matching file content type, text view role and command identifier are loaded/instantiated and ordered into an implicit chain based on their specified order. Then first handler in this chain is called first to provide current command state. If returned command state indicates the command is available, the command can be executed. For perf reasons a host might prime (load form MEF) all command handlers matching content type and text view role at file open time to minimize the impact of fist call for status of any command. Additionally command handlers can be associated with UI context in VS to avoid loading them in all contexts. That would allow for example to have command handlers targeting C#, but only in WPF App projects. 
When a command is executed, same chain of matching command handlers is formed and first handler is called to execute the command. Simple command handlers indicate whether they handled the command by returning bool value. If a simple command handler has not handled a command, next handler is called then. If a command handler is a chained command handler, it’s fully responsible for calling next handler in case it hasn’t handled the command. In a sense, simple command handlers are wrapped and represented as chained handlers so conceptually the chain consists of chained command handlers, which either return on handling a command or call next handler. Next handlers are wrapped as Action so a chained command handler need not to be concerned why kind if handler next one is.
Command execution context is a container for contextual properties provided by command handler service to individual command handlers, such as current wait context. It’s different from command args in that it’s not related to any command and is owned and provided by the service instead of command owners.
```
namespace Microsoft.VisualStudio.Commanding
{
    /// <summary>
    /// Represents a command execution context, which is setup by command handler service
    /// and provided to each command handler.
    /// </summary>
    public class CommandExecutionContext
    {
        /// <summary>
        /// Creates new instance of the <see cref="CommandExecutionContext"/>.
        /// </summary>
        public CommandExecutionContext(IWaitableUIOperationContext waitContext)
        {
            this.WaitContext = waitContext;
        }

        /// <summary>
        /// Provides a context of executing a command handler on the UI thread, which
        /// enables cancellability, progress indication and allows command handler
        /// to impact the way it's being waited for.
        /// </summary>
        public IWaitableUIOperationContext WaitContext { get; }
    }
}
```
Simple command handler: 
```
/// <summary>
/// Represents a handler for a command associated with specific <see cref="CommandArgs"/>.
/// This is a MEF component part and should be exported as the non-generic <see cref="ICommandHandler"/> with the following
/// attributres:
/// 
/// [Export(typeof(ICommandHandler))]
/// [Name(nameof(ExpandContractSelectionCommandHandler))]
/// [ContentType("text")]
/// [TextViewRole(PredefinedTextViewRoles.PrimaryDocument)]
/// [TextViewRole(PredefinedTextViewRoles.EmbeddedPeekTextView)]
 
/// [Order(Before ="OtherCommandHandler")]   
/// [HandlesCommandArgs(typeof(ExpandSelectionCommandArgs))]
/// class ExpandSelectionCommandHandler : ICommandHandler<ExpandSelectionCommandArgs>
/// </summary>
public interface ICommandHandler<T> : ICommandHandler where T : CommandArgs
{
    /// <summary>
    /// Called to determine the state of the command.
    /// </summary>
    /// <param name="args">The <see cref="CommandArgs"/> arguments for the command.</param>
    /// <returns>A <see cref="CommandState"/> instance that contains information on the availability of the command.</returns>
    CommandState GetCommandState(T args);

    /// <summary>
    /// Called to execute the command.
    /// </summary>
    /// <param name="args">The <see cref="CommandArgs"/> arguments for the command.</param>
    /// <returns>Returns <c>true</c> if the command was handled, <c>false</c> otherwise.</returns>
    bool ExecuteCommand(T args, CommandExecutionContext commandExecutionContext);

    /// <summary>
    /// Gets display name of the command handler used to represent it to the user, for
    /// example when blaming it for delays or used in commanding diagnostics. 
    /// </summary>
    string DisplayName { get; };
}
```
Chained command handlers follow existing Roslyn command handler semantics:
```
/// <summary>
/// Represents a command handler that depends on behavior of following command handlers in the command execution chain
/// formed from same stongly-typed <see cref="ICommandHandler{T}"/>s ordered according to their [Order] attributes.
/// This is a MEF component part and should be exported as the non-generic <see cref="ICommandHandler"/> with the following
/// attributres:
/// 
/// [Export(typeof(ICommandHandler))]
/// [Name(nameof(ExpandContractSelectionCommandHandler))]
/// [ContentType("text")]
/// [Order(Before ="OtherCommandHandler")]   
/// [TextViewRole(PredefinedTextViewRoles.PrimaryDocument)]
/// [TextViewRole(PredefinedTextViewRoles.EmbeddedPeekTextView)]
/// [HandlesCommandArgs(typeof(ExpandSelectionCommandArgs))]
/// internal class MyCommandHandler : IChainedCommandHandler<MyCommandArgs>
/// </summary>
public interface IChainedCommandHandler<T> : ICommandHandler where T : CommandArgs
{
    /// <summary>
    /// Called to determine the state of the command.
    /// </summary>
    /// <param name="args">The <see cref="CommandArgs"/> arguments for the command.</param>
    /// <param name="nextCommandHandler">The next command handler in the command execution chain.</param>
    /// <returns>A <see cref="CommandState"/> instance that contains information on the availability of the command.</returns>
    CommandState GetCommandState(T args, Func<CommandState> nextCommandHandler);

    /// <summary>
    /// Called to execute the command.
    /// </summary>
    /// <param name="args">The <see cref="CommandArgs"/> arguments for the command.</param>
    /// <param name="nextCommandHandler">The next command handler in the command execution chain.</param>
    void ExecuteCommand(T args, Action nextCommandHandler, CommandExecutionContext commandExecutionContext);

    /// <summary>
    /// Gets display name of the command handler used to represent it to the user, for
    /// example when blaming it for typing delays.
    /// </summary>
    string GetDisplayName();
}
```
Sample

With the above types, we can now create command handlers that meet all of the stated design goals. For example, here is a sample command handler that targets the C# content type, and handles Expand/Contract Selection commands:

```
public class ExpandSelectionCommandArgs: EditorCommandArgs
{
    public ExpandSelectionCommandArgs(ITextView textView, ITextBuffer subjectBuffer) : base(textView, subjectBuffer)
    {
    }
}
[Export(typeof(ICommandHandler))]
[Name(nameof(ExpandContractSelectionCommandHandler))]
[ContentType("text" )]
[TextViewRole(PredefinedTextViewRoles.PrimaryDocument)]
[TextViewRole(PredefinedTextViewRoles.EmbeddedPeekTextView)]
[HandlesCommandArgs(typeof(ExpandSelectionCommandArgs))]
[HandlesCommandArgs(typeof(ContractSelectionCommandArgs))]
internal sealed class ExpandContractSelectionCommandHandler
    : ICommandHandler<ExpandSelectionCommandArgs>, ICommandHandler<ContractSelectionCommandArgs>
{
    [ImportingConstructor]
    public ExpandContractSelectionCommandHandler(…)
    {
…
    }

    public CommandState GetCommandState(ExpandSelectionCommandArgs args)
    {
        var storedCommandState = ExpandContractSelectionImplementation.GetOrCreateExpandContractState(
            args.TextView,
            this.EditorOptionsFactoryService,
            this.NavigatorSelectorService);
        return storedCommandState.GetExpandCommandState(args.TextView);
    }

    public CommandState GetCommandState(ContractSelectionCommandArgs args)
    {
        var storedCommandState = ExpandContractSelectionImplementation.GetOrCreateExpandContractState(
            args.TextView,
            this.EditorOptionsFactoryService,
            this.NavigatorSelectorService);
        return storedCommandState.GetContractCommandState(args.TextView);
    }

    public bool ExecuteCommand(ExpandSelectionCommandArgs args, CommandExecutionContext commandExecutionContext)
    {
        var storedCommandState = ExpandContractSelectionImplementation.GetOrCreateExpandContractState(
            args.TextView,
            this.EditorOptionsFactoryService,
            this.NavigatorSelectorService);
        return storedCommandState.ExpandSelection(args.TextView);
    }

    public bool ExecuteCommand(ContractSelectionCommandArgs args, CommandExecutionContext commandExecutionContext)
    {
        var storedCommandState = ExpandContractSelectionImplementation.GetOrCreateExpandContractState(
            args.TextView,
            this.EditorOptionsFactoryService,
            this.NavigatorSelectorService);
        return storedCommandState.ContractSelection(args.TextView);
    }

    public string GetDisplayName()
    {
        return "Expand/Contract selection command handler";
    }
}
```
Walkthrough

Scenario: Customer wants to create simple GoToDefinitionCommandHandler. For source see:
http://source.roslyn.io/#Microsoft.CodeAnalysis.EditorFeatures/GoToDefinition/GoToDefinitionCommandHandler.cs,18

1.	User presses F12 in C# document
2.	Shell translates F12 to pair (VSConstants.VSStd97CmdID, VSConstants.VSStd97CmdID.GotoDefn)
3.	Shell invokes IOleCommandTarget.Exec on primary editor command target
4.	Editor command target translates (Guid, Id) pair to GoToDefinitionCommandArgs
5.	Editor gets all command handlers who 
a.	Have declared interest in GoToDefinitionCommandArgs 
b.	Have specified a CSharp content type or base type (text, any etc.)
c.	Have specified a relevant text view role
6.	Editor orders them according to any [Order] attributes and forms an implicit chain
7.	Editor invokes first handler in the chain.

Why Allow Chaining of Command Handlers

Per Roslyn adoption of the modern commanding  (Web view), about half of all Roslyn command handlers depend on chaining with the following command handlers. One distinctive characteristic of those is that they are targeting common commands they don’t exclusively own (typically editor commands like Return or Delete) – in a sense they are customizing/augmenting those commands. There are 3 kind of dependency:
1.	Some handlers rely on the following chain to enable a command as they don’t have enough information to make that decision on their own.
2.	Some handlers need to perform a post action after following chain have finished handling a command
3.	And in some special cases handlers need to execute following handlers more than once. For example, Roslyn completion typechar command handler needs to let the following handlers to handle the typechar command (including editor built-in typechar command filters like brace completion and buffer operations), then get control back to undo it all, commit a completion and finally let the following handlers handle the typechar again.
Those requirements cannot be satisfied by just ordering handlers or calling handlers by name.
It’s reasonable to assume that a typical language service would have a similar proportion of chained handlers so we cannot realistically claim these are just special cases. These are typical cases for any non-trivial language service so we need to provide first class support for such handlers. Also instead of coming up with 3 different ways to address aforementioned 3 kinds of dependencies, we should just enable then all in a simple manner, by providing IChainedCommandHandler<T> support.

Command Handler Service

Command Handler service exposes command handlers for a given text view and so allows hosts plugin command handlers into host specific command execution. For example in VS editor uses it to plugin command handlers into editor’s command filter.
```
public interface ICommandHandlerServiceFactory
{
    ICommandHandlerService GetService(ITextView textView);
}

/// <summary>
/// The interface used by command handler services to route commands to the correct handlers.
/// </summary>
public interface ICommandHandlerService
{
    /// <summary>
    /// Get the <see cref="CommandState"/> for command handlers of a given command.
    /// </summary>
    /// <param name="contentType">The content type of the buffer for which the command is being queried.</param>
    /// <param name="textViewRoles">The text view roles of the buffer for which the command is being queried</param>
    /// <param name="args">A <see cref="CommandArgs"/> that specifies what kind of command is being queried.</param>
    /// <returns>The command state of the buffer for the given command.</returns>
    CommandState GetCommandState<T>(IContentType contentType, ITextViewRoleSet textViewRoles, T args, Func<CommandState> nextCommandHandler) where T : EditorCommandArgs;

    /// <summary>
    /// Execute a given command on a <see cref="ITextBuffer"/>/<see cref="ITextView"/> pair.
    /// </summary>
    /// <param name="contentType">The content type of the buffer on which the command should be executed.</param>
    /// <param name="textViewRoles">The text view roles of the buffer on which the command should be executed.</param>
    /// <param name="args">The <see cref="CommandArgs"/> containing the <see cref="ITextBuffer"/> and
    /// <see cref="ITextView"/> on which the command should be executed</param>
    /// <returns>Returns <c>true</c> if the command was handled by any <see cref="ICommandHandler"/>, <c>false</c> otherwise.</returns>
    void Execute<T>(IContentType contentType, ITextViewRoleSet textViewRoles, T args, Action nextCommandHandler, CommandExecutionContext commandExecutionContext) where T : EditorCommandArgs;
}
```

Commanding in Venus/Razor scenarios

Current commanding model in Venus/Razor scenario is based on IOleCommandTarget based filtering and IVsContainedLanguage.
 
1.	All commands for an aspx file are handled by a command filter added to the text views’s command chain (call it Venus command filter)
2.	For specific commands, when the caret is positioned in code blocks, Venus command filter routes them to the contained language command filter. This is done via legacy IVsContainedLanguage feature. 
3.	Roslyn implements IVsContainedLanguage and exposes its own IOleCommandTarget that internally dispatches to Roslyn command handlers.
Ideally we would modify Web Tools to use ICommandHandlerService to route commands to Roslyn, but in reality this is hardly feasible due to aspx editor being native and in deep maintenance mode.
The short-term solution is to only modify Roslyn side, without touching aspx or chtml editors. To facilitate that we provide a command handler service adapter component that allows to expose modern command handlers via IOleCommandTarget interface. That adapter is also used in the editor itself (after all the whole editor is just an IOleCommandTarget from VS shell point of view).

```
/// <summary>
/// An adapter that exposes <see cref="ICommandHandlerService"/>s for a given text view via <see cref="IOleCommandTarget"/> interface.
/// </summary>
public interface IVsCommandHandlerServiceAdapter : IOleCommandTarget
{
    /// <summary>
    /// The text view this adapter was created for.
    /// </summary>
    ITextView TextView { get; }

    /// <summary>
    /// A next <see cref="IOleCommandTarget"/> in a command handling chain.
    /// </summary>
    IOleCommandTarget NextCommandTarget { get; }
}

/// <summary>
/// A factory service for creating <see cref="IVsCommandHandlerServiceAdapter"/>s. Such adapters are used to
/// expose <see cref="ICommandHandlerService"/>s for a given text view in <see cref="IOleCommandTarget"/> based
/// commanding intefaces, such as <see cref="IVsContainedLanguage"/>.
/// </summary>
/// <remarks>This is a MEF Component, and should be exported with the following attribute:
/// [Export(typeof(IVsCommandHandlerServiceAdapterFactory))]
/// </remarks>
public interface IVsCommandHandlerServiceAdapterFactory
{
    /// <summary>
    /// Creates an <see cref="IVsCommandHandlerServiceAdapter"/> instance wrapping <see cref="ICommandHandlerService"/> for
    /// a given <see cref="ITextView"/>.
    /// </summary>
    /// <param name="textView">A text view to create <see cref="IVsCommandHandlerServiceAdapter"/> for.</param>
    /// <param name="nextCmdTarget">A next command target to delegate unhandled commands.</param>
    IVsCommandHandlerServiceAdapter CreateCommandHandlerServiceAdapter(ITextView textView, IOleCommandTarget nextCmdTarget);
} 
```

Custom Commands

Adding a new custom command can be broken down to the following tasks: 
1.	Command definition (IDE specific)
For example, in VS this consists of authoring a new command in a vsct file.
2.	Command identification (Cross IDE)
Define a new type derived from CommandArgs or from a known type like EditorCommandArgs that would serve as both command id and a container for a command input arguments.
3.	Provide optional CommandArgs factory (IDE specific)

If command-identifying CommandArgs type has default constructor or derives from a known type such as EditorCommandArgs, it will be instantiated via reflection.
Otherwise, a CommandArgs factory needs to be exported. Such a factory lets create CommandArgs instances using custom logic that utilizes IDE specific command input such as typed char in TypeCharCommandArgs or command arguments when a command is called via Command Window in VS. In VS such a factory gets access to IOleCommandTarget.Exec’s nCmdexecopt and pvaIn arguments.
```
public interface IVsCommandArgsFactory
{
}

public interface IVsEditorCommandArgsFactory<T> : IVsCommandArgsFactory where T : EditorCommandArgs
{
    T CreateCommandArgs(ITextView textView, ITextBuffer subjectBuffer, uint nCmdexecopt, IntPtr pvaIn);
}
```
Here is a sample of a custom CommandArgs that initializes it using command input:
```
[Export(typeof(IVsCommandArgsFactory))]
[Name("Default VS command arguments factory")]
[CommandArgsType(typeof(TypeCharCommandArgs))]
internal class VsEditorCommandArgsFactory :    
     IVsEditorCommandArgsFactory<TypeCharCommandArgs>
{
    public TypeCharCommandArgs CreateCommandArgs(ITextView textView, ITextBuffer subjectBuffer, uint nCmdexecopt, IntPtr pvaIn)
    {
        var typedChar = (char)(ushort)Marshal.GetObjectForNativeVariant(pvaIn);
        return new TypeCharCommandArgs(textView, subjectBuffer, typedChar);
    }
}
```
4.	Command handling (Cross IDE)

Define and export command handler for given command identifier.

5.	Command binding (IDE specific)

Binding of IDE specific command id (guid/id pair in VS for example) to a command identifier is IDE specific functionality.
In VS this is done by exporting [VisualStudioCommandBinding(guid, id, Type)] attribute that maps VS command’s guid/id pair 
to a CommandArgs type, other hosts such as Visual Studio for Mac would need to define its own command binding logic.
```
[Export]
[VisualStudioCommandBinding(VSConstants.CMDSETID.StandardCommandSet2K_string, (uint)VSConstants.VSStd2KCmdID.TYPECHAR, typeof(TypeCharCommandArgs))]
internal static CommandBindingDefinition typeCharCommandBinding; 
```

Cancellability

Even though command handlers are executed synchronously on the UI thread, we would like to bake in an ability for command handler service host to cancel execution of a command handler if needed. A typical scenario is a command handler participating in a typing commands (for example doing some auto formatting on return key) and introducing typing delays due to waiting for some background parsing to complete before it can properly format. If user chooses to cancel it, command handler service would attempt to cancel this command handler execution.
Of course, given that command handlers are being executed synchronously on the UI thread, supporting cancellation would require command handlers to collaborate, there is no way to cancel command handler execution externally.
To facilitate rich interactive cancellability, each command handler is passed its own, not shared with other handlers IWaitableUIOperationContext instance to the Execute method and is expected to honor a request to cancel execution when running potentially long operations. This IWaitableUIOperationContext instance allows a command handler to influence shared wait context by indicating whether an execution can be cancelled, by providing specific message describing long operation and providing progress tracking info. When a command handler execution has completed, message and progress info it provided is discarded, but AllowCancellation state is kept.
```
namespace Microsoft.VisualStudio.Utilities
{
    /// <summary>
    /// Represents a context of executing a waitable operation on the UI thread, which
    /// enables cancellability, progress indication and allows operation
    /// to impact the way it's being waited for.
    /// </summary>
    public interface IWaitableUIOperationContext : IPropertyOwner, IDisposable
    {
        /// <summary>
        /// Cancellation token for cancelling the operation.
        /// </summary>
        CancellationToken CancellationToken { get; }

        /// <summary>
        /// Gets or sets whether the operation can be cancelled.
        /// </summary>
        bool AllowCancellation { get; set; }

        /// <summary>
        /// Gets or sets user readable operation description.
        /// </summary>
        string Description { get; set; }

        /// <summary>
        /// Progress tracker instance to report operation progress.
        /// </summary>
        IProgressTracker ProgressTracker { get; }
    }
}
```
IWaitableUIOperationContext implementation is IDE specific, for example in VS we are using threaded wait dialog based implementation.

Command handler rules of handling a cancellation request

Typical cancellation rules apply to command handlers:
1.	Throw OperationCanceledException (waitContext.CancellationToken.ThrowIfCancellationRequested()) when command handling operation was successfully cancelled
2.	Know when you’ve passed the point of no cancellation. Don’t cancel if you’ve already incurred side-effects that command handler isn’t prepared to revert on the way out that would leave system in an inconsistent state. So if you’ve done some work, and have a lot more to do, and the token is cancelled, you must only cancel when and if you can do so leaving objects in a valid state. This may mean that you have to finish the large amount of work, or undo all your previous work (i.e. revert the side-effects), or find a convenient place that you can stop halfway through but in a valid condition, before then throwing OperationCanceledException. In other words, the command handler service host must be able to recover to a known consistent state after cancelling your work, or realize that cancellation was not responded to and that the caller then must decide whether to accept the work, or revert its successful completion on its own.
3.	Propagate CancellationToken or IWaitContext to all the methods you call that accept one, except after the “point of no cancellation” referred to in the previous point.
4.	Don’t throw OperationCanceledException after you’ve completed the work, just because the token was signaled. Return a successful result and let the command handler service decide what to do next. The caller can’t assume you’re cancellable at a given point anyway so they have to be prepared for a successful result even upon cancellation.
5.	When chained command handler calls next handler and already did some work that require clean up on cancellation, it should either disable cancellation or catch OperationCanceledException thrown by next handlers to perform its cleanup. If a cancellation was requested while next handler was called, but no OperationCanceledException was thrown by following handlers, a chained handler needs to decide whether to cancel its own execution based on rule 2 above.
Recovery from command cancellation
In some scenarios we’d want to recover from command cancellation, for example consider a scenario of a command handler doing auto-formatting on Return command. If the command handler is waiting for parsing to complete before passing control to the editor command handler and user cancels it, we still want editor to handle Return. 
In v1 we will have a simple implementation of the recovery: if command is cancelled successfully, it’s recovered in host specific way. In VS it will be recovered by letting command still be handled by built-in command filters in editor IOleCommandTarget chain (basically skipping command handler service).

Open Questions

1.	Ordering of modern command handlers in the overall editor command chain
The editor maintains its own internal chain of command filters, which dictates the order in which filters and Roslyn command handlers handle commands. Introduction of modern command handlers, migrating command filters and Roslyn command handlers might change this order. The goal is to preserve the order as much as possible.
Typical existing order of execution (top to bottom). Note that this order is following text view typical text view initialization, but extensions can add themselves at #1 later (IVsTextView.AddCommandFilter always adds to the position #1):
0.	Prefix command filter (e.g. Peek)
1.	Language Service command filters (typically added on language service initialization in IVSCodeWindowManager.AddAdornments() callback).
1.1	Roslyn command handlers
1.2	Or Contained language command filter (Venus)
1.2.1	Roslyn command handlers on the secondary buffer
2.	Command filters added via ITextViewCreationListener
3.	Built-in editor command filters: bookmarks, Task List, Brace Completion, Intellisense, Undo
4.	View Adapter itself (editor operations)
The new order of execution, with modern command handlers added to the chain:
0.	Prefix command filter (e.g. Peek)
1.	Language Service command filters (typically added on language service initialization in IVSCodeWindowManager.AddAdornments() callback).
1.1	Roslyn command handlers
1.2	Or Contained language command filter (Venus)
1.2.1	Roslyn command handlers on the secondary buffer
2.	Modern command handlers
3.	Command filters added via ITextViewCreationListener
4.	Built-in editor command filters: bookmarks, Task List, Brace Completion, Intellisense, Undo
5.	View Adapter itself (editor operations)
Then migrating 3rd party command filter to modern command handler will move it up from #3 to #2. Migrating Roslyn command handler will move it down from #1.1 to #2.

2.	Projection

Q: so in the projection buffer case, how subjectBuffer is selected? Will the editor one always create the chain for the surface buffer, and it’s up to that to forward to subject buffers? Or will this chase directly?
Here is an overview of the commanding in projection scenarios before modern commanding is introduced:
1.	Editor command filters by default are not buffer affinitized and exist on text view level. They are added into a text view’s filter chain and called on every command regardless of text view’s buffer graph, caret or selection. It’s a responsibility of a command filter to handle projection scenarios. That’s how Venus/Razor command handling is implemented – a dedicated command filter that knows how to deal with projection and routes commands to contained languages based on caret and selection buffer mapping.
2.	There is special kind of editor command filters, added via IVsTextView3.AddProjectionAwareCommandFilter(). Those filters are called only when text view's caret and selection map cleanly to the view's DataBuffer. Diff’s command filter is the only such filter in VS. (Is it used anywhere else but inline diff view?)
3.	Roslyn command handlers are content type affinitized and called only when text view’s caret can be mapped (down or up) to any buffer of the Roslyn content type. 
4.	In Venus scenario, Venus command filter (see #1) routes commands down to Roslyn command handlers based on its own logic (mapping caret/selection) via IVsContainedLanguage.GetTextViewFilter(). In this case Roslyn command handlers operate on the secondary buffer (as IVsTextBufferCoordinator.GetSecondaryBuffer(text view)).
Requirements for modern editor command handlers support in projection scenarios:
1.	Command handlers are content type affinitized
2.	Command handlers targeting subject buffer content types just work in projection scenario
3.	There is a meaningful order of executing command handlers targeting different content types in projection scenario
4.	Venus/Razor scenario is not broken
5.	Venus/Razor in VS and VS for Mac benefit from editor command handler projection support
Resolution: 
1.	Introduce a concept of “buffer resolver” extensibility point, which, given a text view would be responsible to determine which buffers should a command be routed to. Default implementation will determine affected buffers based on caret position mapping (basically following Razor behavior).
2.	At command execution time construct a dynamic chain of command handlers based on the following inputs: buffer graph trimmed to buffers affected (based on buffer resolvers), content types graph, command handler Order metadata:

For each buffer in the trimmed buffer graph in topological order
	For each content type in the hierarchy of content types of this buffer’s content types ordered from most specific to least specific
		Select command handlers targeting this content type, order by Order metadata







For example, Razor view with caret being inside C# block:
Buffer graph:








	Trimmed buffer graph (based on buffer resolvers):
	



	Ordered graphs: Razor projection, C#, HTML

Ordered buffers and command handlers: 


1. RazorCS	3. CSharp	5. HTML
2. Projection	4. Code	
7. Any	6. Text	
		

3.	IOleCommandTarget deprecation strategy

1.	Incentivize partners and 3rd party extenders to migrate by enabling command handler reuse between VS and VS for Mac.
2.	Update MSDN documentation and samples to use modern command handlers
3.	Add “Editor Custom Command” VSIX item template to VS SDK and so incentivize extenders to use it.
4.	Update IVSTextView.AddCommandFilter() MSDN documentation to indicate it’s obsolete and there is a simple way to handle editor commands.
5.	Do not deprecate IVSTextView.AddCommandFilter(). First – this is IDL defined and there is not simple way to mark it as obsolete. Second - C++ will still like to keep using it.
6.	Push on internal partners to migrate using typing perf and impossibility of fine-grained typing perf diagnostics as reasons.
7.	[P2] Implement automatic shimming of modern command handlers for previous VS versions, ideally by just referencing a Nuget package. Tracked by Task 529883. 

TODO:
1.	Add an ability for command handlers to be UIContext bound in VS. Then we can save on loading them aggressively
