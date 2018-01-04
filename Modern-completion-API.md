<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [CompletionContext](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionContext')
  - [#ctor(items,applicableSpan)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-#ctor-System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem},Microsoft-VisualStudio-Text-SnapshotSpan- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionContext.#ctor(System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem},Microsoft.VisualStudio.Text.SnapshotSpan)')
  - [#ctor(items,applicableSpan,availableFilters)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-#ctor-System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem},Microsoft-VisualStudio-Text-SnapshotSpan,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter}- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionContext.#ctor(System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem},Microsoft.VisualStudio.Text.SnapshotSpan,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter})')
  - [#ctor(items,applicableSpan,availableFilters,useSoftSelection,useSuggestionMode,suggestionModeDescription)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-#ctor-System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem},Microsoft-VisualStudio-Text-SnapshotSpan,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter},System-Boolean,System-Boolean,System-String- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionContext.#ctor(System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem},Microsoft.VisualStudio.Text.SnapshotSpan,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter},System.Boolean,System.Boolean,System.String)')
  - [ApplicableToSpan](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-ApplicableToSpan 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionContext.ApplicableToSpan')
  - [AvailableFilters](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-AvailableFilters 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionContext.AvailableFilters')
  - [Items](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-Items 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionContext.Items')
  - [SuggestionModeDescription](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-SuggestionModeDescription 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionContext.SuggestionModeDescription')
  - [UseSoftSelection](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-UseSoftSelection 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionContext.UseSoftSelection')
  - [UseSuggestionMode](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-UseSuggestionMode 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionContext.UseSuggestionMode')
- [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter')
  - [#ctor(displayText,accessKey,icon)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter-#ctor-System-String,System-String,Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ImageMoniker- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter.#ctor(System.String,System.String,Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ImageMoniker)')
  - [AccessKey](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter-AccessKey 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter.AccessKey')
  - [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter.DisplayText')
  - [Icon](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter-Icon 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter.Icon')
- [CompletionFilterChangedEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterChangedEventArgs 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterChangedEventArgs')
  - [#ctor(filters)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterChangedEventArgs-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState}- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterChangedEventArgs.#ctor(System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState})')
  - [Filters](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterChangedEventArgs-Filters 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterChangedEventArgs.Filters')
- [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState')
  - [#ctor(filter,isAvailable)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-#ctor-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter,System-Boolean- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState.#ctor(Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter,System.Boolean)')
  - [#ctor(filter,isAvailable,isSelected)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-#ctor-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter,System-Boolean,System-Boolean- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState.#ctor(Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter,System.Boolean,System.Boolean)')
  - [Filter](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-Filter 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState.Filter')
  - [IsAvailable](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-IsAvailable 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState.IsAvailable')
  - [IsSelected](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-IsSelected 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState.IsSelected')
  - [WithAvailability(availability)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-WithAvailability-System-Boolean- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState.WithAvailability(System.Boolean)')
  - [WithSelected(availability)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-WithSelected-System-Boolean- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState.WithSelected(System.Boolean)')
- [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem')
- [CompletionItemWithHighlight](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight')
  - [#ctor(completionItem)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight-#ctor-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight.#ctor(Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem)')
  - [#ctor(completionItem,highlightedSpans)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight-#ctor-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Text-Span}- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight.#ctor(Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Text.Span})')
  - [Empty](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight-Empty 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight.Empty')
  - [CompletionItem](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight.CompletionItem')
  - [HighlightedSpans](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight-HighlightedSpans 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight.HighlightedSpans')
- [CompletionList](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionList 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionList')
  - [#ctor(items,selectedItemIndex,filters)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionList-#ctor-System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight},System-Int32,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState}- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionList.#ctor(System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight},System.Int32,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState})')
  - [#ctor(items,selectedItemIndex)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionList-#ctor-System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight},System-Int32- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionList.#ctor(System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight},System.Int32)')
  - [Filters](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionList-Filters 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionList.Filters')
  - [Items](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionList-Items 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionList.Items')
  - [SelectedItemIndex](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionList-SelectedItemIndex 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionList.SelectedItemIndex')
- [CompletionPresentation](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionPresentation')
  - [#ctor(items,filters,applicableSpan,useSoftSelection,useSuggestionMode,selectSuggestionMode,selectedItemIndex,suggestionModeItem)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-#ctor-System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight},System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState},Microsoft-VisualStudio-Text-ITrackingSpan,System-Boolean,System-Boolean,System-Boolean,System-Int32,Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionPresentation.#ctor(System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight},System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState},Microsoft.VisualStudio.Text.ITrackingSpan,System.Boolean,System.Boolean,System.Boolean,System.Int32,Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight)')
  - [ApplicableSpan](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-ApplicableSpan 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionPresentation.ApplicableSpan')
  - [Filters](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-Filters 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionPresentation.Filters')
  - [Items](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-Items 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionPresentation.Items')
  - [SelectedItemIndex](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-SelectedItemIndex 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionPresentation.SelectedItemIndex')
  - [SelectSuggestionMode](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-SelectSuggestionMode 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionPresentation.SelectSuggestionMode')
  - [SuggestionModeItem](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-SuggestionModeItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionPresentation.SuggestionModeItem')
  - [UseSoftSelection](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-UseSoftSelection 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionPresentation.UseSoftSelection')
  - [UseSuggestionMode](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-UseSuggestionMode 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionPresentation.UseSuggestionMode')
- [CompletionTrigger](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTrigger')
  - [#ctor(kind,edit)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason,System-String- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTrigger.#ctor(Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTriggerReason,System.String)')
  - [#ctor(kind)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTrigger.#ctor(Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTriggerReason)')
  - [Edit](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger-Edit 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTrigger.Edit')
  - [Kind](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger-Kind 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTrigger.Kind')
- [CompletionTriggerReason](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTriggerReason')
  - [Command](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason-Command 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTriggerReason.Command')
  - [Deletion](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason-Deletion 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTriggerReason.Deletion')
  - [Insertion](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason-Insertion 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTriggerReason.Insertion')
  - [InvokeAndCommitIfUnique](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason-InvokeAndCommitIfUnique 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTriggerReason.InvokeAndCommitIfUnique')
  - [Snippets](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason-Snippets 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTriggerReason.Snippets')
- [IAsyncCompletionBroker](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionBroker')
  - [Commit(view,edit)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-Commit-Microsoft-VisualStudio-Text-Editor-ITextView,System-String- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionBroker.Commit(Microsoft.VisualStudio.Text.Editor.ITextView,System.String)')
  - [Dismiss(view)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-Dismiss-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionBroker.Dismiss(Microsoft.VisualStudio.Text.Editor.ITextView)')
  - [IsCompletionActive(view)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-IsCompletionActive-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionBroker.IsCompletionActive(Microsoft.VisualStudio.Text.Editor.ITextView)')
  - [OpenOrUpdate(view,trigger,trackedEdit,triggerLocation)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-OpenOrUpdate-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger,Microsoft-VisualStudio-Text-ITrackingSpan,Microsoft-VisualStudio-Text-SnapshotPoint- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionBroker.OpenOrUpdate(Microsoft.VisualStudio.Text.Editor.ITextView,Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTrigger,Microsoft.VisualStudio.Text.ITrackingSpan,Microsoft.VisualStudio.Text.SnapshotPoint)')
  - [SelectDown(view)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-SelectDown-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionBroker.SelectDown(Microsoft.VisualStudio.Text.Editor.ITextView)')
  - [SelectPageDown(view)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-SelectPageDown-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionBroker.SelectPageDown(Microsoft.VisualStudio.Text.Editor.ITextView)')
  - [SelectPageUp(view)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-SelectPageUp-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionBroker.SelectPageUp(Microsoft.VisualStudio.Text.Editor.ITextView)')
  - [SelectUp(view)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-SelectUp-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionBroker.SelectUp(Microsoft.VisualStudio.Text.Editor.ITextView)')
  - [ShouldCommitCompletion(view,edit,triggerLocation)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-ShouldCommitCompletion-Microsoft-VisualStudio-Text-Editor-ITextView,System-String,Microsoft-VisualStudio-Text-SnapshotPoint- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionBroker.ShouldCommitCompletion(Microsoft.VisualStudio.Text.Editor.ITextView,System.String,Microsoft.VisualStudio.Text.SnapshotPoint)')
  - [ShouldTriggerCompletion(view,edit,triggerLocation)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-ShouldTriggerCompletion-Microsoft-VisualStudio-Text-Editor-ITextView,System-String,Microsoft-VisualStudio-Text-SnapshotPoint- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionBroker.ShouldTriggerCompletion(Microsoft.VisualStudio.Text.Editor.ITextView,System.String,Microsoft.VisualStudio.Text.SnapshotPoint)')
  - [TriggerCompletion(view,triggerLocation)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-TriggerCompletion-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-SnapshotPoint- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionBroker.TriggerCompletion(Microsoft.VisualStudio.Text.Editor.ITextView,Microsoft.VisualStudio.Text.SnapshotPoint)')
- [IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionItemSource')
  - [CustomCommit(view,buffer,item,applicableSpan,edit)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource-CustomCommit-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-ITextBuffer,Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem,Microsoft-VisualStudio-Text-ITrackingSpan,System-String- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionItemSource.CustomCommit(Microsoft.VisualStudio.Text.Editor.ITextView,Microsoft.VisualStudio.Text.ITextBuffer,Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem,Microsoft.VisualStudio.Text.ITrackingSpan,System.String)')
  - [GetCompletionContextAsync(trigger,triggerLocation)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource-GetCompletionContextAsync-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger,Microsoft-VisualStudio-Text-SnapshotPoint- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionItemSource.GetCompletionContextAsync(Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTrigger,Microsoft.VisualStudio.Text.SnapshotPoint)')
  - [GetDescriptionAsync(item)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource-GetDescriptionAsync-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionItemSource.GetDescriptionAsync(Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem)')
  - [GetPotentialCommitCharacters()](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource-GetPotentialCommitCharacters 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionItemSource.GetPotentialCommitCharacters')
  - [HandleViewClosedAsync(view)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource-HandleViewClosedAsync-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionItemSource.HandleViewClosedAsync(Microsoft.VisualStudio.Text.Editor.ITextView)')
  - [ShouldCommitCompletion()](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource-ShouldCommitCompletion-System-String,Microsoft-VisualStudio-Text-SnapshotPoint- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionItemSource.ShouldCommitCompletion(System.String,Microsoft.VisualStudio.Text.SnapshotPoint)')
  - [ShouldTriggerCompletion()](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource-ShouldTriggerCompletion-System-String,Microsoft-VisualStudio-Text-SnapshotPoint- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionItemSource.ShouldTriggerCompletion(System.String,Microsoft.VisualStudio.Text.SnapshotPoint)')
- [IAsyncCompletionService](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionService 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionService')
  - [UpdateCompletionListAsync(originalList,snapshot,applicableToSpan,availableFilters)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionService-UpdateCompletionListAsync-System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem},Microsoft-VisualStudio-Text-ITextSnapshot,Microsoft-VisualStudio-Text-ITrackingSpan,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState}- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionService.UpdateCompletionListAsync(System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem},Microsoft.VisualStudio.Text.ITextSnapshot,Microsoft.VisualStudio.Text.ITrackingSpan,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState})')
- [IAsyncCompletionSession](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionSession')
  - [Commit(view,edit)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-Commit-Microsoft-VisualStudio-Text-Editor-ITextView,System-String- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionSession.Commit(Microsoft.VisualStudio.Text.Editor.ITextView,System.String)')
  - [Commit(view,edit,itemToCommit)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-Commit-Microsoft-VisualStudio-Text-Editor-ITextView,System-String,Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionSession.Commit(Microsoft.VisualStudio.Text.Editor.ITextView,System.String,Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem)')
  - [DismissAndHide()](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-DismissAndHide 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionSession.DismissAndHide')
  - [OpenOrUpdate(view,trigger,applicableSpan,triggerLocation)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-OpenOrUpdate-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger,Microsoft-VisualStudio-Text-ITrackingSpan,Microsoft-VisualStudio-Text-SnapshotPoint- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionSession.OpenOrUpdate(Microsoft.VisualStudio.Text.Editor.ITextView,Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTrigger,Microsoft.VisualStudio.Text.ITrackingSpan,Microsoft.VisualStudio.Text.SnapshotPoint)')
  - [SelectDown()](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-SelectDown 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionSession.SelectDown')
  - [SelectPageDown()](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-SelectPageDown 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionSession.SelectPageDown')
  - [SelectPageUp()](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-SelectPageUp 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionSession.SelectPageUp')
  - [SelectUp()](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-SelectUp 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionSession.SelectUp')
  - [ShouldCommit(view,edit,triggerLocation)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-ShouldCommit-Microsoft-VisualStudio-Text-Editor-ITextView,System-String,Microsoft-VisualStudio-Text-SnapshotPoint- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionSession.ShouldCommit(Microsoft.VisualStudio.Text.Editor.ITextView,System.String,Microsoft.VisualStudio.Text.SnapshotPoint)')
- [ICompletionUI](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUI 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ICompletionUI')
  - [Hide()](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUI-Hide 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ICompletionUI.Hide')
  - [Open(presentation)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUI-Open-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ICompletionUI.Open(Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionPresentation)')
  - [SetSelection(selectedIndex)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUI-SetSelection-System-Int32- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ICompletionUI.SetSelection(System.Int32)')
  - [Update(presentation)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUI-Update-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ICompletionUI.Update(Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionPresentation)')
- [ICompletionUIProvider](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUIProvider 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ICompletionUIProvider')
  - [ResultsPerPage](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUIProvider-ResultsPerPage 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ICompletionUIProvider.ResultsPerPage')
  - [GetUI(textView)](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUIProvider-GetUI-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ICompletionUIProvider.GetUI(Microsoft.VisualStudio.Text.Editor.ITextView)')
- [ImageMoniker](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ImageMoniker 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ImageMoniker')
  - [Guid](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ImageMoniker-Guid 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ImageMoniker.Guid')
  - [Id](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ImageMoniker-Id 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ImageMoniker.Id')

<a name='assembly'></a>
# Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.net46 [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext'></a>
## CompletionContext [#](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition

##### Summary

This struct is used to transfer data from [IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionItemSource') to [IAsyncCompletionBroker](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionBroker') and further to [IAsyncCompletionService](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionService 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionService')

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-#ctor-System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem},Microsoft-VisualStudio-Text-SnapshotSpan-'></a>
### #ctor(items,applicableSpan) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-#ctor-System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem},Microsoft-VisualStudio-Text-SnapshotSpan- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [CompletionContext](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionContext') with [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem') applicable to a [SnapshotSpan](#T-Microsoft-VisualStudio-Text-SnapshotSpan 'Microsoft.VisualStudio.Text.SnapshotSpan')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem}') | Available completion items |
| applicableSpan | [Microsoft.VisualStudio.Text.SnapshotSpan](#T-Microsoft-VisualStudio-Text-SnapshotSpan 'Microsoft.VisualStudio.Text.SnapshotSpan') | Completion list will be filtered by contents of this span |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-#ctor-System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem},Microsoft-VisualStudio-Text-SnapshotSpan,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter}-'></a>
### #ctor(items,applicableSpan,availableFilters) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-#ctor-System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem},Microsoft-VisualStudio-Text-SnapshotSpan,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [CompletionContext](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionContext') with [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem') applicable to a [SnapshotSpan](#T-Microsoft-VisualStudio-Text-SnapshotSpan 'Microsoft.VisualStudio.Text.SnapshotSpan') and [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter') available for these items.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem}') | Available completion items |
| applicableSpan | [Microsoft.VisualStudio.Text.SnapshotSpan](#T-Microsoft-VisualStudio-Text-SnapshotSpan 'Microsoft.VisualStudio.Text.SnapshotSpan') | Completion list will be filtered by contents of this span |
| availableFilters | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter}') | Completion filters available for these completion items |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-#ctor-System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem},Microsoft-VisualStudio-Text-SnapshotSpan,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter},System-Boolean,System-Boolean,System-String-'></a>
### #ctor(items,applicableSpan,availableFilters,useSoftSelection,useSuggestionMode,suggestionModeDescription) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-#ctor-System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem},Microsoft-VisualStudio-Text-SnapshotSpan,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter},System-Boolean,System-Boolean,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [CompletionContext](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionContext') with [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem') applicable to a [SnapshotSpan](#T-Microsoft-VisualStudio-Text-SnapshotSpan 'Microsoft.VisualStudio.Text.SnapshotSpan'), [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter') available for these items and instructions on suggestion mode and soft selection.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem}') | Available completion items |
| applicableSpan | [Microsoft.VisualStudio.Text.SnapshotSpan](#T-Microsoft-VisualStudio-Text-SnapshotSpan 'Microsoft.VisualStudio.Text.SnapshotSpan') | Completion list will be filtered by contents of this span |
| availableFilters | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter}') | Completion filters available for these completion items |
| useSoftSelection | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether UI should use soft selection |
| useSuggestionMode | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether UI should enter suggestion mode |
| suggestionModeDescription | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Why suggestion mode is active. It is displayed when applicableSpan is empty. Otherwise, UI uses applicableSpan to populate the suggestion mode item. |

<a name='F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-ApplicableToSpan'></a>
### ApplicableToSpan `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-ApplicableToSpan 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Location pertinent to the completion items

<a name='F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-AvailableFilters'></a>
### AvailableFilters `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-AvailableFilters 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Filters available for the provided items

<a name='F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-Items'></a>
### Items `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-Items 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set of completion items available at a location

<a name='F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-SuggestionModeDescription'></a>
### SuggestionModeDescription `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-SuggestionModeDescription 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Displayed when UI is in suggestion mode, yet there is no code to suggest

<a name='F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-UseSoftSelection'></a>
### UseSoftSelection `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-UseSoftSelection 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

When set to true, the completion list will be initially soft-selected, such that only hitting Tab will commit the soft-selected item. Selecting another item will use full selection.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-UseSuggestionMode'></a>
### UseSuggestionMode `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-UseSuggestionMode 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

When set to true, the completion list will be in the "builder" mode, such that hitting Space will not commit it, but append it to the constructed item.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter'></a>
## CompletionFilter [#](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition

##### Summary

Identifies a filter that toggles exclusive display of associated [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem').

##### Example

static CompletionFilter MyFilter = new CompletionFilter("My items", "m", MyItemsImageMoniker);

##### Remarks

These instances should be singletons, such that all [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem')s that need to be filtered using the same filter button need to use the same instance of [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter'), and this instance needs to be also referenced in [AvailableFilters](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionContext-AvailableFilters 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionContext.AvailableFilters')

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter-#ctor-System-String,System-String,Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ImageMoniker-'></a>
### #ctor(displayText,accessKey,icon) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter-#ctor-System-String,System-String,Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ImageMoniker- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs an instance of

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| displayText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| accessKey | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| icon | [Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ImageMoniker](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ImageMoniker 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ImageMoniker') |  |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter-AccessKey'></a>
### AccessKey `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter-AccessKey 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Key used to create a keyboard shortcut that toggles this filter.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter-DisplayText'></a>
### DisplayText `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter-DisplayText 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Name of this filter.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter-Icon'></a>
### Icon `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter-Icon 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

ImageMoniker that represents this filter.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterChangedEventArgs'></a>
## CompletionFilterChangedEventArgs [#](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterChangedEventArgs 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition

##### Summary

This class is used to notify completion's logic of selection change in the filter UI

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterChangedEventArgs-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState}-'></a>
### #ctor(filters) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterChangedEventArgs-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs instance of [CompletionFilterChangedEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterChangedEventArgs 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterChangedEventArgs').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filters | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState}') | Current state of the filters |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterChangedEventArgs-Filters'></a>
### Filters `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterChangedEventArgs-Filters 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Current state of the filters

<a name='T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState'></a>
## CompletionFilterWithState [#](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition

##### Summary

Immutable data transfer object used to communicate between the completion session and completion UI

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-#ctor-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter,System-Boolean-'></a>
### #ctor(filter,isAvailable) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-#ctor-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs a new instance of [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | [Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter') | Reference to [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter') |
| isAvailable | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether this [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter') is available |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-#ctor-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter,System-Boolean,System-Boolean-'></a>
### #ctor(filter,isAvailable,isSelected) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-#ctor-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter,System-Boolean,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs a new instance of [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState') when selected state is known.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | [Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter') | Reference to [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter') |
| isAvailable | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether this [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter') is available |
| isSelected | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether this [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilter') is selected |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-Filter'></a>
### Filter `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-Filter 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Reference to the completion filter

<a name='P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-IsAvailable'></a>
### IsAvailable `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-IsAvailable 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether the filter is available. Filter should be available when there are visible [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem')s that define this [Filter](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-Filter 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState.Filter') in their [Filters](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem-Filters 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem.Filters')

<a name='P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-IsSelected'></a>
### IsSelected `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-IsSelected 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether the filter is selected by the user.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-WithAvailability-System-Boolean-'></a>
### WithAvailability(availability) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-WithAvailability-System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns instance of [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState') with specified [IsAvailable](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-IsAvailable 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState.IsAvailable')

##### Returns

Updated instance of [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| availability | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Value to use for [IsAvailable](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-IsAvailable 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState.IsAvailable') |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-WithSelected-System-Boolean-'></a>
### WithSelected(availability) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-WithSelected-System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns instance of [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState') with specified [IsSelected](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-IsSelected 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState.IsSelected')

##### Returns

Updated instance of [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| availability | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Value to use for [IsSelected](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState-IsSelected 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState.IsSelected') |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem'></a>
## CompletionItem [#](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition

##### Summary

This class, returned from [IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionItemSource'), represents a single entry to be displayed in the completion UI. This class implements [IPropertyOwner](#T-Microsoft-VisualStudio-Utilities-IPropertyOwner 'Microsoft.VisualStudio.Utilities.IPropertyOwner')

<a name='T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight'></a>
## CompletionItemWithHighlight [#](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition

##### Summary

Wraps [CompletionItem](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight.CompletionItem') with information about highlighted parts of its [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem.DisplayText'). The [CompletionItem](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight.CompletionItem') property may be null.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight-#ctor-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem-'></a>
### #ctor(completionItem) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight-#ctor-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [CompletionItemWithHighlight](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight') without any highlighting.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| completionItem | [Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem') | Instance of [CompletionItem](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight.CompletionItem') |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight-#ctor-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Text-Span}-'></a>
### #ctor(completionItem,highlightedSpans) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight-#ctor-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Text-Span}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [CompletionItemWithHighlight](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight') with given highlighting.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| completionItem | [Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem') | Instance of [CompletionItem](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight.CompletionItem') |
| highlightedSpans | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Text.Span}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Text.Span}') | [Span](#T-Microsoft-VisualStudio-Text-Span 'Microsoft.VisualStudio.Text.Span')s of [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem.DisplayText') to highlight |

<a name='F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight-Empty'></a>
### Empty `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight-Empty 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Represents no [CompletionItem](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight.CompletionItem')

<a name='P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight-CompletionItem'></a>
### CompletionItem `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight-CompletionItem 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The completion item

<a name='P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight-HighlightedSpans'></a>
### HighlightedSpans `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight-HighlightedSpans 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Which parts of [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem.DisplayText') to highlight

<a name='T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionList'></a>
## CompletionList [#](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionList 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition

##### Summary

This struct, returned from [IAsyncCompletionService](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionService 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionService'), contains completion items to display in the UI, recommended item to display and available filters.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionList-#ctor-System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight},System-Int32,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState}-'></a>
### #ctor(items,selectedItemIndex,filters) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionList-#ctor-System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight},System-Int32,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [CompletionList](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionList 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionList') with completion filters.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight}') | Items to display in the completion UI. |
| selectedItemIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Recommended item index to select. |
| filters | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState}') | Completion filters with their availability and selection state. |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionList-#ctor-System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight},System-Int32-'></a>
### #ctor(items,selectedItemIndex) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionList-#ctor-System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight},System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [CompletionList](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionList 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionList') without completion filters.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight}') | Items to display in the completion UI. |
| selectedItemIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Recommended item index to select. |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionList-Filters'></a>
### Filters `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionList-Filters 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion filters with their availability and selection state.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionList-Items'></a>
### Items `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionList-Items 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Items to display in the completion UI.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionList-SelectedItemIndex'></a>
### SelectedItemIndex `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionList-SelectedItemIndex 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Recommended item index to select.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation'></a>
## CompletionPresentation [#](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition

##### Summary

This struct, contains completion items, filters and other pieces of information used by [ICompletionUI](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUI 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ICompletionUI') to render the completion UI.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-#ctor-System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight},System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState},Microsoft-VisualStudio-Text-ITrackingSpan,System-Boolean,System-Boolean,System-Boolean,System-Int32,Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight-'></a>
### #ctor(items,filters,applicableSpan,useSoftSelection,useSuggestionMode,selectSuggestionMode,selectedItemIndex,suggestionModeItem) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-#ctor-System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight},System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState},Microsoft-VisualStudio-Text-ITrackingSpan,System-Boolean,System-Boolean,System-Boolean,System-Int32,Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [CompletionPresentation](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionPresentation')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight}') | Completion items to display with their highlighted spans |
| filters | [System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState}') | Completion filters with their available and selected state |
| applicableSpan | [Microsoft.VisualStudio.Text.ITrackingSpan](#T-Microsoft-VisualStudio-Text-ITrackingSpan 'Microsoft.VisualStudio.Text.ITrackingSpan') | Span pertinent to the completion session |
| useSoftSelection | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Controls whether selected item should be soft selected |
| useSuggestionMode | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Controls whether suggestion mode item is visible |
| selectSuggestionMode | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Controls whether suggestion mode item is selected |
| selectedItemIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Controls which item is selected. Use -1 in suggestion mode |
| suggestionModeItem | [Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItemWithHighlight 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItemWithHighlight') | Suggestion mode item to display |

<a name='F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-ApplicableSpan'></a>
### ApplicableSpan `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-ApplicableSpan 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Span pertinent to the completion session.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-Filters'></a>
### Filters `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-Filters 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion filters with their available and selected state.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-Items'></a>
### Items `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-Items 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion items to display with their highlighted spans.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-SelectedItemIndex'></a>
### SelectedItemIndex `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-SelectedItemIndex 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Controls which item is selected. Use -1 in suggestion mode.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-SelectSuggestionMode'></a>
### SelectSuggestionMode `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-SelectSuggestionMode 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Controls whether suggestion mode item is selected.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-SuggestionModeItem'></a>
### SuggestionModeItem `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-SuggestionModeItem 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Suggestion mode item to display.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-UseSoftSelection'></a>
### UseSoftSelection `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-UseSoftSelection 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Controls whether selected item should be soft selected.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-UseSuggestionMode'></a>
### UseSuggestionMode `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-UseSuggestionMode 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Controls whether suggestion mode item is visible.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger'></a>
## CompletionTrigger [#](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition

##### Summary

What triggered the completion (but not where it happened)

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason,System-String-'></a>
### #ctor(kind,edit) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a [CompletionTrigger](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTrigger') associated with a text edit

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| kind | [Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTriggerReason](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTriggerReason') | The kind of action that triggered completion to start |
| edit | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Associated text edit |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason-'></a>
### #ctor(kind) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a [CompletionTrigger](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTrigger') not associated with a text edit

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| kind | [Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTriggerReason](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTriggerReason') | The kind of action that triggered completion to start |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger-Edit'></a>
### Edit `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger-Edit 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The text edit associated with the triggering action.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger-Kind'></a>
### Kind `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger-Kind 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The reason that completion was started.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason'></a>
## CompletionTriggerReason [#](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition

##### Summary

The kind of action that triggered completion to start.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason-Command'></a>
### Command `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason-Command 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion was triggered by a direct invocation of the completion feature (ctrl-j in Visual Studio).

<a name='F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason-Deletion'></a>
### Deletion `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason-Deletion 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion was triggered via an action deleting a character from the document.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason-Insertion'></a>
### Insertion `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason-Insertion 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion was triggered via an action inserting a character into the document.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason-InvokeAndCommitIfUnique'></a>
### InvokeAndCommitIfUnique `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason-InvokeAndCommitIfUnique 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion was triggered with a request to commit if a unique item would be selected (ctrl-space in Visual Studio).

<a name='F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason-Snippets'></a>
### Snippets `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTriggerReason-Snippets 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion was triggered for snippets only.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker'></a>
## IAsyncCompletionBroker [#](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition

##### Summary

Represents a class that manages the completion feature.

##### Example

[Export(typeof(IAsyncCompletionBroker))] public class MyCompletionBroker : IAsyncCompletionBroker

##### Remarks

This is a MEF component and there should be only one exported at a time.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-Commit-Microsoft-VisualStudio-Text-Editor-ITextView,System-String-'></a>
### Commit(view,edit) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-Commit-Microsoft-VisualStudio-Text-Editor-ITextView,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Commits selected item, passing in associated text edit, then dismisses the UI

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |
| edit | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The text edit which caused this action |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-Dismiss-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### Dismiss(view) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-Dismiss-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Immediately dismisses completion and closes its UI.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-IsCompletionActive-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### IsCompletionActive(view) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-IsCompletionActive-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns whether completion is active in given view

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-OpenOrUpdate-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger,Microsoft-VisualStudio-Text-ITrackingSpan,Microsoft-VisualStudio-Text-SnapshotPoint-'></a>
### OpenOrUpdate(view,trigger,trackedEdit,triggerLocation) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-OpenOrUpdate-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger,Microsoft-VisualStudio-Text-ITrackingSpan,Microsoft-VisualStudio-Text-SnapshotPoint- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Dispatches a worker to compute, sort and filter [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem')s to be displayed display in the UI, and displays the UI. This method is called on initial text edit and on subsequent typing events.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |
| trigger | [Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTrigger](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTrigger') | What caused completion |
| trackedEdit | [Microsoft.VisualStudio.Text.ITrackingSpan](#T-Microsoft-VisualStudio-Text-ITrackingSpan 'Microsoft.VisualStudio.Text.ITrackingSpan') | Span which tracks the location of the completion session and user's input |
| triggerLocation | [Microsoft.VisualStudio.Text.SnapshotPoint](#T-Microsoft-VisualStudio-Text-SnapshotPoint 'Microsoft.VisualStudio.Text.SnapshotPoint') | Location of the trigger on the view's top buffer |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-SelectDown-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### SelectDown(view) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-SelectDown-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Selects an item below the current item

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-SelectPageDown-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### SelectPageDown(view) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-SelectPageDown-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Select an item one page below the current item. Page size is determined by [ICompletionUIProvider](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUIProvider 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ICompletionUIProvider').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-SelectPageUp-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### SelectPageUp(view) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-SelectPageUp-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Select an item one page above the current item. Page size is determined by [ICompletionUIProvider](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUIProvider 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ICompletionUIProvider').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-SelectUp-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### SelectUp(view) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-SelectUp-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Selects an item above the current item

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-ShouldCommitCompletion-Microsoft-VisualStudio-Text-Editor-ITextView,System-String,Microsoft-VisualStudio-Text-SnapshotPoint-'></a>
### ShouldCommitCompletion(view,edit,triggerLocation) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-ShouldCommitCompletion-Microsoft-VisualStudio-Text-Editor-ITextView,System-String,Microsoft-VisualStudio-Text-SnapshotPoint- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns whether completion should commit, given the originating text view and the typed character

##### Returns

False if there is no completion or typed character is not a commit character

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |
| edit | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The text edit to evaluate |
| triggerLocation | [Microsoft.VisualStudio.Text.SnapshotPoint](#T-Microsoft-VisualStudio-Text-SnapshotPoint 'Microsoft.VisualStudio.Text.SnapshotPoint') | Location of the text edit on the view's top buffer |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-ShouldTriggerCompletion-Microsoft-VisualStudio-Text-Editor-ITextView,System-String,Microsoft-VisualStudio-Text-SnapshotPoint-'></a>
### ShouldTriggerCompletion(view,edit,triggerLocation) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-ShouldTriggerCompletion-Microsoft-VisualStudio-Text-Editor-ITextView,System-String,Microsoft-VisualStudio-Text-SnapshotPoint- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns whether completion should trigger as a result of the text edit.

##### Returns

true if completion should trigger

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |
| edit | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The text edit to evaluate |
| triggerLocation | [Microsoft.VisualStudio.Text.SnapshotPoint](#T-Microsoft-VisualStudio-Text-SnapshotPoint 'Microsoft.VisualStudio.Text.SnapshotPoint') | Location of the text edit on the view's top buffer |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-TriggerCompletion-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-SnapshotPoint-'></a>
### TriggerCompletion(view,triggerLocation) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker-TriggerCompletion-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-SnapshotPoint- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Activates completion. Must be called before other methods.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |
| triggerLocation | [Microsoft.VisualStudio.Text.SnapshotPoint](#T-Microsoft-VisualStudio-Text-SnapshotPoint 'Microsoft.VisualStudio.Text.SnapshotPoint') | Location of completion on the view's top buffer. Used to pick relevant [IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionItemSource')s and [IAsyncCompletionService](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionService 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionService') |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource'></a>
## IAsyncCompletionItemSource [#](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition

##### Summary

Represents a class that provides [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem')s and other information relevant to the completion feature at a specific [SnapshotPoint](#T-Microsoft-VisualStudio-Text-SnapshotPoint 'Microsoft.VisualStudio.Text.SnapshotPoint')

##### Example

[Export(typeof(IAsyncCompletionItemSource))] [Name(nameof(MyCompletionItemSource))] [ContentType("text")] public class MyCompletionItemSource : IAsyncCompletionItemSource

##### Remarks

This is a MEF component and should be exported with [ContentType] and [Name] attributes. Completion feature will request data from all exported [IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionItemSource')s whose ContentType matches content type of any buffer in the completion's trigger location.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource-CustomCommit-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-ITextBuffer,Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem,Microsoft-VisualStudio-Text-ITrackingSpan,System-String-'></a>
### CustomCommit(view,buffer,item,applicableSpan,edit) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource-CustomCommit-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-ITextBuffer,Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem,Microsoft-VisualStudio-Text-ITrackingSpan,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Custom commit behavior for completion item created by this completion item source. Called if [CustomCommit](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem-CustomCommit 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem.CustomCommit') is set.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |
| buffer | [Microsoft.VisualStudio.Text.ITextBuffer](#T-Microsoft-VisualStudio-Text-ITextBuffer 'Microsoft.VisualStudio.Text.ITextBuffer') | Reference to the buffer with matching content type to perform text edits etc. |
| item | [Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem') | Which completion item is to be applied |
| applicableSpan | [Microsoft.VisualStudio.Text.ITrackingSpan](#T-Microsoft-VisualStudio-Text-ITrackingSpan 'Microsoft.VisualStudio.Text.ITrackingSpan') | Span augmented by completion |
| edit | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Text change associated with this commit |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource-GetCompletionContextAsync-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger,Microsoft-VisualStudio-Text-SnapshotPoint-'></a>
### GetCompletionContextAsync(trigger,triggerLocation) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource-GetCompletionContextAsync-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger,Microsoft-VisualStudio-Text-SnapshotPoint- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Called once per completion session to fetch the set of all completion items available at a given location.

##### Returns

A struct that holds completion items and applicable span

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| trigger | [Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTrigger](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTrigger') | What caused the completion |
| triggerLocation | [Microsoft.VisualStudio.Text.SnapshotPoint](#T-Microsoft-VisualStudio-Text-SnapshotPoint 'Microsoft.VisualStudio.Text.SnapshotPoint') | Where completion was triggered |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource-GetDescriptionAsync-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem-'></a>
### GetDescriptionAsync(item) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource-GetDescriptionAsync-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns tooltip associated with provided completion item

##### Returns

Return type is pending what we agree to describe GUI in cross platform fashion

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem') |  |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource-GetPotentialCommitCharacters'></a>
### GetPotentialCommitCharacters() `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource-GetPotentialCommitCharacters 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns characters that may commit completion. When text edit matches one of these characters, [ShouldCommitCompletion](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource-ShouldCommitCompletion-System-String,Microsoft-VisualStudio-Text-SnapshotPoint- 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionItemSource.ShouldCommitCompletion(System.String,Microsoft.VisualStudio.Text.SnapshotPoint)') is called.

##### Parameters

This method has no parameters.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource-HandleViewClosedAsync-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### HandleViewClosedAsync(view) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource-HandleViewClosedAsync-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Fired when a view, previously involved in completion, closes

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that closes |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource-ShouldCommitCompletion-System-String,Microsoft-VisualStudio-Text-SnapshotPoint-'></a>
### ShouldCommitCompletion() `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource-ShouldCommitCompletion-System-String,Microsoft-VisualStudio-Text-SnapshotPoint- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns whether this character is a commit character in a given location.

##### Parameters

This method has no parameters.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource-ShouldTriggerCompletion-System-String,Microsoft-VisualStudio-Text-SnapshotPoint-'></a>
### ShouldTriggerCompletion() `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionItemSource-ShouldTriggerCompletion-System-String,Microsoft-VisualStudio-Text-SnapshotPoint- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns whether this character is a trigger character in a given context

##### Parameters

This method has no parameters.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionService'></a>
## IAsyncCompletionService [#](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionService 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition

##### Summary

Represents a class that filters and sorts available [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem')s given the current state of the editor. It also declares which completion filters are available for the returned subset of [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem')s.

##### Example

[Export(typeof(IAsyncCompletionService))] [Name(nameof(MyCompletionService))] [ContentType("text")] [Order(Before = "OtherCompletionService")] public class MyCompletionService : IAsyncCompletionService

##### Remarks

This is a MEF component and should be exported with [ContentType] and [Name] attributes and optional [Order] attribute. An instance of [IAsyncCompletionService](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionService 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionService') is selected first by matching ContentType with content type of the view's top buffer, and then by Order. Only one [IAsyncCompletionService](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionService 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionService') is used in a given view.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionService-UpdateCompletionListAsync-System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem},Microsoft-VisualStudio-Text-ITextSnapshot,Microsoft-VisualStudio-Text-ITrackingSpan,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState}-'></a>
### UpdateCompletionListAsync(originalList,snapshot,applicableToSpan,availableFilters) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionService-UpdateCompletionListAsync-System-Collections-Generic-IEnumerable{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem},Microsoft-VisualStudio-Text-ITextSnapshot,Microsoft-VisualStudio-Text-ITrackingSpan,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

This method is first called before completion is about to appear, and then on subsequent typing events and when user toggles completion filters. user's input tracked with [ITrackingSpan](#T-Microsoft-VisualStudio-Text-ITrackingSpan 'Microsoft.VisualStudio.Text.ITrackingSpan') on given [ITextSnapshot](#T-Microsoft-VisualStudio-Text-ITextSnapshot 'Microsoft.VisualStudio.Text.ITextSnapshot') and a collection of [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState')s that indicate user's filter selection.

##### Returns

Instance of [CompletionList](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionList 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionList') that contains completion items to render, filters to display and recommended item to select

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| originalList | [System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem}') | Set of [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem')s to filter and sort |
| snapshot | [Microsoft.VisualStudio.Text.ITextSnapshot](#T-Microsoft-VisualStudio-Text-ITextSnapshot 'Microsoft.VisualStudio.Text.ITextSnapshot') | Current text snapshot of the view's top buffer |
| applicableToSpan | [Microsoft.VisualStudio.Text.ITrackingSpan](#T-Microsoft-VisualStudio-Text-ITrackingSpan 'Microsoft.VisualStudio.Text.ITrackingSpan') | Span which tracks the location of the completion session and user's input |
| availableFilters | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionFilterWithState}') | Filters, their availability and selection state |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession'></a>
## IAsyncCompletionSession [#](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition

##### Summary

Represents a class that tracks completion within an editor. Constructed by an implementation of [IAsyncCompletionBroker](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionBroker 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.IAsyncCompletionBroker')

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-Commit-Microsoft-VisualStudio-Text-Editor-ITextView,System-String-'></a>
### Commit(view,edit) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-Commit-Microsoft-VisualStudio-Text-Editor-ITextView,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Commits the currently selected [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem'). Runs on UI thread.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |
| edit | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The text edit which caused this action. May be null. |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-Commit-Microsoft-VisualStudio-Text-Editor-ITextView,System-String,Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem-'></a>
### Commit(view,edit,itemToCommit) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-Commit-Microsoft-VisualStudio-Text-Editor-ITextView,System-String,Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Commits the specified [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem'). Runs on UI thread.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |
| edit | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The text edit which caused this action. May be null. |
| itemToCommit | [Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionItem') | Specific item to commit. |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-DismissAndHide'></a>
### DismissAndHide() `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-DismissAndHide 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Hides the UI and cleans up resources.

##### Returns



##### Parameters

This method has no parameters.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-OpenOrUpdate-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger,Microsoft-VisualStudio-Text-ITrackingSpan,Microsoft-VisualStudio-Text-SnapshotPoint-'></a>
### OpenOrUpdate(view,trigger,applicableSpan,triggerLocation) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-OpenOrUpdate-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger,Microsoft-VisualStudio-Text-ITrackingSpan,Microsoft-VisualStudio-Text-SnapshotPoint- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Request completion to be opened or updated in a given location, completion items filtered and sorted, and the UI updated.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |
| trigger | [Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTrigger](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionTrigger 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionTrigger') | What caused completion |
| applicableSpan | [Microsoft.VisualStudio.Text.ITrackingSpan](#T-Microsoft-VisualStudio-Text-ITrackingSpan 'Microsoft.VisualStudio.Text.ITrackingSpan') | Span which tracks the location of the completion session and user's input |
| triggerLocation | [Microsoft.VisualStudio.Text.SnapshotPoint](#T-Microsoft-VisualStudio-Text-SnapshotPoint 'Microsoft.VisualStudio.Text.SnapshotPoint') | Location of the trigger on the view's top buffer |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-SelectDown'></a>
### SelectDown() `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-SelectDown 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Selects an item below the current item

##### Parameters

This method has no parameters.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-SelectPageDown'></a>
### SelectPageDown() `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-SelectPageDown 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Select an item one page below the current item. Page size is determined by [ICompletionUIProvider](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUIProvider 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ICompletionUIProvider').

##### Parameters

This method has no parameters.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-SelectPageUp'></a>
### SelectPageUp() `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-SelectPageUp 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Select an item one page above the current item. Page size is determined by [ICompletionUIProvider](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUIProvider 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ICompletionUIProvider').

##### Parameters

This method has no parameters.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-SelectUp'></a>
### SelectUp() `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-SelectUp 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Selects an item above the current item

##### Parameters

This method has no parameters.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-ShouldCommit-Microsoft-VisualStudio-Text-Editor-ITextView,System-String,Microsoft-VisualStudio-Text-SnapshotPoint-'></a>
### ShouldCommit(view,edit,triggerLocation) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-IAsyncCompletionSession-ShouldCommit-Microsoft-VisualStudio-Text-Editor-ITextView,System-String,Microsoft-VisualStudio-Text-SnapshotPoint- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns whether given text edit should result in committing this session.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') |  |
| edit | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| triggerLocation | [Microsoft.VisualStudio.Text.SnapshotPoint](#T-Microsoft-VisualStudio-Text-SnapshotPoint 'Microsoft.VisualStudio.Text.SnapshotPoint') | Location on the view's top buffer |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUI'></a>
## ICompletionUI [#](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUI 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition

##### Summary

Represents a class that manages user interface for the completion feature

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUI-Hide'></a>
### Hide() `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUI-Hide 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Hides the completion UI

##### Parameters

This method has no parameters.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUI-Open-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-'></a>
### Open(presentation) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUI-Open-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Opens the UI and displays provided data

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| presentation | [Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionPresentation](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionPresentation') |  |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUI-SetSelection-System-Int32-'></a>
### SetSelection(selectedIndex) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUI-SetSelection-System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Selects item with the specified index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| selectedIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Index of item to select. -1 removes selection. |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUI-Update-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation-'></a>
### Update(presentation) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUI-Update-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Displays provided data on the UI

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| presentation | [Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionPresentation](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-CompletionPresentation 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.CompletionPresentation') |  |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUIProvider'></a>
## ICompletionUIProvider [#](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUIProvider 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition

##### Summary

Represents a class that produces instances of [ICompletionUI](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUI 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ICompletionUI')

##### Example

[Export(typeof(ICompletionUIFactory))] [Name(nameof(MyCompletionUIFactory))] [ContentType("any")] [Order(Before = nameof(MyOtherCompletionUIFactory))] public class MyCompletionUIFactory : ICompletionUIFactory

##### Remarks

This is a MEF component and should be exported with [ContentType] and [Name] attributes and optional [Order] attribute. An instance of [ICompletionUIProvider](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUIProvider 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ICompletionUIProvider') is selected first by matching ContentType with content type of the view's top buffer, and then by Order. Only one [ICompletionUIProvider](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUIProvider 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ICompletionUIProvider') is used in a given view.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUIProvider-ResultsPerPage'></a>
### ResultsPerPage `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUIProvider-ResultsPerPage 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Declares size of the jump when user presses PageUp and PageDown keys.

##### Remarks

This value is read by the controller that processes scrolling and selection. The [ICompletionUI](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUI 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ICompletionUI') is just a view that doesn't participate in keyboard scrolling.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUIProvider-GetUI-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### GetUI(textView) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUIProvider-GetUI-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns instance of [ICompletionUI](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUI 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ICompletionUI') that will host completion for given [ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView')

##### Returns

Instance of [ICompletionUI](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ICompletionUI 'Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition.ICompletionUI')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| textView | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | Text view that will host the completion. Completion acts on buffers of this view. |

##### Remarks

It is encouraged to reuse the UI over creating new UI each time this method is called.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ImageMoniker'></a>
## ImageMoniker [#](#T-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ImageMoniker 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.Prototype.Definition

##### Summary

Contains the GUID and ID of the image.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ImageMoniker-Guid'></a>
### Guid `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ImageMoniker-Guid 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The GUID of the moniker.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ImageMoniker-Id'></a>
### Id `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-Prototype-Definition-ImageMoniker-Id 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The ID of the moniker.
