<a name='contents'></a>
# Doc comments for `15.7.80-preview-g8bc2e9da81` [#](#contents 'Go To Here')

- [CompletionClosedEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionClosedEventArgs 'Microsoft.VisualStudio.Language.Intellisense.CompletionClosedEventArgs')
  - [#ctor(textView)](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionClosedEventArgs-#ctor-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.CompletionClosedEventArgs.#ctor(Microsoft.VisualStudio.Text.Editor.ITextView)')
- [CompletionContext](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionContext 'Microsoft.VisualStudio.Language.Intellisense.CompletionContext')
  - [#ctor(items,applicableSpan)](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionContext-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItem},Microsoft-VisualStudio-Text-SnapshotSpan- 'Microsoft.VisualStudio.Language.Intellisense.CompletionContext.#ctor(System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItem},Microsoft.VisualStudio.Text.SnapshotSpan)')
  - [#ctor(items,applicableToSpan,availableFilters,useSoftSelection,useSuggestionMode,suggestionModeDescription)](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionContext-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItem},Microsoft-VisualStudio-Text-SnapshotSpan,System-Boolean,System-Boolean,System-String- 'Microsoft.VisualStudio.Language.Intellisense.CompletionContext.#ctor(System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItem},Microsoft.VisualStudio.Text.SnapshotSpan,System.Boolean,System.Boolean,System.String)')
  - [ApplicableToSpan](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionContext-ApplicableToSpan 'Microsoft.VisualStudio.Language.Intellisense.CompletionContext.ApplicableToSpan')
  - [Items](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionContext-Items 'Microsoft.VisualStudio.Language.Intellisense.CompletionContext.Items')
  - [SuggestionModeDescription](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionContext-SuggestionModeDescription 'Microsoft.VisualStudio.Language.Intellisense.CompletionContext.SuggestionModeDescription')
  - [UseSoftSelection](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionContext-UseSoftSelection 'Microsoft.VisualStudio.Language.Intellisense.CompletionContext.UseSoftSelection')
  - [UseSuggestionMode](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionContext-UseSuggestionMode 'Microsoft.VisualStudio.Language.Intellisense.CompletionContext.UseSuggestionMode')
- [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilter')
  - [#ctor(displayText,accessKey,image)](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter-#ctor-System-String,System-String,Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId- 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilter.#ctor(System.String,System.String,Microsoft.VisualStudio.Language.Intellisense.AccessibleImageId)')
  - [AccessKey](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter-AccessKey 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilter.AccessKey')
  - [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilter.DisplayText')
  - [Image](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter-Image 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilter.Image')
- [CompletionFilterChangedEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterChangedEventArgs 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterChangedEventArgs')
  - [#ctor(filters)](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterChangedEventArgs-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState}- 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterChangedEventArgs.#ctor(System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState})')
  - [Filters](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterChangedEventArgs-Filters 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterChangedEventArgs.Filters')
- [CompletionFilterReason](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterReason 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterReason')
  - [Deletion](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterReason-Deletion 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterReason.Deletion')
  - [FilterChange](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterReason-FilterChange 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterReason.FilterChange')
  - [Initial](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterReason-Initial 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterReason.Initial')
  - [Insertion](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterReason-Insertion 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterReason.Insertion')
- [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState')
  - [#ctor(filter,isAvailable)](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter,System-Boolean- 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState.#ctor(Microsoft.VisualStudio.Language.Intellisense.CompletionFilter,System.Boolean)')
  - [#ctor(filter,isAvailable,isSelected)](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter,System-Boolean,System-Boolean- 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState.#ctor(Microsoft.VisualStudio.Language.Intellisense.CompletionFilter,System.Boolean,System.Boolean)')
  - [Filter](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-Filter 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState.Filter')
  - [IsAvailable](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-IsAvailable 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState.IsAvailable')
  - [IsSelected](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-IsSelected 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState.IsSelected')
  - [WithAvailability(isAvailable)](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-WithAvailability-System-Boolean- 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState.WithAvailability(System.Boolean)')
  - [WithSelected(availability)](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-WithSelected-System-Boolean- 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState.WithSelected(System.Boolean)')
- [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem')
  - [#ctor(displayText,source)](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource- 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.#ctor(System.String,Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource)')
  - [#ctor(displayText,source,image,suffix)](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource,Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId- 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.#ctor(System.String,Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource,Microsoft.VisualStudio.Language.Intellisense.AccessibleImageId)')
  - [#ctor(displayText,source,image,suffix)](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource,Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilter}- 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.#ctor(System.String,Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource,Microsoft.VisualStudio.Language.Intellisense.AccessibleImageId,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilter})')
  - [#ctor(displayText,source,image,suffix)](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource,Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilter},System-String- 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.#ctor(System.String,Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource,Microsoft.VisualStudio.Language.Intellisense.AccessibleImageId,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilter},System.String)')
  - [#ctor(displayText,source,image,suffix)](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource,Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilter},System-String,System-Boolean- 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.#ctor(System.String,Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource,Microsoft.VisualStudio.Language.Intellisense.AccessibleImageId,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilter},System.String,System.Boolean)')
  - [#ctor(displayText,insertText,sortText,filterText,source,filters,useCustomCommit,image,suffix,attributeimages)](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource,Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilter},System-String,System-Boolean,System-String,System-String,System-String,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId}- 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.#ctor(System.String,Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource,Microsoft.VisualStudio.Language.Intellisense.AccessibleImageId,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilter},System.String,System.Boolean,System.String,System.String,System.String,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AccessibleImageId})')
  - [AttributeIcons](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-AttributeIcons 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.AttributeIcons')
  - [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.DisplayText')
  - [Filters](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-Filters 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.Filters')
  - [FilterText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-FilterText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.FilterText')
  - [Image](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-Image 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.Image')
  - [InsertText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-InsertText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.InsertText')
  - [Properties](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-Properties 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.Properties')
  - [SortText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-SortText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.SortText')
  - [Source](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-Source 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.Source')
  - [Suffix](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-Suffix 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.Suffix')
  - [UseCustomCommit](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-UseCustomCommit 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.UseCustomCommit')
- [CompletionItemEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItemEventArgs 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemEventArgs')
  - [#ctor()](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionItemEventArgs-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionItem- 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemEventArgs.#ctor(Microsoft.VisualStudio.Language.Intellisense.CompletionItem)')
  - [Item](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItemEventArgs-Item 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemEventArgs.Item')
- [CompletionItemSelectedEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelectedEventArgs 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemSelectedEventArgs')
  - [#ctor(selectedItem,suggestionModeSelected)](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelectedEventArgs-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionItem,System-Boolean- 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemSelectedEventArgs.#ctor(Microsoft.VisualStudio.Language.Intellisense.CompletionItem,System.Boolean)')
  - [SelectedItem](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelectedEventArgs-SelectedItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemSelectedEventArgs.SelectedItem')
  - [SuggestionModeSelected](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelectedEventArgs-SuggestionModeSelected 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemSelectedEventArgs.SuggestionModeSelected')
- [CompletionItemSelection](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelection 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemSelection')
  - [NoChange](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelection-NoChange 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemSelection.NoChange')
  - [Selected](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelection-Selected 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemSelection.Selected')
  - [SoftSelected](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelection-SoftSelected 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemSelection.SoftSelected')
- [CompletionItemsWithHighlightEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItemsWithHighlightEventArgs 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemsWithHighlightEventArgs')
  - [#ctor()](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionItemsWithHighlightEventArgs-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight}- 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemsWithHighlightEventArgs.#ctor(System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight})')
  - [Items](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItemsWithHighlightEventArgs-Items 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemsWithHighlightEventArgs.Items')
- [CompletionItemWithHighlight](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight')
  - [#ctor(completionItem)](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionItem- 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight.#ctor(Microsoft.VisualStudio.Language.Intellisense.CompletionItem)')
  - [#ctor(completionItem,highlightedSpans)](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionItem,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Text-Span}- 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight.#ctor(Microsoft.VisualStudio.Language.Intellisense.CompletionItem,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Text.Span})')
  - [CompletionItem](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight.CompletionItem')
  - [HighlightedSpans](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight-HighlightedSpans 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight.HighlightedSpans')
- [CompletionPresentationViewModel](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel 'Microsoft.VisualStudio.Language.Intellisense.CompletionPresentationViewModel')
  - [#ctor(items,filters,applicableSpan,useSoftSelection,useSuggestionMode,selectSuggestionMode,selectedItemIndex,suggestionModeItem)](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight},System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState},Microsoft-VisualStudio-Text-ITrackingSpan,System-Boolean,System-Boolean,System-Boolean,System-Int32,Microsoft-VisualStudio-Language-Intellisense-CompletionItem,System-String- 'Microsoft.VisualStudio.Language.Intellisense.CompletionPresentationViewModel.#ctor(System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight},System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState},Microsoft.VisualStudio.Text.ITrackingSpan,System.Boolean,System.Boolean,System.Boolean,System.Int32,Microsoft.VisualStudio.Language.Intellisense.CompletionItem,System.String)')
  - [ApplicableSpan](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-ApplicableSpan 'Microsoft.VisualStudio.Language.Intellisense.CompletionPresentationViewModel.ApplicableSpan')
  - [Filters](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-Filters 'Microsoft.VisualStudio.Language.Intellisense.CompletionPresentationViewModel.Filters')
  - [Items](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-Items 'Microsoft.VisualStudio.Language.Intellisense.CompletionPresentationViewModel.Items')
  - [SelectedItemIndex](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-SelectedItemIndex 'Microsoft.VisualStudio.Language.Intellisense.CompletionPresentationViewModel.SelectedItemIndex')
  - [SelectSuggestionMode](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-SelectSuggestionMode 'Microsoft.VisualStudio.Language.Intellisense.CompletionPresentationViewModel.SelectSuggestionMode')
  - [SuggestionModeDescription](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-SuggestionModeDescription 'Microsoft.VisualStudio.Language.Intellisense.CompletionPresentationViewModel.SuggestionModeDescription')
  - [SuggestionModeItem](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-SuggestionModeItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionPresentationViewModel.SuggestionModeItem')
  - [UseSoftSelection](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-UseSoftSelection 'Microsoft.VisualStudio.Language.Intellisense.CompletionPresentationViewModel.UseSoftSelection')
  - [UseSuggestionMode](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-UseSuggestionMode 'Microsoft.VisualStudio.Language.Intellisense.CompletionPresentationViewModel.UseSuggestionMode')
- [CompletionTrigger](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger 'Microsoft.VisualStudio.Language.Intellisense.CompletionTrigger')
  - [#ctor(reason,character)](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason,System-Char- 'Microsoft.VisualStudio.Language.Intellisense.CompletionTrigger.#ctor(Microsoft.VisualStudio.Language.Intellisense.CompletionTriggerReason,System.Char)')
  - [#ctor(reason)](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason- 'Microsoft.VisualStudio.Language.Intellisense.CompletionTrigger.#ctor(Microsoft.VisualStudio.Language.Intellisense.CompletionTriggerReason)')
  - [Character](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger-Character 'Microsoft.VisualStudio.Language.Intellisense.CompletionTrigger.Character')
  - [Reason](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger-Reason 'Microsoft.VisualStudio.Language.Intellisense.CompletionTrigger.Reason')
- [CompletionTriggerReason](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason 'Microsoft.VisualStudio.Language.Intellisense.CompletionTriggerReason')
  - [Deletion](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason-Deletion 'Microsoft.VisualStudio.Language.Intellisense.CompletionTriggerReason.Deletion')
  - [Insertion](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason-Insertion 'Microsoft.VisualStudio.Language.Intellisense.CompletionTriggerReason.Insertion')
  - [Invoke](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason-Invoke 'Microsoft.VisualStudio.Language.Intellisense.CompletionTriggerReason.Invoke')
  - [InvokeAndCommitIfUnique](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason-InvokeAndCommitIfUnique 'Microsoft.VisualStudio.Language.Intellisense.CompletionTriggerReason.InvokeAndCommitIfUnique')
  - [Snippets](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason-Snippets 'Microsoft.VisualStudio.Language.Intellisense.CompletionTriggerReason.Snippets')
- [FilteredCompletionModel](#T-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel 'Microsoft.VisualStudio.Language.Intellisense.FilteredCompletionModel')
  - [#ctor(items,selectedItemIndex)](#M-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight},System-Int32- 'Microsoft.VisualStudio.Language.Intellisense.FilteredCompletionModel.#ctor(System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight},System.Int32)')
  - [#ctor(items,selectedItemIndex,filters)](#M-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight},System-Int32,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState}- 'Microsoft.VisualStudio.Language.Intellisense.FilteredCompletionModel.#ctor(System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight},System.Int32,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState})')
  - [#ctor(items,selectedItemIndex,filters,selectionMode,uniqueItem)](#M-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight},System-Int32,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState},Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelection,Microsoft-VisualStudio-Language-Intellisense-CompletionItem- 'Microsoft.VisualStudio.Language.Intellisense.FilteredCompletionModel.#ctor(System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight},System.Int32,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState},Microsoft.VisualStudio.Language.Intellisense.CompletionItemSelection,Microsoft.VisualStudio.Language.Intellisense.CompletionItem)')
  - [Filters](#P-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-Filters 'Microsoft.VisualStudio.Language.Intellisense.FilteredCompletionModel.Filters')
  - [Items](#P-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-Items 'Microsoft.VisualStudio.Language.Intellisense.FilteredCompletionModel.Items')
  - [SelectedItemIndex](#P-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-SelectedItemIndex 'Microsoft.VisualStudio.Language.Intellisense.FilteredCompletionModel.SelectedItemIndex')
  - [SelectionMode](#P-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-SelectionMode 'Microsoft.VisualStudio.Language.Intellisense.FilteredCompletionModel.SelectionMode')
  - [UniqueItem](#P-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-UniqueItem 'Microsoft.VisualStudio.Language.Intellisense.FilteredCompletionModel.UniqueItem')
- [IAsyncCompletionBroker](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionBroker 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionBroker')
  - [GetSession(view)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionBroker-GetSession-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionBroker.GetSession(Microsoft.VisualStudio.Text.Editor.ITextView)')
  - [IsCompletionActive(view)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionBroker-IsCompletionActive-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionBroker.IsCompletionActive(Microsoft.VisualStudio.Text.Editor.ITextView)')
  - [IsCompletionSupported(view)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionBroker-IsCompletionSupported-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionBroker.IsCompletionSupported(Microsoft.VisualStudio.Text.Editor.ITextView)')
  - [ShouldTriggerCompletion(view,typeChar,triggerLocation)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionBroker-ShouldTriggerCompletion-Microsoft-VisualStudio-Text-Editor-ITextView,System-Char,Microsoft-VisualStudio-Text-SnapshotPoint- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionBroker.ShouldTriggerCompletion(Microsoft.VisualStudio.Text.Editor.ITextView,System.Char,Microsoft.VisualStudio.Text.SnapshotPoint)')
  - [TriggerCompletion(view,triggerLocation)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionBroker-TriggerCompletion-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-SnapshotPoint- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionBroker.TriggerCompletion(Microsoft.VisualStudio.Text.Editor.ITextView,Microsoft.VisualStudio.Text.SnapshotPoint)')
- [IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource')
  - [CustomCommit(view,buffer,item,applicableSpan,edit)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource-CustomCommit-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-ITextBuffer,Microsoft-VisualStudio-Language-Intellisense-CompletionItem,Microsoft-VisualStudio-Text-ITrackingSpan,System-Char,System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource.CustomCommit(Microsoft.VisualStudio.Text.Editor.ITextView,Microsoft.VisualStudio.Text.ITextBuffer,Microsoft.VisualStudio.Language.Intellisense.CompletionItem,Microsoft.VisualStudio.Text.ITrackingSpan,System.Char,System.Threading.CancellationToken)')
  - [GetCompletionContextAsync(trigger,triggerLocation)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource-GetCompletionContextAsync-Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger,Microsoft-VisualStudio-Text-SnapshotPoint,System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource.GetCompletionContextAsync(Microsoft.VisualStudio.Language.Intellisense.CompletionTrigger,Microsoft.VisualStudio.Text.SnapshotPoint,System.Threading.CancellationToken)')
  - [GetDescriptionAsync(item)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource-GetDescriptionAsync-Microsoft-VisualStudio-Language-Intellisense-CompletionItem,System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource.GetDescriptionAsync(Microsoft.VisualStudio.Language.Intellisense.CompletionItem,System.Threading.CancellationToken)')
  - [GetPotentialCommitCharacters()](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource-GetPotentialCommitCharacters 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource.GetPotentialCommitCharacters')
  - [HandleViewClosedAsync(view)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource-HandleViewClosedAsync-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource.HandleViewClosedAsync(Microsoft.VisualStudio.Text.Editor.ITextView)')
  - [ShouldCommitCompletion(typeChar,location)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource-ShouldCommitCompletion-System-Char,Microsoft-VisualStudio-Text-SnapshotPoint- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource.ShouldCommitCompletion(System.Char,Microsoft.VisualStudio.Text.SnapshotPoint)')
  - [ShouldTriggerCompletion(typeChar,location)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource-ShouldTriggerCompletion-System-Char,Microsoft-VisualStudio-Text-SnapshotPoint- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource.ShouldTriggerCompletion(System.Char,Microsoft.VisualStudio.Text.SnapshotPoint)')
- [IAsyncCompletionItemSourceProvider](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSourceProvider 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSourceProvider')
  - [GetOrCreate(textView)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSourceProvider-GetOrCreate-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSourceProvider.GetOrCreate(Microsoft.VisualStudio.Text.Editor.ITextView)')
- [IAsyncCompletionService](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionService 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionService')
  - [SortCompletionListAsync(initialList,snapshot,triggerReason,filterReason,applicableToSpan,availableFilters,token)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionService-SortCompletionListAsync-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItem},Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason,Microsoft-VisualStudio-Text-ITextSnapshot,Microsoft-VisualStudio-Text-ITrackingSpan,Microsoft-VisualStudio-Text-Editor-ITextView,System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionService.SortCompletionListAsync(System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItem},Microsoft.VisualStudio.Language.Intellisense.CompletionTriggerReason,Microsoft.VisualStudio.Text.ITextSnapshot,Microsoft.VisualStudio.Text.ITrackingSpan,Microsoft.VisualStudio.Text.Editor.ITextView,System.Threading.CancellationToken)')
  - [UpdateCompletionListAsync(sortedList,snapshot,triggerReason,filterReason,applicableToSpan,availableFilters,token)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionService-UpdateCompletionListAsync-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItem},Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason,Microsoft-VisualStudio-Language-Intellisense-CompletionFilterReason,Microsoft-VisualStudio-Text-ITextSnapshot,Microsoft-VisualStudio-Text-ITrackingSpan,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState},Microsoft-VisualStudio-Text-Editor-ITextView,System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionService.UpdateCompletionListAsync(System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItem},Microsoft.VisualStudio.Language.Intellisense.CompletionTriggerReason,Microsoft.VisualStudio.Language.Intellisense.CompletionFilterReason,Microsoft.VisualStudio.Text.ITextSnapshot,Microsoft.VisualStudio.Text.ITrackingSpan,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState},Microsoft.VisualStudio.Text.Editor.ITextView,System.Threading.CancellationToken)')
- [IAsyncCompletionServiceProvider](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionServiceProvider 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionServiceProvider')
  - [GetOrCreate(textView)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionServiceProvider-GetOrCreate-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionServiceProvider.GetOrCreate(Microsoft.VisualStudio.Text.Editor.ITextView)')
- [IAsyncCompletionSession](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionSession')
  - [TextView](#P-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-TextView 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionSession.TextView')
  - [Commit(token,char)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-Commit-System-Threading-CancellationToken,System-Char- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionSession.Commit(System.Threading.CancellationToken,System.Char)')
  - [CommitIfUnique(token)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-CommitIfUnique-System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionSession.CommitIfUnique(System.Threading.CancellationToken)')
  - [Dismiss()](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-Dismiss 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionSession.Dismiss')
  - [GetSelectedItem()](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-GetSelectedItem-System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionSession.GetSelectedItem(System.Threading.CancellationToken)')
  - [GetVisibleItems()](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-GetVisibleItems-System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionSession.GetVisibleItems(System.Threading.CancellationToken)')
  - [OpenOrUpdate(view,trigger,applicableSpan,triggerLocation)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-OpenOrUpdate-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger,Microsoft-VisualStudio-Text-SnapshotPoint- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionSession.OpenOrUpdate(Microsoft.VisualStudio.Text.Editor.ITextView,Microsoft.VisualStudio.Language.Intellisense.CompletionTrigger,Microsoft.VisualStudio.Text.SnapshotPoint)')
  - [ShouldCommit(edit,triggerLocation)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-ShouldCommit-Microsoft-VisualStudio-Text-Editor-ITextView,System-Char,Microsoft-VisualStudio-Text-SnapshotPoint- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionSession.ShouldCommit(Microsoft.VisualStudio.Text.Editor.ITextView,System.Char,Microsoft.VisualStudio.Text.SnapshotPoint)')
- [IAsyncQuickInfoBroker](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoBroker 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoBroker')
  - [GetSession(textView)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoBroker-GetSession-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoBroker.GetSession(Microsoft.VisualStudio.Text.Editor.ITextView)')
  - [TriggerQuickInfoAsync(cancellationToken,textView,triggerPoint,options)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoBroker-TriggerQuickInfoAsync-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-ITrackingPoint,Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionOptions,System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoBroker.TriggerQuickInfoAsync(Microsoft.VisualStudio.Text.Editor.ITextView,Microsoft.VisualStudio.Text.ITrackingPoint,Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionOptions,System.Threading.CancellationToken)')
- [IAsyncQuickInfoSession](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSession')
  - [ApplicableToSpan](#P-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-ApplicableToSpan 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSession.ApplicableToSpan')
  - [Content](#P-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-Content 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSession.Content')
  - [HasInteractiveContent](#P-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-HasInteractiveContent 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSession.HasInteractiveContent')
  - [Options](#P-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-Options 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSession.Options')
  - [State](#P-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-State 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSession.State')
  - [TextView](#P-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-TextView 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSession.TextView')
  - [DismissAsync()](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-DismissAsync 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSession.DismissAsync')
  - [GetTriggerPoint(textBuffer)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-GetTriggerPoint-Microsoft-VisualStudio-Text-ITextBuffer- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSession.GetTriggerPoint(Microsoft.VisualStudio.Text.ITextBuffer)')
  - [GetTriggerPoint(snapshot)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-GetTriggerPoint-Microsoft-VisualStudio-Text-ITextSnapshot- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSession.GetTriggerPoint(Microsoft.VisualStudio.Text.ITextSnapshot)')
- [IAsyncQuickInfoSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSource')
  - [GetQuickInfoItemAsync(session,cancellationToken)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSource-GetQuickInfoItemAsync-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession,System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSource.GetQuickInfoItemAsync(Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSession,System.Threading.CancellationToken)')
- [IAsyncQuickInfoSourceProvider](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSourceProvider 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSourceProvider')
  - [TryCreateQuickInfoSource(textBuffer)](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSourceProvider-TryCreateQuickInfoSource-Microsoft-VisualStudio-Text-ITextBuffer- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSourceProvider.TryCreateQuickInfoSource(Microsoft.VisualStudio.Text.ITextBuffer)')
- [ICompletionPresenter](#T-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenter 'Microsoft.VisualStudio.Language.Intellisense.ICompletionPresenter')
  - [Close()](#M-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenter-Close 'Microsoft.VisualStudio.Language.Intellisense.ICompletionPresenter.Close')
  - [Open(presentation)](#M-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenter-Open-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel- 'Microsoft.VisualStudio.Language.Intellisense.ICompletionPresenter.Open(Microsoft.VisualStudio.Language.Intellisense.CompletionPresentationViewModel)')
  - [Update(presentation)](#M-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenter-Update-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel- 'Microsoft.VisualStudio.Language.Intellisense.ICompletionPresenter.Update(Microsoft.VisualStudio.Language.Intellisense.CompletionPresentationViewModel)')
- [ICompletionPresenterProvider](#T-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenterProvider 'Microsoft.VisualStudio.Language.Intellisense.ICompletionPresenterProvider')
  - [ResultsPerPage](#P-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenterProvider-ResultsPerPage 'Microsoft.VisualStudio.Language.Intellisense.ICompletionPresenterProvider.ResultsPerPage')
  - [GetOrCreate(textView)](#M-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenterProvider-GetOrCreate-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.ICompletionPresenterProvider.GetOrCreate(Microsoft.VisualStudio.Text.Editor.ITextView)')
- [IInteractiveQuickInfoContent](#T-Microsoft-VisualStudio-Language-Intellisense-IInteractiveQuickInfoContent 'Microsoft.VisualStudio.Language.Intellisense.IInteractiveQuickInfoContent')
  - [IsMouseOverAggregated](#P-Microsoft-VisualStudio-Language-Intellisense-IInteractiveQuickInfoContent-IsMouseOverAggregated 'Microsoft.VisualStudio.Language.Intellisense.IInteractiveQuickInfoContent.IsMouseOverAggregated')
  - [KeepQuickInfoOpen](#P-Microsoft-VisualStudio-Language-Intellisense-IInteractiveQuickInfoContent-KeepQuickInfoOpen 'Microsoft.VisualStudio.Language.Intellisense.IInteractiveQuickInfoContent.KeepQuickInfoOpen')
- [ILegacyQuickInfoBrokerSupport](#T-Microsoft-Internal-VisualStudio-Language-Intellisense-ILegacyQuickInfoBrokerSupport 'Microsoft.Internal.VisualStudio.Language.Intellisense.ILegacyQuickInfoBrokerSupport')
  - [TriggerQuickInfoAsync()](#M-Microsoft-Internal-VisualStudio-Language-Intellisense-ILegacyQuickInfoBrokerSupport-TriggerQuickInfoAsync-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-ITrackingPoint,Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionOptions,System-Threading-CancellationToken,Microsoft-VisualStudio-Utilities-PropertyCollection- 'Microsoft.Internal.VisualStudio.Language.Intellisense.ILegacyQuickInfoBrokerSupport.TriggerQuickInfoAsync(Microsoft.VisualStudio.Text.Editor.ITextView,Microsoft.VisualStudio.Text.ITrackingPoint,Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionOptions,System.Threading.CancellationToken,Microsoft.VisualStudio.Utilities.PropertyCollection)')
- [ILegacyQuickInfoMetadata](#T-Microsoft-Internal-VisualStudio-Language-Intellisense-ILegacyQuickInfoMetadata 'Microsoft.Internal.VisualStudio.Language.Intellisense.ILegacyQuickInfoMetadata')
- [ILegacyQuickInfoSource](#T-Microsoft-Internal-VisualStudio-Language-Intellisense-ILegacyQuickInfoSource 'Microsoft.Internal.VisualStudio.Language.Intellisense.ILegacyQuickInfoSource')
  - [AugmentQuickInfoSession()](#M-Microsoft-Internal-VisualStudio-Language-Intellisense-ILegacyQuickInfoSource-AugmentQuickInfoSession-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession,System-Collections-Generic-IList{System-Object},Microsoft-VisualStudio-Text-ITrackingSpan@- 'Microsoft.Internal.VisualStudio.Language.Intellisense.ILegacyQuickInfoSource.AugmentQuickInfoSession(Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSession,System.Collections.Generic.IList{System.Object},Microsoft.VisualStudio.Text.ITrackingSpan@)')
- [ILegacyQuickInfoSourcesSupport](#T-Microsoft-Internal-VisualStudio-Language-Intellisense-ILegacyQuickInfoSourcesSupport 'Microsoft.Internal.VisualStudio.Language.Intellisense.ILegacyQuickInfoSourcesSupport')
  - [LegacySources](#P-Microsoft-Internal-VisualStudio-Language-Intellisense-ILegacyQuickInfoSourcesSupport-LegacySources 'Microsoft.Internal.VisualStudio.Language.Intellisense.ILegacyQuickInfoSourcesSupport.LegacySources')
- [QuickInfoItem](#T-Microsoft-VisualStudio-Language-Intellisense-QuickInfoItem 'Microsoft.VisualStudio.Language.Intellisense.QuickInfoItem')
  - [#ctor(applicableToSpan,item)](#M-Microsoft-VisualStudio-Language-Intellisense-QuickInfoItem-#ctor-Microsoft-VisualStudio-Text-ITrackingSpan,System-Object- 'Microsoft.VisualStudio.Language.Intellisense.QuickInfoItem.#ctor(Microsoft.VisualStudio.Text.ITrackingSpan,System.Object)')
  - [ApplicableToSpan](#P-Microsoft-VisualStudio-Language-Intellisense-QuickInfoItem-ApplicableToSpan 'Microsoft.VisualStudio.Language.Intellisense.QuickInfoItem.ApplicableToSpan')
  - [Item](#P-Microsoft-VisualStudio-Language-Intellisense-QuickInfoItem-Item 'Microsoft.VisualStudio.Language.Intellisense.QuickInfoItem.Item')
- [QuickInfoSessionOptions](#T-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionOptions 'Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionOptions')
  - [None](#F-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionOptions-None 'Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionOptions.None')
  - [TrackMouse](#F-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionOptions-TrackMouse 'Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionOptions.TrackMouse')
- [QuickInfoSessionState](#T-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionState 'Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionState')
  - [Calculating](#F-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionState-Calculating 'Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionState.Calculating')
  - [Created](#F-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionState-Created 'Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionState.Created')
  - [Dismissed](#F-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionState-Dismissed 'Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionState.Dismissed')
  - [Visible](#F-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionState-Visible 'Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionState.Visible')
- [QuickInfoSessionStateChangedEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionStateChangedEventArgs 'Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionStateChangedEventArgs')
  - [#ctor(oldState,newState)](#M-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionStateChangedEventArgs-#ctor-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionState,Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionState- 'Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionStateChangedEventArgs.#ctor(Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionState,Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionState)')
  - [NewState](#P-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionStateChangedEventArgs-NewState 'Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionStateChangedEventArgs.NewState')
  - [OldState](#P-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionStateChangedEventArgs-OldState 'Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionStateChangedEventArgs.OldState')

<a name='assembly'></a>
# Microsoft.VisualStudio.Language [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-Microsoft-VisualStudio-Language-Intellisense-CompletionClosedEventArgs'></a>
## CompletionClosedEventArgs [#](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionClosedEventArgs 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

This class is used to notify completion's logic when the UI closes

<a name='M-Microsoft-VisualStudio-Language-Intellisense-CompletionClosedEventArgs-#ctor-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### #ctor(textView) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionClosedEventArgs-#ctor-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs instance of [CompletionClosedEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionClosedEventArgs 'Microsoft.VisualStudio.Language.Intellisense.CompletionClosedEventArgs').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| textView | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | [ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') that hosted this completion UI |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-CompletionContext'></a>
## CompletionContext [#](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionContext 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

This type is used to transfer data from [IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource') to [IAsyncCompletionBroker](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionBroker 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionBroker') and further to [IAsyncCompletionService](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionService 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionService')

<a name='M-Microsoft-VisualStudio-Language-Intellisense-CompletionContext-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItem},Microsoft-VisualStudio-Text-SnapshotSpan-'></a>
### #ctor(items,applicableSpan) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionContext-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItem},Microsoft-VisualStudio-Text-SnapshotSpan- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [CompletionContext](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionContext 'Microsoft.VisualStudio.Language.Intellisense.CompletionContext') with [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem') applicable to a [SnapshotSpan](#T-Microsoft-VisualStudio-Text-SnapshotSpan 'Microsoft.VisualStudio.Text.SnapshotSpan')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItem}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItem}') | Available completion items |
| applicableSpan | [Microsoft.VisualStudio.Text.SnapshotSpan](#T-Microsoft-VisualStudio-Text-SnapshotSpan 'Microsoft.VisualStudio.Text.SnapshotSpan') | Completion list will be filtered by contents of this span |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-CompletionContext-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItem},Microsoft-VisualStudio-Text-SnapshotSpan,System-Boolean,System-Boolean,System-String-'></a>
### #ctor(items,applicableToSpan,availableFilters,useSoftSelection,useSuggestionMode,suggestionModeDescription) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionContext-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItem},Microsoft-VisualStudio-Text-SnapshotSpan,System-Boolean,System-Boolean,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [CompletionContext](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionContext 'Microsoft.VisualStudio.Language.Intellisense.CompletionContext') with [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem') applicable to a [SnapshotSpan](#T-Microsoft-VisualStudio-Text-SnapshotSpan 'Microsoft.VisualStudio.Text.SnapshotSpan'), [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilter') available for these items and instructions on suggestion mode and soft selection.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItem}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItem}') | Available completion items |
| applicableToSpan | [Microsoft.VisualStudio.Text.SnapshotSpan](#T-Microsoft-VisualStudio-Text-SnapshotSpan 'Microsoft.VisualStudio.Text.SnapshotSpan') | Completion list will be filtered by contents of this span |
| availableFilters | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Completion filters available for these completion items |
| useSoftSelection | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether UI should use soft selection |
| useSuggestionMode | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Whether UI should enter suggestion mode |

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionContext-ApplicableToSpan'></a>
### ApplicableToSpan `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionContext-ApplicableToSpan 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Location pertinent to the completion items

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionContext-Items'></a>
### Items `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionContext-Items 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set of completion items available at a location

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionContext-SuggestionModeDescription'></a>
### SuggestionModeDescription `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionContext-SuggestionModeDescription 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Displayed when UI is in suggestion mode, yet there is no code to suggest

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionContext-UseSoftSelection'></a>
### UseSoftSelection `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionContext-UseSoftSelection 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

When set to true, the completion list will be initially soft-selected. Soft selection means that typing commit characters will not commit the item. The item may be committed only by using TAB or double-clicking. Soft selection is represented by a border around the item, without a background fill. Selecting another item automatically disables soft selection and enables full selection.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionContext-UseSuggestionMode'></a>
### UseSuggestionMode `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionContext-UseSuggestionMode 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

When set to true, the completion list will be in the "builder" mode, such that hitting Space will not commit it, but append it to the constructed item.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter'></a>
## CompletionFilter [#](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

Identifies a filter that toggles exclusive display of [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem')s that reference it.

##### Example

static CompletionFilter MyFilter = new CompletionFilter("My items", "m", MyItemsImageMoniker);

##### Remarks

These instances should be singletons. All [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem')s that should be filtered using the same filter button must use the same reference to the instance of [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilter').

<a name='M-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter-#ctor-System-String,System-String,Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId-'></a>
### #ctor(displayText,accessKey,image) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter-#ctor-System-String,System-String,Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs an instance of CompletionFilter.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| displayText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Name of this filter |
| accessKey | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Key used in a keyboard shortcut that toggles this filter. |
| image | [Microsoft.VisualStudio.Language.Intellisense.AccessibleImageId](#T-Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId 'Microsoft.VisualStudio.Language.Intellisense.AccessibleImageId') | ImageId that represents this filter |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter-AccessKey'></a>
### AccessKey `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter-AccessKey 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Key used in a keyboard shortcut that toggles this filter.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter-DisplayText'></a>
### DisplayText `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter-DisplayText 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Name of this filter.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter-Image'></a>
### Image `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter-Image 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

[AccessibleImageId](#T-Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId 'Microsoft.VisualStudio.Language.Intellisense.AccessibleImageId') that represents this filter.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterChangedEventArgs'></a>
## CompletionFilterChangedEventArgs [#](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterChangedEventArgs 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

This class is used to notify completion's logic of selection change in the filter UI

<a name='M-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterChangedEventArgs-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState}-'></a>
### #ctor(filters) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterChangedEventArgs-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs instance of [CompletionFilterChangedEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterChangedEventArgs 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterChangedEventArgs').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filters | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState}') | Current state of the filters |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterChangedEventArgs-Filters'></a>
### Filters `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterChangedEventArgs-Filters 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Current state of the filters

<a name='T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterReason'></a>
## CompletionFilterReason [#](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterReason 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

Describes the kind of action that triggered completion to filter.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterReason-Deletion'></a>
### Deletion `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterReason-Deletion 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion was triggered via an action deleting a character from the document.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterReason-FilterChange'></a>
### FilterChange `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterReason-FilterChange 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Update was triggered by changing filters

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterReason-Initial'></a>
### Initial `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterReason-Initial 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion was triggered by a direct invocation of the completion feature using the Edit.ListMember command.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterReason-Insertion'></a>
### Insertion `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterReason-Insertion 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion was triggered via an action inserting a character into the document.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState'></a>
## CompletionFilterWithState [#](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

Immutable data transfer object used to communicate between the completion session and completion UI

<a name='M-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter,System-Boolean-'></a>
### #ctor(filter,isAvailable) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs a new instance of [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | [Microsoft.VisualStudio.Language.Intellisense.CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilter') | Reference to [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilter') |
| isAvailable | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether this [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilter') is available |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter,System-Boolean,System-Boolean-'></a>
### #ctor(filter,isAvailable,isSelected) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter,System-Boolean,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs a new instance of [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState') when selected state is known.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | [Microsoft.VisualStudio.Language.Intellisense.CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilter') | Reference to [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilter') |
| isAvailable | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether this [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilter') is available |
| isSelected | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether this [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilter') is selected |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-Filter'></a>
### Filter `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-Filter 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Reference to the completion filter

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-IsAvailable'></a>
### IsAvailable `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-IsAvailable 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether the filter is available. Filter should be available when there are visible [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem')s that define this [Filter](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-Filter 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState.Filter') in their [Filters](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-Filters 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.Filters')

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-IsSelected'></a>
### IsSelected `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-IsSelected 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether the filter is selected by the user.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-WithAvailability-System-Boolean-'></a>
### WithAvailability(isAvailable) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-WithAvailability-System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns instance of [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState') with specified [IsAvailable](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-IsAvailable 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState.IsAvailable')

##### Returns

Updated instance of [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| isAvailable | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Value to use for [IsAvailable](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-IsAvailable 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState.IsAvailable') |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-WithSelected-System-Boolean-'></a>
### WithSelected(availability) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-WithSelected-System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns instance of [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState') with specified [IsSelected](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-IsSelected 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState.IsSelected')

##### Returns

Updated instance of [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| availability | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Value to use for [IsSelected](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState-IsSelected 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState.IsSelected') |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem'></a>
## CompletionItem [#](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

This class, returned from [IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource'), represents a single entry to be displayed in the completion UI. This class implements [IPropertyOwner](#T-Microsoft-VisualStudio-Utilities-IPropertyOwner 'Microsoft.VisualStudio.Utilities.IPropertyOwner')

<a name='M-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource-'></a>
### #ctor(displayText,source) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a completion item whose [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.DisplayText'), [InsertText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-InsertText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.InsertText'), [SortText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-SortText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.SortText') and [FilterText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-FilterText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.FilterText') are all the same, and there are no image, filter, suffix, attribute images nor custom commit behavior associated with this item.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| displayText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Text to use in the UI, when sorting, filtering and completing |
| source | [Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource') | Reference to [IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource') that created this item |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource,Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId-'></a>
### #ctor(displayText,source,image,suffix) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource,Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a completion item whose [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.DisplayText'), [InsertText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-InsertText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.InsertText'), [SortText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-SortText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.SortText') and [FilterText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-FilterText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.FilterText') are all the same, there is an image, and there are no filter, suffix, attribute images, suffix nor custom commit behavior associated with this item.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| displayText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Text to use in the UI, when sorting, filtering and completing |
| source | [Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource') | Reference to [IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource') that created this item |
| image | [Microsoft.VisualStudio.Language.Intellisense.AccessibleImageId](#T-Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId 'Microsoft.VisualStudio.Language.Intellisense.AccessibleImageId') | Image displayed in the UI |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource,Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilter}-'></a>
### #ctor(displayText,source,image,suffix) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource,Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilter}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a completion item whose [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.DisplayText'), [InsertText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-InsertText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.InsertText'), [SortText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-SortText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.SortText') and [FilterText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-FilterText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.FilterText') are all the same, there is an image, filters, and there are no suffix, attribute images nor custom commit behavior associated with this item.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| displayText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Text to use in the UI, when sorting, filtering and completing |
| source | [Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource') | Reference to [IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource') that created this item |
| image | [Microsoft.VisualStudio.Language.Intellisense.AccessibleImageId](#T-Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId 'Microsoft.VisualStudio.Language.Intellisense.AccessibleImageId') | Image displayed in the UI |
| suffix | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilter}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilter}') | Additional text to display in the UI |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource,Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilter},System-String-'></a>
### #ctor(displayText,source,image,suffix) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource,Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilter},System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a completion item whose [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.DisplayText'), [InsertText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-InsertText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.InsertText'), [SortText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-SortText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.SortText') and [FilterText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-FilterText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.FilterText') are all the same, there is an image, filters, suffix, and there are no custom commit behavior nor attribute images associated with this item.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| displayText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Text to use in the UI, when sorting, filtering and completing |
| source | [Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource') | Reference to [IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource') that created this item |
| image | [Microsoft.VisualStudio.Language.Intellisense.AccessibleImageId](#T-Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId 'Microsoft.VisualStudio.Language.Intellisense.AccessibleImageId') | Image displayed in the UI |
| suffix | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilter}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilter}') | Additional text to display in the UI |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource,Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilter},System-String,System-Boolean-'></a>
### #ctor(displayText,source,image,suffix) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource,Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilter},System-String,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a completion item whose [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.DisplayText'), [InsertText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-InsertText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.InsertText'), [SortText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-SortText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.SortText') and [FilterText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-FilterText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.FilterText') are all the same, there is an image, filters, suffix, custom commit behavior and there are no attribute images associated with this item.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| displayText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Text to use in the UI, when sorting, filtering and completing |
| source | [Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource') | Reference to [IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource') that created this item |
| image | [Microsoft.VisualStudio.Language.Intellisense.AccessibleImageId](#T-Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId 'Microsoft.VisualStudio.Language.Intellisense.AccessibleImageId') | Image displayed in the UI |
| suffix | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilter}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilter}') | Additional text to display in the UI |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource,Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilter},System-String,System-Boolean,System-String,System-String,System-String,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId}-'></a>
### #ctor(displayText,insertText,sortText,filterText,source,filters,useCustomCommit,image,suffix,attributeimages) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource,Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilter},System-String,System-Boolean,System-String,System-String,System-String,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a completion item, allowing customization of all of its properties.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| displayText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Text used in the UI |
| insertText | [Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource') | Text inserted when completing this item |
| sortText | [Microsoft.VisualStudio.Language.Intellisense.AccessibleImageId](#T-Microsoft-VisualStudio-Language-Intellisense-AccessibleImageId 'Microsoft.VisualStudio.Language.Intellisense.AccessibleImageId') | Text used by [IAsyncCompletionService](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionService 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionService') when sorting against other items |
| filterText | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilter}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilter}') | Text used by [IAsyncCompletionService](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionService 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionService') when matching against the applicable span |
| source | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Reference to [IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource') that created this item |
| filters | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | [ImmutableArray](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray') of references to [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilter')s applicable to this item |
| useCustomCommit | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Whether or not to invoke item's [Source](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-Source 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.Source')'s custom commit method when completing this item |
| image | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Image displayed in the UI |
| suffix | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Additional text to display in the UI |
| attributeimages | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AccessibleImageId}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AccessibleImageId}') | Additional images to display in the UI |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-AttributeIcons'></a>
### AttributeIcons `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-AttributeIcons 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Additional images to display in the UI. Usually, these images are displayed on the far right side of the UI.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-DisplayText'></a>
### DisplayText `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-DisplayText 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Text used in the UI

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-Filters'></a>
### Filters `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-Filters 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

[ImmutableArray](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray') of references to [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilter')s applicable to this item

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-FilterText'></a>
### FilterText `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-FilterText 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Text used by [IAsyncCompletionService](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionService 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionService') when matching against the applicable span

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-Image'></a>
### Image `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-Image 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Image displayed in the UI

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-InsertText'></a>
### InsertText `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-InsertText 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Text inserted when completing this item

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-Properties'></a>
### Properties `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-Properties 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The collection of properties controlled by the property owner. See [Properties](#P-Microsoft-VisualStudio-Utilities-IPropertyOwner-Properties 'Microsoft.VisualStudio.Utilities.IPropertyOwner.Properties')

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-SortText'></a>
### SortText `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-SortText 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Text used by [IAsyncCompletionService](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionService 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionService') when sorting against other items

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-Source'></a>
### Source `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-Source 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Reference to the instance that will provide tooltip and custom commit method. Usually it is the same instance as the one that created this [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem')

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-Suffix'></a>
### Suffix `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-Suffix 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Additional text to display in the UI, after [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.DisplayText'). This text has less emphasis than [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.DisplayText') and is usually right-aligned.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-UseCustomCommit'></a>
### UseCustomCommit `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-UseCustomCommit 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether or not to invoke item's [Source](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-Source 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.Source')'s custom commit method when completing this item

<a name='T-Microsoft-VisualStudio-Language-Intellisense-CompletionItemEventArgs'></a>
## CompletionItemEventArgs [#](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItemEventArgs 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

This class is used to notify of an operation that affects a single [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem').

<a name='M-Microsoft-VisualStudio-Language-Intellisense-CompletionItemEventArgs-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-'></a>
### #ctor() `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionItemEventArgs-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionItem- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs instance of [CompletionItemEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItemEventArgs 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemEventArgs').

##### Parameters

This constructor has no parameters.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionItemEventArgs-Item'></a>
### Item `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItemEventArgs-Item 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Relevant item

<a name='T-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelectedEventArgs'></a>
## CompletionItemSelectedEventArgs [#](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelectedEventArgs 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

This class is used to notify completion's logic of selecting through the UI

<a name='M-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelectedEventArgs-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionItem,System-Boolean-'></a>
### #ctor(selectedItem,suggestionModeSelected) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelectedEventArgs-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionItem,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs instance of [CompletionItemSelectedEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelectedEventArgs 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemSelectedEventArgs').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| selectedItem | [Microsoft.VisualStudio.Language.Intellisense.CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem') | User-selected item |
| suggestionModeSelected | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether the selected item is a suggestion mode item |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelectedEventArgs-SelectedItem'></a>
### SelectedItem `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelectedEventArgs-SelectedItem 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Selected item. Might be null if there is no selection

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelectedEventArgs-SuggestionModeSelected'></a>
### SuggestionModeSelected `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelectedEventArgs-SuggestionModeSelected 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether selected item is a suggestion mode item

<a name='T-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelection'></a>
## CompletionItemSelection [#](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelection 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelection-NoChange'></a>
### NoChange `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelection-NoChange 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Don't change the current selection mode.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelection-Selected'></a>
### Selected `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelection-Selected 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set selection mode to regular selection: item is committed using Tab, mouse, enter and commit characters.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelection-SoftSelected'></a>
### SoftSelected `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelection-SoftSelected 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set selection mode to soft selection: item is committed only using Tab or mouse.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-CompletionItemsWithHighlightEventArgs'></a>
## CompletionItemsWithHighlightEventArgs [#](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItemsWithHighlightEventArgs 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

This class is used to notify of an operation that affects multiple [CompletionItemWithHighlight](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight')s.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-CompletionItemsWithHighlightEventArgs-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight}-'></a>
### #ctor() `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionItemsWithHighlightEventArgs-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs instance of [CompletionItemEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItemEventArgs 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemEventArgs').

##### Parameters

This constructor has no parameters.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionItemsWithHighlightEventArgs-Items'></a>
### Items `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItemsWithHighlightEventArgs-Items 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Relevant items

<a name='T-Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight'></a>
## CompletionItemWithHighlight [#](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

Wraps [CompletionItem](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight.CompletionItem') with information about highlighted parts of its [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.DisplayText').

<a name='M-Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-'></a>
### #ctor(completionItem) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionItem- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [CompletionItemWithHighlight](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight') without any highlighting. Used when the [CompletionItem](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight.CompletionItem') appears in the completion list without being a text match.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| completionItem | [Microsoft.VisualStudio.Language.Intellisense.CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem') | Instance of the [CompletionItem](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight.CompletionItem') |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionItem,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Text-Span}-'></a>
### #ctor(completionItem,highlightedSpans) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionItem,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Text-Span}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [CompletionItemWithHighlight](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight') with given highlighting. Used when text used to filter the completion list can be found in the [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.DisplayText').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| completionItem | [Microsoft.VisualStudio.Language.Intellisense.CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem') | Instance of the [CompletionItem](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight.CompletionItem') |
| highlightedSpans | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Text.Span}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Text.Span}') | [Span](#T-Microsoft-VisualStudio-Text-Span 'Microsoft.VisualStudio.Text.Span')s of [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.DisplayText') to highlight |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight-CompletionItem'></a>
### CompletionItem `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight-CompletionItem 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The completion item

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight-HighlightedSpans'></a>
### HighlightedSpans `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight-HighlightedSpans 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Which parts of [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.DisplayText') to highlight

<a name='T-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel'></a>
## CompletionPresentationViewModel [#](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

This class contains completion items, filters and other pieces of information used by [ICompletionPresenter](#T-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenter 'Microsoft.VisualStudio.Language.Intellisense.ICompletionPresenter') to render the completion UI.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight},System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState},Microsoft-VisualStudio-Text-ITrackingSpan,System-Boolean,System-Boolean,System-Boolean,System-Int32,Microsoft-VisualStudio-Language-Intellisense-CompletionItem,System-String-'></a>
### #ctor(items,filters,applicableSpan,useSoftSelection,useSuggestionMode,selectSuggestionMode,selectedItemIndex,suggestionModeItem) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight},System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState},Microsoft-VisualStudio-Text-ITrackingSpan,System-Boolean,System-Boolean,System-Boolean,System-Int32,Microsoft-VisualStudio-Language-Intellisense-CompletionItem,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [CompletionPresentationViewModel](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel 'Microsoft.VisualStudio.Language.Intellisense.CompletionPresentationViewModel')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight}') | Completion items to display with their highlighted spans |
| filters | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState}') | Completion filters with their available and selected state |
| applicableSpan | [Microsoft.VisualStudio.Text.ITrackingSpan](#T-Microsoft-VisualStudio-Text-ITrackingSpan 'Microsoft.VisualStudio.Text.ITrackingSpan') | Span pertinent to the completion session |
| useSoftSelection | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Controls whether selected item should be soft selected |
| useSuggestionMode | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Controls whether suggestion mode item is visible |
| selectSuggestionMode | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Controls whether suggestion mode item is selected |
| selectedItemIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Controls which item is selected. Use -1 in suggestion mode |
| suggestionModeItem | [Microsoft.VisualStudio.Language.Intellisense.CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem') | Suggestion mode item to display |

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-ApplicableSpan'></a>
### ApplicableSpan `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-ApplicableSpan 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Span pertinent to the completion session.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-Filters'></a>
### Filters `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-Filters 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion filters with their available and selected state.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-Items'></a>
### Items `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-Items 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion items to display with their highlighted spans.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-SelectedItemIndex'></a>
### SelectedItemIndex `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-SelectedItemIndex 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Controls which item is selected. Use -1 in suggestion mode.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-SelectSuggestionMode'></a>
### SelectSuggestionMode `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-SelectSuggestionMode 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Controls whether suggestion mode item is selected.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-SuggestionModeDescription'></a>
### SuggestionModeDescription `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-SuggestionModeDescription 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Text to display when [SuggestionModeItem](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-SuggestionModeItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionPresentationViewModel.SuggestionModeItem')'s [InsertText](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-InsertText 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.InsertText') is empty.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-SuggestionModeItem'></a>
### SuggestionModeItem `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-SuggestionModeItem 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Suggestion mode item to display.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-UseSoftSelection'></a>
### UseSoftSelection `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-UseSoftSelection 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Controls whether selected item should be soft selected.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-UseSuggestionMode'></a>
### UseSuggestionMode `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-UseSuggestionMode 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Controls whether suggestion mode item is visible.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger'></a>
## CompletionTrigger [#](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

What triggered the completion (but not where it happened)

<a name='M-Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason,System-Char-'></a>
### #ctor(reason,character) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason,System-Char- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a [CompletionTrigger](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger 'Microsoft.VisualStudio.Language.Intellisense.CompletionTrigger') associated with a text edit

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reason | [Microsoft.VisualStudio.Language.Intellisense.CompletionTriggerReason](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason 'Microsoft.VisualStudio.Language.Intellisense.CompletionTriggerReason') | The kind of action that triggered completion to start |
| character | [System.Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') | Character that triggered completion |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason-'></a>
### #ctor(reason) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a [CompletionTrigger](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger 'Microsoft.VisualStudio.Language.Intellisense.CompletionTrigger') not associated with a text edit

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reason | [Microsoft.VisualStudio.Language.Intellisense.CompletionTriggerReason](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason 'Microsoft.VisualStudio.Language.Intellisense.CompletionTriggerReason') | The kind of action that triggered completion to start |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger-Character'></a>
### Character `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger-Character 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The text edit associated with the triggering action.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger-Reason'></a>
### Reason `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger-Reason 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The reason that completion was started.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason'></a>
## CompletionTriggerReason [#](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

Describes the kind of action that initially triggered completion to open.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason-Deletion'></a>
### Deletion `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason-Deletion 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion was triggered via an action deleting a character from the document.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason-Insertion'></a>
### Insertion `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason-Insertion 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion was triggered via an action inserting a character into the document.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason-Invoke'></a>
### Invoke `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason-Invoke 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion was triggered by a direct invocation of the completion feature using the Edit.ListMember command.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason-InvokeAndCommitIfUnique'></a>
### InvokeAndCommitIfUnique `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason-InvokeAndCommitIfUnique 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion was triggered with a request to commit if a single item would be selected using the Edit.CompleteWord command.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason-Snippets'></a>
### Snippets `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason-Snippets 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion was triggered for snippets only.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel'></a>
## FilteredCompletionModel [#](#T-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

This class, returned from [IAsyncCompletionService](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionService 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionService'), contains completion items to display in the UI, recommended item to display, selection mode and available filters.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight},System-Int32-'></a>
### #ctor(items,selectedItemIndex) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight},System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [FilteredCompletionModel](#T-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel 'Microsoft.VisualStudio.Language.Intellisense.FilteredCompletionModel') without completion filters.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight}') | Items to display in the completion UI. |
| selectedItemIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Recommended item index to select. |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight},System-Int32,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState}-'></a>
### #ctor(items,selectedItemIndex,filters) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight},System-Int32,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [FilteredCompletionModel](#T-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel 'Microsoft.VisualStudio.Language.Intellisense.FilteredCompletionModel') with completion filters.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight}') | Items to display in the completion UI. |
| selectedItemIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Recommended item index to select. |
| filters | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState}') | Completion filters with their availability and selection state. |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight},System-Int32,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState},Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelection,Microsoft-VisualStudio-Language-Intellisense-CompletionItem-'></a>
### #ctor(items,selectedItemIndex,filters,selectionMode,uniqueItem) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItemWithHighlight},System-Int32,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState},Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelection,Microsoft-VisualStudio-Language-Intellisense-CompletionItem- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [FilteredCompletionModel](#T-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel 'Microsoft.VisualStudio.Language.Intellisense.FilteredCompletionModel') with completion filters, indication regarding selection mode and the unique item

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItemWithHighlight}') | Items to display in the completion UI. |
| selectedItemIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Recommended item index to select. |
| filters | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState}') | Completion filters with their availability and selection state. |
| selectionMode | [Microsoft.VisualStudio.Language.Intellisense.CompletionItemSelection](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItemSelection 'Microsoft.VisualStudio.Language.Intellisense.CompletionItemSelection') | Allows [IAsyncCompletionService](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionService 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionService') to influence the selection mode. |
| uniqueItem | [Microsoft.VisualStudio.Language.Intellisense.CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem') | Provides [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem') to commit using "commit if unique" command despite displaying more than one item. |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-Filters'></a>
### Filters `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-Filters 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion filters with their availability and selection state.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-Items'></a>
### Items `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-Items 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Items to display in the completion UI.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-SelectedItemIndex'></a>
### SelectedItemIndex `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-SelectedItemIndex 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Recommended item index to select. Presence of a suggestion mode item may override

<a name='P-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-SelectionMode'></a>
### SelectionMode `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-SelectionMode 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Controls the selection mode of the selected item.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-UniqueItem'></a>
### UniqueItem `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel-UniqueItem 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Optionally, provides an item that should be committed using the "commit if unique" command.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionBroker'></a>
## IAsyncCompletionBroker [#](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionBroker 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

Represents a class that manages the completion feature. The editor uses this class to trigger completion and obtain instance of [IAsyncCompletionSession](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionSession') which contains methods and events relevant to the active completion session.

##### Example

[Import] IAsyncCompletionBroker CompletionBroker { get; set; }

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionBroker-GetSession-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### GetSession(view) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionBroker-GetSession-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns [IAsyncCompletionSession](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionSession') if active or null if not

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionBroker-IsCompletionActive-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### IsCompletionActive(view) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionBroker-IsCompletionActive-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns whether completion is active in given view

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionBroker-IsCompletionSupported-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### IsCompletionSupported(view) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionBroker-IsCompletionSupported-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns whether there are any completion item sources available for the top buffer in the provided view.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View to check for available completion source exports |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionBroker-ShouldTriggerCompletion-Microsoft-VisualStudio-Text-Editor-ITextView,System-Char,Microsoft-VisualStudio-Text-SnapshotPoint-'></a>
### ShouldTriggerCompletion(view,typeChar,triggerLocation) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionBroker-ShouldTriggerCompletion-Microsoft-VisualStudio-Text-Editor-ITextView,System-Char,Microsoft-VisualStudio-Text-SnapshotPoint- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns whether completion should trigger as a result of the text edit.

##### Returns

True if completion should trigger

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |
| typeChar | [System.Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') | The text edit to evaluate |
| triggerLocation | [Microsoft.VisualStudio.Text.SnapshotPoint](#T-Microsoft-VisualStudio-Text-SnapshotPoint 'Microsoft.VisualStudio.Text.SnapshotPoint') | Location of the text edit on the view's top buffer |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionBroker-TriggerCompletion-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-SnapshotPoint-'></a>
### TriggerCompletion(view,triggerLocation) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionBroker-TriggerCompletion-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-SnapshotPoint- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Activates completion and returns [IAsyncCompletionSession](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionSession'). If completion was already active, returns the existing session without changing it.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |
| triggerLocation | [Microsoft.VisualStudio.Text.SnapshotPoint](#T-Microsoft-VisualStudio-Text-SnapshotPoint 'Microsoft.VisualStudio.Text.SnapshotPoint') | Location of completion on the view's top buffer. Used to pick relevant [IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource')s and [IAsyncCompletionService](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionService 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionService') |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource'></a>
## IAsyncCompletionItemSource [#](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

Represents a class that provides [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem')s and other information relevant to the completion feature at a specific [SnapshotPoint](#T-Microsoft-VisualStudio-Text-SnapshotPoint 'Microsoft.VisualStudio.Text.SnapshotPoint').

##### Remarks

Instances of this class should be created by [IAsyncCompletionItemSourceProvider](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSourceProvider 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSourceProvider'), which is a MEF part.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource-CustomCommit-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-ITextBuffer,Microsoft-VisualStudio-Language-Intellisense-CompletionItem,Microsoft-VisualStudio-Text-ITrackingSpan,System-Char,System-Threading-CancellationToken-'></a>
### CustomCommit(view,buffer,item,applicableSpan,edit) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource-CustomCommit-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-ITextBuffer,Microsoft-VisualStudio-Language-Intellisense-CompletionItem,Microsoft-VisualStudio-Text-ITrackingSpan,System-Char,System-Threading-CancellationToken- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Custom commit behavior for completion item created by this completion item source. Called if [UseCustomCommit](#P-Microsoft-VisualStudio-Language-Intellisense-CompletionItem-UseCustomCommit 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem.UseCustomCommit') is set.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |
| buffer | [Microsoft.VisualStudio.Text.ITextBuffer](#T-Microsoft-VisualStudio-Text-ITextBuffer 'Microsoft.VisualStudio.Text.ITextBuffer') | Reference to the buffer with matching content type to perform text edits etc. |
| item | [Microsoft.VisualStudio.Language.Intellisense.CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem') | Which completion item is to be applied |
| applicableSpan | [Microsoft.VisualStudio.Text.ITrackingSpan](#T-Microsoft-VisualStudio-Text-ITrackingSpan 'Microsoft.VisualStudio.Text.ITrackingSpan') | Span augmented by completion |
| edit | [System.Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') | Text change associated with this commit |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource-GetCompletionContextAsync-Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger,Microsoft-VisualStudio-Text-SnapshotPoint,System-Threading-CancellationToken-'></a>
### GetCompletionContextAsync(trigger,triggerLocation) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource-GetCompletionContextAsync-Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger,Microsoft-VisualStudio-Text-SnapshotPoint,System-Threading-CancellationToken- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Called once per completion session to fetch the set of all completion items available at a given location.

##### Returns

A struct that holds completion items and applicable span

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| trigger | [Microsoft.VisualStudio.Language.Intellisense.CompletionTrigger](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger 'Microsoft.VisualStudio.Language.Intellisense.CompletionTrigger') | What caused the completion |
| triggerLocation | [Microsoft.VisualStudio.Text.SnapshotPoint](#T-Microsoft-VisualStudio-Text-SnapshotPoint 'Microsoft.VisualStudio.Text.SnapshotPoint') | Where completion was triggered |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource-GetDescriptionAsync-Microsoft-VisualStudio-Language-Intellisense-CompletionItem,System-Threading-CancellationToken-'></a>
### GetDescriptionAsync(item) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource-GetDescriptionAsync-Microsoft-VisualStudio-Language-Intellisense-CompletionItem,System-Threading-CancellationToken- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns tooltip associated with provided completion item

##### Returns

Return type is pending what we agree to describe GUI in cross platform fashion

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [Microsoft.VisualStudio.Language.Intellisense.CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem') |  |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource-GetPotentialCommitCharacters'></a>
### GetPotentialCommitCharacters() `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource-GetPotentialCommitCharacters 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns characters that may commit completion. When text edit matches one of these characters, [ShouldCommitCompletion](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource-ShouldCommitCompletion-System-Char,Microsoft-VisualStudio-Text-SnapshotPoint- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource.ShouldCommitCompletion(System.Char,Microsoft.VisualStudio.Text.SnapshotPoint)') is called.

##### Parameters

This method has no parameters.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource-HandleViewClosedAsync-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### HandleViewClosedAsync(view) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource-HandleViewClosedAsync-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Fired when a view, previously involved in completion, closes

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that closes |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource-ShouldCommitCompletion-System-Char,Microsoft-VisualStudio-Text-SnapshotPoint-'></a>
### ShouldCommitCompletion(typeChar,location) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource-ShouldCommitCompletion-System-Char,Microsoft-VisualStudio-Text-SnapshotPoint- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns whether this character is a commit character in a given location.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| typeChar | [System.Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') | Character typed by the user |
| location | [Microsoft.VisualStudio.Text.SnapshotPoint](#T-Microsoft-VisualStudio-Text-SnapshotPoint 'Microsoft.VisualStudio.Text.SnapshotPoint') | Location in the snapshot of the view's topmost buffer |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource-ShouldTriggerCompletion-System-Char,Microsoft-VisualStudio-Text-SnapshotPoint-'></a>
### ShouldTriggerCompletion(typeChar,location) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource-ShouldTriggerCompletion-System-Char,Microsoft-VisualStudio-Text-SnapshotPoint- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns whether this character is a trigger character in a given context

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| typeChar | [System.Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') | Character typed by the user |
| location | [Microsoft.VisualStudio.Text.SnapshotPoint](#T-Microsoft-VisualStudio-Text-SnapshotPoint 'Microsoft.VisualStudio.Text.SnapshotPoint') | Location in the snapshot of the view's topmost buffer |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSourceProvider'></a>
## IAsyncCompletionItemSourceProvider [#](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSourceProvider 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

Provides instances of [IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource') which filters and sorts available [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem')s given the current state of the editor.

##### Example

[Export(typeof(IAsyncCompletionItemSource))] [Name(nameof(MyCompletionItemSource))] [ContentType("text")] [TextViewRoles(PredefinedTextViewRoles.Editable)] public class MyCompletionItemSource : IAsyncCompletionItemSource

##### Remarks

This is a MEF component and should be exported with [ContentType] and [Name] attributes and optional [TextViewRoles] attribute. Completion feature will request data from all exported [IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource')s whose ContentType matches content type of any buffer in the completion's trigger location.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSourceProvider-GetOrCreate-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### GetOrCreate(textView) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSourceProvider-GetOrCreate-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates an instance of [IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource') for the specified [ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView').

##### Returns

Instance of [IAsyncCompletionItemSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSource')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| textView | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | Text view that will host the completion. Completion acts on buffers of this view. |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionService'></a>
## IAsyncCompletionService [#](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionService 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

Represents a class that filters and sorts available [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem')s given the current state of the editor. It also declares which completion filters are available for the returned subset of [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem')s.

##### Remarks

Instances of this class should be created by [IAsyncCompletionItemSourceProvider](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionItemSourceProvider 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionItemSourceProvider'), which is a MEF part.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionService-SortCompletionListAsync-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItem},Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason,Microsoft-VisualStudio-Text-ITextSnapshot,Microsoft-VisualStudio-Text-ITrackingSpan,Microsoft-VisualStudio-Text-Editor-ITextView,System-Threading-CancellationToken-'></a>
### SortCompletionListAsync(initialList,snapshot,triggerReason,filterReason,applicableToSpan,availableFilters,token) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionService-SortCompletionListAsync-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItem},Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason,Microsoft-VisualStudio-Text-ITextSnapshot,Microsoft-VisualStudio-Text-ITrackingSpan,Microsoft-VisualStudio-Text-Editor-ITextView,System-Threading-CancellationToken- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

This method is first called before completion is about to appear, and then on subsequent typing events and when user toggles completion filters. user's input tracked with [ITrackingSpan](#T-Microsoft-VisualStudio-Text-ITrackingSpan 'Microsoft.VisualStudio.Text.ITrackingSpan') on given [ITextSnapshot](#T-Microsoft-VisualStudio-Text-ITextSnapshot 'Microsoft.VisualStudio.Text.ITextSnapshot') and a collection of [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState')s that indicate user's filter selection.

##### Returns

Instance of [FilteredCompletionModel](#T-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel 'Microsoft.VisualStudio.Language.Intellisense.FilteredCompletionModel') that contains completion items to render, filters to display and recommended item to select

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| initialList | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItem}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItem}') | Set of [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem')s to filter and sort |
| snapshot | [Microsoft.VisualStudio.Language.Intellisense.CompletionTriggerReason](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason 'Microsoft.VisualStudio.Language.Intellisense.CompletionTriggerReason') | Current text snapshot of the view's top buffer |
| triggerReason | [Microsoft.VisualStudio.Text.ITextSnapshot](#T-Microsoft-VisualStudio-Text-ITextSnapshot 'Microsoft.VisualStudio.Text.ITextSnapshot') | The [CompletionTriggerReason](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason 'Microsoft.VisualStudio.Language.Intellisense.CompletionTriggerReason') completion was initially triggered. |
| filterReason | [Microsoft.VisualStudio.Text.ITrackingSpan](#T-Microsoft-VisualStudio-Text-ITrackingSpan 'Microsoft.VisualStudio.Text.ITrackingSpan') | The [CompletionFilterReason](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterReason 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterReason') completion is being sorted. |
| applicableToSpan | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | Span which tracks the location of the completion session and user's input |
| availableFilters | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Filters, their availability and selection state |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionService-UpdateCompletionListAsync-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItem},Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason,Microsoft-VisualStudio-Language-Intellisense-CompletionFilterReason,Microsoft-VisualStudio-Text-ITextSnapshot,Microsoft-VisualStudio-Text-ITrackingSpan,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState},Microsoft-VisualStudio-Text-Editor-ITextView,System-Threading-CancellationToken-'></a>
### UpdateCompletionListAsync(sortedList,snapshot,triggerReason,filterReason,applicableToSpan,availableFilters,token) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionService-UpdateCompletionListAsync-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionItem},Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason,Microsoft-VisualStudio-Language-Intellisense-CompletionFilterReason,Microsoft-VisualStudio-Text-ITextSnapshot,Microsoft-VisualStudio-Text-ITrackingSpan,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState},Microsoft-VisualStudio-Text-Editor-ITextView,System-Threading-CancellationToken- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

This method is first called before completion is about to appear, and then on subsequent typing events and when user toggles completion filters. user's input tracked with [ITrackingSpan](#T-Microsoft-VisualStudio-Text-ITrackingSpan 'Microsoft.VisualStudio.Text.ITrackingSpan') on given [ITextSnapshot](#T-Microsoft-VisualStudio-Text-ITextSnapshot 'Microsoft.VisualStudio.Text.ITextSnapshot') and a collection of [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState')s that indicate user's filter selection.

##### Returns

Instance of [FilteredCompletionModel](#T-Microsoft-VisualStudio-Language-Intellisense-FilteredCompletionModel 'Microsoft.VisualStudio.Language.Intellisense.FilteredCompletionModel') that contains completion items to render, filters to display and recommended item to select

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sortedList | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItem}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionItem}') | Set of [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem')s to filter and sort |
| snapshot | [Microsoft.VisualStudio.Language.Intellisense.CompletionTriggerReason](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason 'Microsoft.VisualStudio.Language.Intellisense.CompletionTriggerReason') | Current text snapshot of the view's top buffer |
| triggerReason | [Microsoft.VisualStudio.Language.Intellisense.CompletionFilterReason](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterReason 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterReason') | The [CompletionTriggerReason](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionTriggerReason 'Microsoft.VisualStudio.Language.Intellisense.CompletionTriggerReason') completion was initially triggered. |
| filterReason | [Microsoft.VisualStudio.Text.ITextSnapshot](#T-Microsoft-VisualStudio-Text-ITextSnapshot 'Microsoft.VisualStudio.Text.ITextSnapshot') | The [CompletionFilterReason](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionFilterReason 'Microsoft.VisualStudio.Language.Intellisense.CompletionFilterReason') completion is being updated. |
| applicableToSpan | [Microsoft.VisualStudio.Text.ITrackingSpan](#T-Microsoft-VisualStudio-Text-ITrackingSpan 'Microsoft.VisualStudio.Text.ITrackingSpan') | Span which tracks the location of the completion session and user's input |
| availableFilters | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.CompletionFilterWithState}') | Filters, their availability and selection state |
| token | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | Cancellation token that may interrupt this operation |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionServiceProvider'></a>
## IAsyncCompletionServiceProvider [#](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionServiceProvider 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

Provides instances of [IAsyncCompletionService](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionService 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionService') which filters and sorts available [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem')s given the current state of the editor.

##### Example

[Export(typeof(IAsyncCompletionService))] [Name(nameof(MyCompletionService))] [ContentType("text")] [TextViewRoles(PredefinedTextViewRoles.Editable)] [Order(Before = "OtherCompletionService")] public class MyCompletionServiceProvider : IAsyncCompletionServiceProvider

##### Remarks

This is a MEF component and should be exported with [ContentType] and [Name] attributes and optional [Order] and [TextViewRoles] attributes. An instance of [IAsyncCompletionService](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionService 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionService') is selected first by matching ContentType with content type of the view's top buffer, and then by Order. Only one [IAsyncCompletionService](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionService 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionService') is used in a given view.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionServiceProvider-GetOrCreate-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### GetOrCreate(textView) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionServiceProvider-GetOrCreate-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates an instance of [IAsyncCompletionService](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionService 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionService') for the specified [ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView').

##### Returns

Instance of [IAsyncCompletionService](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionService 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionService')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| textView | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | Text view that will host the completion. Completion acts on buffers of this view. |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession'></a>
## IAsyncCompletionSession [#](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

Represents a class that tracks completion within a single [ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView'). Constructed and managed by an instance of [IAsyncCompletionBroker](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionBroker 'Microsoft.VisualStudio.Language.Intellisense.IAsyncCompletionBroker')

<a name='P-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-TextView'></a>
### TextView `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-TextView 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns the [ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') this session is active on.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-Commit-System-Threading-CancellationToken,System-Char-'></a>
### Commit(token,char) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-Commit-System-Threading-CancellationToken,System-Char- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Commits the currently selected [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem'). Runs on UI thread.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Token used to cancel this operation |
| char | [System.Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') | The text edit which caused this action. May be default(char). |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-CommitIfUnique-System-Threading-CancellationToken-'></a>
### CommitIfUnique(token) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-CommitIfUnique-System-Threading-CancellationToken- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Commits the single [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.CompletionItem') or opens the completion UI.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Token used to cancel this operation |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-Dismiss'></a>
### Dismiss() `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-Dismiss 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Stops the session and hides associated UI.

##### Returns



##### Parameters

This method has no parameters.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-GetSelectedItem-System-Threading-CancellationToken-'></a>
### GetSelectedItem() `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-GetSelectedItem-System-Threading-CancellationToken- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets currently selected item

##### Parameters

This method has no parameters.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-GetVisibleItems-System-Threading-CancellationToken-'></a>
### GetVisibleItems() `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-GetVisibleItems-System-Threading-CancellationToken- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets items visible in the UI

##### Parameters

This method has no parameters.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-OpenOrUpdate-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger,Microsoft-VisualStudio-Text-SnapshotPoint-'></a>
### OpenOrUpdate(view,trigger,applicableSpan,triggerLocation) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-OpenOrUpdate-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger,Microsoft-VisualStudio-Text-SnapshotPoint- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Request completion to be opened or updated in a given location, completion items filtered and sorted, and the UI updated.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |
| trigger | [Microsoft.VisualStudio.Language.Intellisense.CompletionTrigger](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionTrigger 'Microsoft.VisualStudio.Language.Intellisense.CompletionTrigger') | What caused completion |
| applicableSpan | [Microsoft.VisualStudio.Text.SnapshotPoint](#T-Microsoft-VisualStudio-Text-SnapshotPoint 'Microsoft.VisualStudio.Text.SnapshotPoint') | Span which tracks the location of the completion session and user's input |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-ShouldCommit-Microsoft-VisualStudio-Text-Editor-ITextView,System-Char,Microsoft-VisualStudio-Text-SnapshotPoint-'></a>
### ShouldCommit(edit,triggerLocation) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncCompletionSession-ShouldCommit-Microsoft-VisualStudio-Text-Editor-ITextView,System-Char,Microsoft-VisualStudio-Text-SnapshotPoint- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns whether given text edit should result in committing this session.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| edit | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | The text edit which caused this action. May be null. |
| triggerLocation | [System.Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') | Location on the view's top buffer |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoBroker'></a>
## IAsyncQuickInfoBroker [#](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoBroker 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

Controls invocation and dismissal of Quick Info tooltips for [ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') instances.

##### Remarks

This type can be called from any thread and will marshal its work to the UI thread as required.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoBroker-GetSession-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### GetSession(textView) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoBroker-GetSession-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the current [IAsyncQuickInfoSession](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSession') for the [ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView').

##### Returns

The session, or `null` if there is no active session.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| textView | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | The [ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') for which to lookup the session. |

##### Remarks

Quick info is considered to be active if there is a visible, calculating, or recalculating quick info session.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoBroker-TriggerQuickInfoAsync-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-ITrackingPoint,Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionOptions,System-Threading-CancellationToken-'></a>
### TriggerQuickInfoAsync(cancellationToken,textView,triggerPoint,options) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoBroker-TriggerQuickInfoAsync-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-ITrackingPoint,Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionOptions,System-Threading-CancellationToken- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Triggers Quick Info tooltip in the specified [ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') at the caret or optional `triggerPoint`.

##### Returns

An [IAsyncQuickInfoSession](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSession') tracking the state of the session or null if there are no items.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| cancellationToken | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | If canceled before the method returns, cancels any computations in progress. |
| textView | [Microsoft.VisualStudio.Text.ITrackingPoint](#T-Microsoft-VisualStudio-Text-ITrackingPoint 'Microsoft.VisualStudio.Text.ITrackingPoint') | The [ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') for which Quick Info is to be triggered. |
| triggerPoint | [Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionOptions](#T-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionOptions 'Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionOptions') | The [ITrackingPoint](#T-Microsoft-VisualStudio-Text-ITrackingPoint 'Microsoft.VisualStudio.Text.ITrackingPoint') in the view's text buffer at which Quick Info should be triggered. |
| options | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Options for customizing Quick Info behavior. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.OperationCanceledException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.OperationCanceledException 'System.OperationCanceledException') | `cancellationToken` was canceled by the caller or the operation was interrupted by another call to [TriggerQuickInfoAsync](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoBroker-TriggerQuickInfoAsync-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-ITrackingPoint,Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionOptions,System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoBroker.TriggerQuickInfoAsync(Microsoft.VisualStudio.Text.Editor.ITextView,Microsoft.VisualStudio.Text.ITrackingPoint,Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionOptions,System.Threading.CancellationToken)') |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession'></a>
## IAsyncQuickInfoSession [#](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

Tracks state of a visible or calculating Quick Info session.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-ApplicableToSpan'></a>
### ApplicableToSpan `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-ApplicableToSpan 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The span of text to which this Quick Info session applies.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-Content'></a>
### Content `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-Content 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The ordered, merged collection of content to be displayed in the Quick Info.

##### Remarks

This field is originally null and is updated with the content once the session has finished querying the providers.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-HasInteractiveContent'></a>
### HasInteractiveContent `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-HasInteractiveContent 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates that this Quick Info has interactive content that can request to stay open.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-Options'></a>
### Options `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-Options 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Specifies attributes of the Quick Info session and Quick Info session presentation.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-State'></a>
### State `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-State 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The current state of the Quick Info session.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-TextView'></a>
### TextView `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-TextView 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The [ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') for which this Quick Info session was created.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-DismissAsync'></a>
### DismissAsync() `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-DismissAsync 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Dismisses the Quick Info session, if applicable. If the session is already dismissed, this method no-ops.

##### Returns

A task tracking the completion of the operation.

##### Parameters

This method has no parameters.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-GetTriggerPoint-Microsoft-VisualStudio-Text-ITextBuffer-'></a>
### GetTriggerPoint(textBuffer) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-GetTriggerPoint-Microsoft-VisualStudio-Text-ITextBuffer- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the point at which the Quick Info tip was triggered in the [ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView').

##### Returns

A [ITrackingPoint](#T-Microsoft-VisualStudio-Text-ITrackingPoint 'Microsoft.VisualStudio.Text.ITrackingPoint') indicating the point over which Quick Info was invoked.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| textBuffer | [Microsoft.VisualStudio.Text.ITextBuffer](#T-Microsoft-VisualStudio-Text-ITextBuffer 'Microsoft.VisualStudio.Text.ITextBuffer') | The [ITextBuffer](#T-Microsoft-VisualStudio-Text-ITextBuffer 'Microsoft.VisualStudio.Text.ITextBuffer') relative to which to obtain the point. |

##### Remarks

Returned [ITrackingPoint](#T-Microsoft-VisualStudio-Text-ITrackingPoint 'Microsoft.VisualStudio.Text.ITrackingPoint') is on the buffer requested by the caller.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-GetTriggerPoint-Microsoft-VisualStudio-Text-ITextSnapshot-'></a>
### GetTriggerPoint(snapshot) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-GetTriggerPoint-Microsoft-VisualStudio-Text-ITextSnapshot- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the point at which the Quick Info tip was triggered in the [ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView').

##### Returns

The point over which Quick Info was invoked or `null` if it does not exist in `snapshot`.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| snapshot | [Microsoft.VisualStudio.Text.ITextSnapshot](#T-Microsoft-VisualStudio-Text-ITextSnapshot 'Microsoft.VisualStudio.Text.ITextSnapshot') | The [ITextSnapshot](#T-Microsoft-VisualStudio-Text-ITextSnapshot 'Microsoft.VisualStudio.Text.ITextSnapshot') relative to which to obtain the point. |

##### Remarks

Returned point is on the buffer requested by the caller.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSource'></a>
## IAsyncQuickInfoSource [#](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSource 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

Source of Quick Info tooltip content item, proffered to the IDE by a [IAsyncQuickInfoSourceProvider](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSourceProvider 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSourceProvider').

##### Remarks

This class is always constructed and disposed on the UI thread and called on a non-UI thread. Callers that require the UI thread must explicitly marshal there with [SwitchToMainThreadAsync](#M-Microsoft-VisualStudio-Threading-JoinableTaskFactory-SwitchToMainThreadAsync-System-Threading-CancellationToken- 'Microsoft.VisualStudio.Threading.JoinableTaskFactory.SwitchToMainThreadAsync(System.Threading.CancellationToken)'). Content objects are resolved into UI constructs via the [IViewElementFactoryService](#T-Microsoft-VisualStudio-Text-Adornments-IViewElementFactoryService 'Microsoft.VisualStudio.Text.Adornments.IViewElementFactoryService').

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSource-GetQuickInfoItemAsync-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession,System-Threading-CancellationToken-'></a>
### GetQuickInfoItemAsync(session,cancellationToken) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSource-GetQuickInfoItemAsync-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession,System-Threading-CancellationToken- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets Quick Info item and tracking span via a [QuickInfoItem](#T-Microsoft-VisualStudio-Language-Intellisense-QuickInfoItem 'Microsoft.VisualStudio.Language.Intellisense.QuickInfoItem').

##### Returns

item and a tracking span for which these item are applicable.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| session | [Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSession](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSession') | An object tracking the current state of the Quick Info. |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancels an in-progress computation. |

##### Remarks

This method is always called on a background thread. Multiple elements can be be returned by a single source by wrapping them in a [ContainerElement](#T-Microsoft-VisualStudio-Text-Adornments-ContainerElement 'Microsoft.VisualStudio.Text.Adornments.ContainerElement').

<a name='T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSourceProvider'></a>
## IAsyncQuickInfoSourceProvider [#](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSourceProvider 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

A MEF component part that is proffered to the IDE to construct an [IAsyncQuickInfoSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSource').

##### Example

[Export(typeof(IAsyncQuickInfoSourceProvider))] [Name("Foo QuickInfo Provider")] [Order(After = "default")] [ContentType("text")]

##### Remarks

This class is always constructed and called on the UI thread.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSourceProvider-TryCreateQuickInfoSource-Microsoft-VisualStudio-Text-ITextBuffer-'></a>
### TryCreateQuickInfoSource(textBuffer) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSourceProvider-TryCreateQuickInfoSource-Microsoft-VisualStudio-Text-ITextBuffer- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates an [IAsyncQuickInfoSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSource') for the specified [ITextBuffer](#T-Microsoft-VisualStudio-Text-ITextBuffer 'Microsoft.VisualStudio.Text.ITextBuffer').

##### Returns

An instance of [IAsyncQuickInfoSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSource') for `textBuffer` or null if no source could be created.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| textBuffer | [Microsoft.VisualStudio.Text.ITextBuffer](#T-Microsoft-VisualStudio-Text-ITextBuffer 'Microsoft.VisualStudio.Text.ITextBuffer') | The [ITextBuffer](#T-Microsoft-VisualStudio-Text-ITextBuffer 'Microsoft.VisualStudio.Text.ITextBuffer') for which this source produces items. |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenter'></a>
## ICompletionPresenter [#](#T-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenter 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

Represents a class that manages user interface for the completion feature

##### Remarks

Instances of this class should be created by [ICompletionPresenterProvider](#T-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenterProvider 'Microsoft.VisualStudio.Language.Intellisense.ICompletionPresenterProvider'), which is a MEF part.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenter-Close'></a>
### Close() `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenter-Close 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Hides the completion UI

##### Parameters

This method has no parameters.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenter-Open-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-'></a>
### Open(presentation) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenter-Open-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Opens the UI and displays provided data

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| presentation | [Microsoft.VisualStudio.Language.Intellisense.CompletionPresentationViewModel](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel 'Microsoft.VisualStudio.Language.Intellisense.CompletionPresentationViewModel') |  |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenter-Update-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel-'></a>
### Update(presentation) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenter-Update-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Displays provided data on the UI

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| presentation | [Microsoft.VisualStudio.Language.Intellisense.CompletionPresentationViewModel](#T-Microsoft-VisualStudio-Language-Intellisense-CompletionPresentationViewModel 'Microsoft.VisualStudio.Language.Intellisense.CompletionPresentationViewModel') |  |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenterProvider'></a>
## ICompletionPresenterProvider [#](#T-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenterProvider 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

Represents a class that produces instances of [ICompletionPresenter](#T-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenter 'Microsoft.VisualStudio.Language.Intellisense.ICompletionPresenter')

##### Example

[Export(typeof(ICompletionUIFactory))] [Name(nameof(MyCompletionUIFactory))] [ContentType("any")] [TextViewRoles(PredefinedTextViewRoles.Editable)] [Order(Before = nameof(MyOtherCompletionUIFactory))] public class MyCompletionUIFactory : ICompletionUIFactory

##### Remarks

This is a MEF component and should be exported with [ContentType] and [Name] attributes and optional [Order] attribute. An instance of [ICompletionPresenterProvider](#T-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenterProvider 'Microsoft.VisualStudio.Language.Intellisense.ICompletionPresenterProvider') is selected first by matching ContentType with content type of the view's top buffer, and then by Order. Only one [ICompletionPresenterProvider](#T-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenterProvider 'Microsoft.VisualStudio.Language.Intellisense.ICompletionPresenterProvider') is used in a given view.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenterProvider-ResultsPerPage'></a>
### ResultsPerPage `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenterProvider-ResultsPerPage 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Declares size of the jump when user presses PageUp and PageDown keys.

##### Remarks

This value is read by the controller that processes scrolling and selection. The [ICompletionPresenter](#T-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenter 'Microsoft.VisualStudio.Language.Intellisense.ICompletionPresenter') is just a view that doesn't participate in keyboard scrolling.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenterProvider-GetOrCreate-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### GetOrCreate(textView) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenterProvider-GetOrCreate-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns instance of [ICompletionPresenter](#T-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenter 'Microsoft.VisualStudio.Language.Intellisense.ICompletionPresenter') that will host completion for given [ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView')

##### Returns

Instance of [ICompletionPresenter](#T-Microsoft-VisualStudio-Language-Intellisense-ICompletionPresenter 'Microsoft.VisualStudio.Language.Intellisense.ICompletionPresenter')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| textView | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | Text view that will host the completion. Completion acts on buffers of this view. |

##### Remarks

It is encouraged to reuse the UI over creating new UI each time this method is called.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-IInteractiveQuickInfoContent'></a>
## IInteractiveQuickInfoContent [#](#T-Microsoft-VisualStudio-Language-Intellisense-IInteractiveQuickInfoContent 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

Represents an interactive Quick Info content. This interface can be used to add an interactive content such as hyperlinks to the Quick Info popup. If any object implementing this interface is provided to [IAsyncQuickInfoSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSource') via [GetQuickInfoItemAsync](#M-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSource-GetQuickInfoItemAsync-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession,System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSource.GetQuickInfoItemAsync(Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSession,System.Threading.CancellationToken)'), the Quick Info presenter will allow to interact with this content, particulartly it will keep Quick Info popup open when mouse is over it and will allow this content to recieve mouse events.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-IInteractiveQuickInfoContent-IsMouseOverAggregated'></a>
### IsMouseOverAggregated `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-IInteractiveQuickInfoContent-IsMouseOverAggregated 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets a value indicating whether the mouse pointer is located over this interactive Quick Info content, including any parts that are out of the Quick Info visual tree (such as popups).

<a name='P-Microsoft-VisualStudio-Language-Intellisense-IInteractiveQuickInfoContent-KeepQuickInfoOpen'></a>
### KeepQuickInfoOpen `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-IInteractiveQuickInfoContent-KeepQuickInfoOpen 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets whether the interactive Quick Info content wants to keep current Quick Info session open. Until this property is true, the [IAsyncQuickInfoSession](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSession') containing this content won't be dismissed even if mouse is moved somewhere else. This is useful in very rare scenarios when an interactive Quick Info content handles all input interaction, while needs to keep this [IAsyncQuickInfoSession](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSession') open (the only known example so far is LightBulb in its expanded state hosted in Quick Info).

<a name='T-Microsoft-Internal-VisualStudio-Language-Intellisense-ILegacyQuickInfoBrokerSupport'></a>
## ILegacyQuickInfoBrokerSupport [#](#T-Microsoft-Internal-VisualStudio-Language-Intellisense-ILegacyQuickInfoBrokerSupport 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.Internal.VisualStudio.Language.Intellisense

##### Summary

This interface supports the product infrastructure and should not be used.

<a name='M-Microsoft-Internal-VisualStudio-Language-Intellisense-ILegacyQuickInfoBrokerSupport-TriggerQuickInfoAsync-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-ITrackingPoint,Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionOptions,System-Threading-CancellationToken,Microsoft-VisualStudio-Utilities-PropertyCollection-'></a>
### TriggerQuickInfoAsync() `method` [#](#M-Microsoft-Internal-VisualStudio-Language-Intellisense-ILegacyQuickInfoBrokerSupport-TriggerQuickInfoAsync-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-ITrackingPoint,Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionOptions,System-Threading-CancellationToken,Microsoft-VisualStudio-Utilities-PropertyCollection- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

This method supports the product infrastructure and should not be used.

##### Parameters

This method has no parameters.

<a name='T-Microsoft-Internal-VisualStudio-Language-Intellisense-ILegacyQuickInfoMetadata'></a>
## ILegacyQuickInfoMetadata [#](#T-Microsoft-Internal-VisualStudio-Language-Intellisense-ILegacyQuickInfoMetadata 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.Internal.VisualStudio.Language.Intellisense

##### Summary

This interface supports the product infrastructure and should not be used.

<a name='T-Microsoft-Internal-VisualStudio-Language-Intellisense-ILegacyQuickInfoSource'></a>
## ILegacyQuickInfoSource [#](#T-Microsoft-Internal-VisualStudio-Language-Intellisense-ILegacyQuickInfoSource 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.Internal.VisualStudio.Language.Intellisense

##### Summary

This interface supports the product infrastructure and should not be used.

<a name='M-Microsoft-Internal-VisualStudio-Language-Intellisense-ILegacyQuickInfoSource-AugmentQuickInfoSession-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession,System-Collections-Generic-IList{System-Object},Microsoft-VisualStudio-Text-ITrackingSpan@-'></a>
### AugmentQuickInfoSession() `method` [#](#M-Microsoft-Internal-VisualStudio-Language-Intellisense-ILegacyQuickInfoSource-AugmentQuickInfoSession-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession,System-Collections-Generic-IList{System-Object},Microsoft-VisualStudio-Text-ITrackingSpan@- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

This interface supports the product infrastructure and should not be used.

##### Parameters

This method has no parameters.

<a name='T-Microsoft-Internal-VisualStudio-Language-Intellisense-ILegacyQuickInfoSourcesSupport'></a>
## ILegacyQuickInfoSourcesSupport [#](#T-Microsoft-Internal-VisualStudio-Language-Intellisense-ILegacyQuickInfoSourcesSupport 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.Internal.VisualStudio.Language.Intellisense

##### Summary

This interface supports the product infrastructure and should not be used.

<a name='P-Microsoft-Internal-VisualStudio-Language-Intellisense-ILegacyQuickInfoSourcesSupport-LegacySources'></a>
### LegacySources `property` [#](#P-Microsoft-Internal-VisualStudio-Language-Intellisense-ILegacyQuickInfoSourcesSupport-LegacySources 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

This interface supports the product infrastructure and should not be used.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-QuickInfoItem'></a>
## QuickInfoItem [#](#T-Microsoft-VisualStudio-Language-Intellisense-QuickInfoItem 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

The result generated by an [IAsyncQuickInfoSource](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSource 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSource').

<a name='M-Microsoft-VisualStudio-Language-Intellisense-QuickInfoItem-#ctor-Microsoft-VisualStudio-Text-ITrackingSpan,System-Object-'></a>
### #ctor(applicableToSpan,item) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-QuickInfoItem-#ctor-Microsoft-VisualStudio-Text-ITrackingSpan,System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs a new instance of [QuickInfoItem](#T-Microsoft-VisualStudio-Language-Intellisense-QuickInfoItem 'Microsoft.VisualStudio.Language.Intellisense.QuickInfoItem').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| applicableToSpan | [Microsoft.VisualStudio.Text.ITrackingSpan](#T-Microsoft-VisualStudio-Text-ITrackingSpan 'Microsoft.VisualStudio.Text.ITrackingSpan') | The span to which `item` is applicable. |
| item | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The Quick Info item. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | Thrown if item is null. |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-QuickInfoItem-ApplicableToSpan'></a>
### ApplicableToSpan `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-QuickInfoItem-ApplicableToSpan 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The [ITrackingSpan](#T-Microsoft-VisualStudio-Text-ITrackingSpan 'Microsoft.VisualStudio.Text.ITrackingSpan') to which [Item](#P-Microsoft-VisualStudio-Language-Intellisense-QuickInfoItem-Item 'Microsoft.VisualStudio.Language.Intellisense.QuickInfoItem.Item') is applicable.

##### Remarks

This parameter can be null.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-QuickInfoItem-Item'></a>
### Item `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-QuickInfoItem-Item 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The item to be displayed in the Quick Info [IToolTipPresenter](#T-Microsoft-VisualStudio-Text-Adornments-IToolTipPresenter 'Microsoft.VisualStudio.Text.Adornments.IToolTipPresenter').

<a name='T-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionOptions'></a>
## QuickInfoSessionOptions [#](#T-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionOptions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

Options for customization of Quick Info behavior.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionOptions-None'></a>
### None `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionOptions-None 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

No options.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionOptions-TrackMouse'></a>
### TrackMouse `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionOptions-TrackMouse 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Dismisses Quick Info when the mouse moves away.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionState'></a>
## QuickInfoSessionState [#](#T-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionState 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

Defines the possible [IAsyncQuickInfoSession](#T-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSession') states.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionState-Calculating'></a>
### Calculating `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionState-Calculating 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Session is currently computing Quick Info content.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionState-Created'></a>
### Created `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionState-Created 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Session has been created but is not yet active.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionState-Dismissed'></a>
### Dismissed `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionState-Dismissed 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Session has been dismissed and is no longer active.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionState-Visible'></a>
### Visible `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionState-Visible 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Computation is complete and session is visible.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionStateChangedEventArgs'></a>
## QuickInfoSessionStateChangedEventArgs [#](#T-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionStateChangedEventArgs 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense

##### Summary

Arguments for the [](#E-Microsoft-VisualStudio-Language-Intellisense-IAsyncQuickInfoSession-StateChanged 'Microsoft.VisualStudio.Language.Intellisense.IAsyncQuickInfoSession.StateChanged') event.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionStateChangedEventArgs-#ctor-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionState,Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionState-'></a>
### #ctor(oldState,newState) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionStateChangedEventArgs-#ctor-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionState,Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionState- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new instance of [QuickInfoSessionStateChangedEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionStateChangedEventArgs 'Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionStateChangedEventArgs').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| oldState | [Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionState](#T-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionState 'Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionState') | The state before the transition. |
| newState | [Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionState](#T-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionState 'Microsoft.VisualStudio.Language.Intellisense.QuickInfoSessionState') | The state after the transition. |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionStateChangedEventArgs-NewState'></a>
### NewState `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionStateChangedEventArgs-NewState 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The state after the transition.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionStateChangedEventArgs-OldState'></a>
### OldState `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-QuickInfoSessionStateChangedEventArgs-OldState 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The state before the transition.
