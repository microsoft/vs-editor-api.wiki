# Click here:
[Discussion in the issue](https://github.com/Microsoft/vs-editor-api/issues/9)

---

# Async Completion API walkthrough

**Table of contents:**

* [Basics](#basics)
* [How to implement a language service that participates in async completion API](#how-to-implement-a-language-service-that-participates-in-async-completion-api)
* [How to extend a language with new completion items](#how-to-extend-a-language-with-new-completion-items)
* [How to implement custom sorting and filtering](#how-to-implement-custom-sorting-and-filtering)
* [How to implement the UI](#how-to-implement-the-ui)
* [How to interact with completion](#how-to-interact-with-completion)
* [When completion is available](#when-completion-is-available)
* [Best practices](#best-practices)

# Basics

The API is defined in `Microsoft.VisualStudio.Language` nuget, in the `Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion` namespace.
All helper types are defined in `Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data` namespace.

![image](https://user-images.githubusercontent.com/1673956/39842615-f281077e-539b-11e8-8440-1421f9cbe7fd.png)

Completion in VS uses MEF to discover extensions. Specifically, VS is looking for exports of type `IAsyncCompletionSourceProvider`, `IAsyncCompletionItemManagerProvider`, `IAsyncCompletionCommitManagerProvider` and `ICompletionPresenterProvider`. Each export must be decorated with `Name` and `ContentType` metadata. It may be decorated with `TextViewRoles` and `Order` metadata.

In general, methods named `...Async` are invoked on the background thread and are cancelable. Otherwise, methods are invoked on the UI thread.

# How to implement a language service that participates in async completion API

## IAsyncCompletionSource

Implement [IAsyncCompletionSourceProvider](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSourceProvider) that returns an instance of [IAsyncCompletionSource](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource)

When user interacts with Visual Studio, e.g. by typing, the editor will see if it is appropriate to begin a completion session. We do so by calling [TryGetApplicableSpan](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource-TryGetApplicableSpan-System-Char,Microsoft-VisualStudio-Text-SnapshotPoint,Microsoft-VisualStudio-Text-SnapshotSpan@-). This method is invoked on UI thread while the user is typing, therefore it is important to return promptly. Usually, you just need to make a syntactic check whether completion is appropriate at the given location.

If at least one `IAsyncCompletionSource` returned `true` from `TryGetApplicableSpan`, completion session will start and begin processing on the background thread.

We will attempt to get completion items by asynchronously calling [GetCompletionContextAsync](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource-GetCompletionContextAsync-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger,Microsoft-VisualStudio-Text-SnapshotPoint,Microsoft-VisualStudio-Text-SnapshotSpan,System-Threading-CancellationToken-) where you provide completion items.

This method will be called on all available `IAsyncCompletionSource`s, even if they returned `false` from `TryGetApplicableSpan`.
_This is to accommodate for extensions who wish to add completion items without the need to care about the language's syntax, and potential interference with the main language service._

Items from all sources will be combined and eventually displayed in the UI. The UI will call [GetDescriptionAsync](GetDescriptionAsync) to build tooltips for items you provided.

## IAsyncCompletionCommitManager

Implement [IAsyncCompletionCommitManagerProvider](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManagerProvider) that returns an instance of [IAsyncCompletionCommitManager](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager)

We use this interface to determine under which circumstances to commit (insert the completion text into the text buffer and close the completion UI) a completion item.

When we first create the completion session, we access the [PotentialCommitCharacters](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager-PotentialCommitCharacters) property that returns characters that potentially commit completion when user types them. We access this property, therefore it should return a preallocated array.

Typically, the commit characters include space and other token delimeters such as `.`, `(`, `)`. Don't worry about Tab and Enter, as they are handled separately. If a character is a commit character in some, but not all situations, you must add it to this collection. Characters from available `IAsyncCompletionCommitManager`s are combined into a single collection for the duration of the completion session.

We maintain this list so that editor's completion feature can quickly ignore characters that are not commit characters. If user types a character found in the provided array, Editor will call [ShouldCommitCompletion](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager-ShouldCommitCompletion-System-Char,Microsoft-VisualStudio-Text-SnapshotPoint-) on the UI thread. This is an opportunity to tell whether certain character is indeed a commit character in the given location. In most cases, simply return `true`, which means that every character in `PotentialCommitCharacters` will trigger the commit behavior.

When the completion item is about to be committed, Editor calls [TryCommit](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager-TryCommit-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-ITextBuffer,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem,Microsoft-VisualStudio-Text-ITrackingSpan,System-Char,System-Threading-CancellationToken-) on available `IAsyncCompletionCommitManager`s. This method is also called on UI thread and offers complete access to the `ITextView` and `ITextBuffer`, so that the language service can customize the way text is entered into the buffer. This method returns [CommitResult](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitResult) which provides two pieces of information:

1. `bool` that indicates whether the item was committed - if not, Editor will call `TryCommit` on another `IAsyncCompletionCommitManager`
2. [CommitBehavior](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitBehavior) with instructions for how to proceed. This is used by complicated language services, and it's best to return `None`.

Speaking of complicated language services - `TryCommit` was written for these language services. In most cases, feel free to return [CommitResult.Unhandled](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitResult-Unhandled). When all `IAsyncCompletionCommitManager`s return `CommitResult.Unhandled`, Editor will simply insert the completion item into the text buffer in the appropriate location.

# How to extend a language with new completion items

The async completion API allows you to create extension that adds new completion items, without concerning you with the syntax tree or how to commit the item. These questions will be delegated to the language service. You just need to
implement [IAsyncCompletionSourceProvider](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSourceProvider) that returns an instance of [IAsyncCompletionSource](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource)

When you implement [TryGetApplicableSpan](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource-TryGetApplicableSpan-System-Char,Microsoft-VisualStudio-Text-SnapshotPoint,Microsoft-VisualStudio-Text-SnapshotSpan@-), return false and leave `applicableSpan` as `default`. As long as a single language service returns true and sets the `applicableSpan`, completion will start. Returning `false` does not exclude you from participating in completion!

Implement [GetCompletionContextAsync](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource-GetCompletionContextAsync-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger,Microsoft-VisualStudio-Text-SnapshotPoint,Microsoft-VisualStudio-Text-SnapshotSpan,System-Threading-CancellationToken-) where you provide completion items. They will be added to items from other sources. Implement [GetDescriptionAsync](GetDescriptionAsync) that will provide tooltips for items you provided.

# How to implement custom sorting and filtering

Visual Studio provides standard sorting and filtering facilities, but you may want to provide custom behavior for ContentType and TextViewRoles of your choice.

Implement [IAsyncCompletionItemManagerProvider](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManagerProvider) that returns an instance of [IAsyncCompletionItemManager](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager). Decorate `IAsyncCompletionItemManagerProvider` with MEF metadata `ContentType` and optionally `TextViewRoles` to narrow the scope of your extension.

The completion feature in Visual Studio is represented by `IAsyncCompletionSession` (we'll now call it "Session"). This object is active from the moment completion is "triggered" (see [TryGetApplicableSpan](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource-TryGetApplicableSpan-System-Char,Microsoft-VisualStudio-Text-SnapshotPoint,Microsoft-VisualStudio-Text-SnapshotSpan@-)) until it is Dismissed (pressing Escape or clicking away from completion UI) or until a completion item is Commited. The Session object holds properties that don't drastically change throughout the lifetime of the session: it stores the `ITrackingSpan` where completion is happening, has a reference to the `ITextView` (which may be null in Cascade!) and has a `PropertyBag`.

Immediately after obtaining `CompletionItem`s from `IAsyncCompletionSource`s, the Session calls [SortCompletionListAsync](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager-SortCompletionListAsync-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData,System-Threading-CancellationToken-). Then, the Session calls [UpdateCompletionListAsync](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager-UpdateCompletionListAsync-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData,System-Threading-CancellationToken-) and will do so as long as the user is typing. Both methods are called asynchronously and take similar paremeters which we will cover shortly.

The purpose of `SortCompletionListAsync` is to sort items we received from multiple `IAsyncCompletionSource`s.
`UpdateCompletionListAsync` will receive this sorted list. This is merely a performance improvement so that `UpdateCompletionListAsync` doesn't need to sort.

The purpose of `UpdateCompletionListAsync` is to produce a final list of items to display in the UI, and to provide information on how to display items in the UI. All the information is bundled in [FilteredCompletionModel](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel)

**Important:**

Let's go over the asynchronous computation model.
Suppose user is continuously typing. At every keystroke, we take a reference to the text snapshot in the editor. If we have time, we call `UpdateCompletionListAsync`. If user typed quickly, we won't call `UpdateCompletionListAsync`. Or perhaps user typed (and modified editor's contents) while you were processing `UpdateCompletionListAsync`.

This means that information from `IAsyncCompletionSession` or its reference to `ITextView` may be stale. This is why we maintain an immutable model that stores all important properties of the completion session. We select the relevant bits and put them into second parameter of `SortCompletionListAsync` and `UpdateCompletionListAsync`: [SessionInitialData](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData-#ctor-System-Collections-Immutable-ImmutableArray%7BMicrosoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-CompletionItem%7D,Microsoft-VisualStudio-Text-ITextSnapshot,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-InitialTrigger-) and [SessionInstantenousData](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData) respectively.

We introduced these data transfer objects to keep method signatures short.


# How to implement the UI

Visual Studio provides standard UI, but you may want to create a custom UI for specific ContentType or TextViewRoles. Decorate `ICompletionPresenterProvider ` with MEF metadata to narrow the scope for your UI.

Implement [ICompletionPresenterProvider](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenterProvider) that returns an instance of [ICompletionPresenter](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenter)

This interface represents a class that manages the user interface. When we first show the completion UI, we call the [Open](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenter-Open-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-) method, and subsequently we call the [Update](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenter-Update-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-) method. Both methods accept a single parameter of type [CompletionPresentationViewModel](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel) which contains data required to render the UI. We call these methods on the UI thread.

Notice that completion items are represented by [CompletionItemWithHighlight](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight) - a struct that combines `CompletionItem` and array of `Span`s that should be bolded in the UI.

Completion filters are represented by [CompletionFilterWithState](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState) that combines `CompletionFilter` with two bools that indicate whether filter is available and whether it is selected by the user. As the user types and narrows down the list of completion items, they also narrow down list of completion filters. Unavailable completion filters are not associated with any items that are visible at the moment, and we represent them with dim icons.

The `CompletionFilter` itself has `displayText` that appears in the tooltip, `accessKey` which is bound to a keyboard shortcut and `image` to represent it in the UI.

When user clicks a filter button, create a new instance of `CompletionFilterWithState` by calling [CompletionFilterWithState.WithSelected](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-WithSelected-System-Boolean-), then raise `CompletionFilterChaned` event (**TODO: event's documentation is not available**). Editor will recompute completion items and call `Update` with new data.

When user changes the selected item by clicking on it, call CompletionItemSelected event (**TODO: event's documentation is not available**)

Handling of Up, Down, Page Up and Page Down keys is done on the Editor's side, the UI should not handle these cases. When handling Page Up and Page Down keys, we use the [ICompletionPresenterProvider.ResultsPerPage](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenterProvider-ResultsPerPage) property to select appropriate item.

The completion session depends on the `ICompletionPresenter` to accurately report the state of the UI using the following events:

* `FiltersChanged` that computes new set of items to display after user changed completion filters
* `CompletionItemSelected` that updates the selected item after user clicked it
* `CommitRequested` when user double-clicked an item
* `CompletionClosed` when the UI is closed.

# How to interact with completion

[IAsyncCompletionBroker](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionBroker) is the entry point to the completion feature:

* method [TriggerCompletion](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionBroker-TriggerCompletion-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-SnapshotPoint,System-Char-) is used by VS to trigger a new session
* method [IsCompletionActive](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionBroker-IsCompletionActive-Microsoft-VisualStudio-Text-Editor-ITextView-) lets you can see if there is an active session in a given `ITextView`
* method [GetSession](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionBroker-GetSession-Microsoft-VisualStudio-Text-Editor-ITextView-) gets the active session in a given `ITextView` or returns null.
* method [IsCompletionSupported](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionBroker-IsCompletionSupported-Microsoft-VisualStudio-Utilities-IContentType-) returns whether there are any available `IAsyncCompletionSourceProvider`s for a given `IContentType`.

[IAsyncCompletionSession](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession) exposes the following:

* property `TextView` which is a reference to pertinent text view
    * note its `ITextSnapshot` may be different from what's used during computation. See [SessionInstantenousData](https://github.com/Microsoft/vs-editor-api/wiki/Modern-completion-API#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData) for the correct `ITextSnapshot`.
* property `ApplicableSpan` which tracks span
    1. Whose content is used to filter completion
    1. That will be replaced by committed item
* event `CompletionTriggered` when completion session is triggered
* event `ItemCommitted` when completion commits and closes, 
* event `Dismissed` when completion closes without committing.
* `GetComputedItems` method that blocks to finish computation and returns `ComputedCompletionItems`
* event `ItemsUpdated` that retruns `ComputedCompletionItems` after computation finished.

The `ComputedCompletionItems`, available from `IAsyncCompletionSession.ItemsUpdated` and `IAsyncCompletionSession.GetComputedItems()` stores:
* Items
* Suggestion item
* Currently selected item
* Whether the selected item is a suggestion item

# When completion is available

Prior to starting, completion checks the following:

* `IFeatureService.IsEnabled(PredefinedEditorFeatureNames.Completion)`
    * `IFeatureService` allows features to be disabled per view or per application
    * `IFeatureService` allows a group of features to be disabled, e.g. "disable all popups"
    * Current and planned uses:
        * Inline Rename, for the duration of rename session
        * Multi Caret, until the two features are certified to work together
        * ReSharper, because their hacks to disable a feature don't work with the asynchronous nature of Async Completion

* Is `CompletionAPI` enabled in `IVsExperimentationService`

* `IAsyncCompletionBroker.IsCompletionSupported` checks if there are any 
    * `IAsyncCompletionSourceProvider`s and
    * `IAsyncCompletionItemManager`s for a target content type

# Best practices

### Best practices for completion item source

To minimize number of allocations, create icons and filters once, and use their references in `CompletionItem`. For example:

```
static readonly ImageElement PropertyImage = new AccessibleImageElement(KnownMonikers.Property.ToImageId(), "Property image");
static readonly CompletionFilter PropertyFilter = new CompletionFilter("Properties", "P", PropertyImage);
static readonly ImmutableArray<CompletionFilter> PropertyFilters = new CompletionFilter[] { PropertyFilter }.ToImmutableArray();
```
