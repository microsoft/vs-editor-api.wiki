<a name='contents'></a>
# Contents [#](#contents 'Go To Here')
- [CommitBehavior](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitBehavior 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CommitBehavior')
  - [None](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitBehavior-None 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CommitBehavior.None')
  - [RaiseFurtherCommandHandlers](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitBehavior-RaiseFurtherCommandHandlers 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CommitBehavior.RaiseFurtherCommandHandlers')
  - [SuppressFurtherCommandHandlers](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitBehavior-SuppressFurtherCommandHandlers 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CommitBehavior.SuppressFurtherCommandHandlers')
- [CommitResult](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitResult 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CommitResult')
  - [#ctor(isHandled,behavior)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitResult-#ctor-System-Boolean,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitBehavior- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CommitResult.#ctor(System.Boolean,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CommitBehavior)')
  - [Handled](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitResult-Handled 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CommitResult.Handled')
  - [Unhandled](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitResult-Unhandled 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CommitResult.Unhandled')
  - [Behavior](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitResult-Behavior 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CommitResult.Behavior')
  - [IsHandled](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitResult-IsHandled 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CommitResult.IsHandled')
- [CompletionClosedEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionClosedEventArgs 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionClosedEventArgs')
  - [#ctor(textView)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionClosedEventArgs-#ctor-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionClosedEventArgs.#ctor(Microsoft.VisualStudio.Text.Editor.ITextView)')
  - [TextView](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionClosedEventArgs-TextView 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionClosedEventArgs.TextView')
- [CompletionContext](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionContext')
  - [#ctor(items)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem}- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionContext.#ctor(System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem})')
  - [#ctor(items,useSoftSelection,useSuggestionMode,suggestionModeDescription)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem},System-Boolean,System-Boolean,System-String- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionContext.#ctor(System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem},System.Boolean,System.Boolean,System.String)')
  - [#ctor(items,useSoftSelection,suggestionModeOptions)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem},System-Boolean,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-SuggestionItemOptions- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionContext.#ctor(System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem},System.Boolean,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.SuggestionItemOptions)')
  - [#ctor(items,useSoftSelection,suggestionModeOptions)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem},Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-InitialSelectionOption,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-SuggestionItemOptions- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionContext.#ctor(System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem},Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.InitialSelectionOption,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.SuggestionItemOptions)')
  - [Default](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-Default 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionContext.Default')
  - [Items](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-Items 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionContext.Items')
  - [SuggestionModeOptions](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-SuggestionModeOptions 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionContext.SuggestionModeOptions')
  - [UseSoftSelection](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-UseSoftSelection 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionContext.UseSoftSelection')
- [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter')
  - [#ctor(displayText,accessKey,image)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter-#ctor-System-String,System-String,Microsoft-VisualStudio-Text-Adornments-ImageElement- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter.#ctor(System.String,System.String,Microsoft.VisualStudio.Text.Adornments.ImageElement)')
  - [AccessKey](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter-AccessKey 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter.AccessKey')
  - [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter.DisplayText')
  - [Image](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter-Image 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter.Image')
- [CompletionFilterChangedEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterChangedEventArgs 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterChangedEventArgs')
  - [#ctor(filters)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterChangedEventArgs-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState}- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterChangedEventArgs.#ctor(System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState})')
  - [Filters](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterChangedEventArgs-Filters 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterChangedEventArgs.Filters')
- [CompletionFilterReason](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterReason 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterReason')
  - [Deletion](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterReason-Deletion 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterReason.Deletion')
  - [FilterChange](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterReason-FilterChange 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterReason.FilterChange')
  - [Initial](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterReason-Initial 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterReason.Initial')
  - [Insertion](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterReason-Insertion 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterReason.Insertion')
- [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState')
  - [#ctor(filter,isAvailable)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter,System-Boolean- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState.#ctor(Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter,System.Boolean)')
  - [#ctor(filter,isAvailable,isSelected)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter,System-Boolean,System-Boolean- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState.#ctor(Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter,System.Boolean,System.Boolean)')
  - [Filter](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-Filter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState.Filter')
  - [IsAvailable](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-IsAvailable 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState.IsAvailable')
  - [IsSelected](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-IsSelected 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState.IsSelected')
  - [ToString()](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-ToString 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState.ToString')
  - [WithAvailability(isAvailable)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-WithAvailability-System-Boolean- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState.WithAvailability(System.Boolean)')
  - [WithSelected(availability)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-WithSelected-System-Boolean- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState.WithSelected(System.Boolean)')
- [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem')
  - [#ctor(displayText,source,icon,suffix)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Core-Imaging-AccessibleImageId- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.#ctor(System.String,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource,Microsoft.VisualStudio.Core.Imaging.AccessibleImageId)')
  - [#ctor(displayText,source,icon,filters)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Core-Imaging-AccessibleImageId,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter}- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.#ctor(System.String,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource,Microsoft.VisualStudio.Core.Imaging.AccessibleImageId,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter})')
  - [#ctor(displayText,source,icon,filters,suffix)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Core-Imaging-AccessibleImageId,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter},System-String- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.#ctor(System.String,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource,Microsoft.VisualStudio.Core.Imaging.AccessibleImageId,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter},System.String)')
  - [#ctor(displayText,source,icon,filters,suffix,insertText,sortText,filterText,attributeIcons)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Core-Imaging-AccessibleImageId,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter},System-String,System-String,System-String,System-String,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Core-Imaging-AccessibleImageId}- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.#ctor(System.String,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource,Microsoft.VisualStudio.Core.Imaging.AccessibleImageId,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter},System.String,System.String,System.String,System.String,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Core.Imaging.AccessibleImageId})')
  - [#ctor(displayText,source)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.#ctor(System.String,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource)')
  - [#ctor(displayText,source,icon,suffix)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Text-Adornments-ImageElement- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.#ctor(System.String,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource,Microsoft.VisualStudio.Text.Adornments.ImageElement)')
  - [#ctor(displayText,source,icon,filters)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Text-Adornments-ImageElement,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter}- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.#ctor(System.String,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource,Microsoft.VisualStudio.Text.Adornments.ImageElement,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter})')
  - [#ctor(displayText,source,icon,filters,suffix)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Text-Adornments-ImageElement,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter},System-String- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.#ctor(System.String,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource,Microsoft.VisualStudio.Text.Adornments.ImageElement,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter},System.String)')
  - [#ctor(displayText,source,icon,filters,suffix,insertText,sortText,filterText,attributeIcons)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Text-Adornments-ImageElement,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter},System-String,System-String,System-String,System-String,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Text-Adornments-ImageElement}- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.#ctor(System.String,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource,Microsoft.VisualStudio.Text.Adornments.ImageElement,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter},System.String,System.String,System.String,System.String,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Text.Adornments.ImageElement})')
  - [AttributeIcons](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-AttributeIcons 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.AttributeIcons')
  - [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.DisplayText')
  - [Filters](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-Filters 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.Filters')
  - [FilterText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-FilterText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.FilterText')
  - [Icon](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-Icon 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.Icon')
  - [InsertText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-InsertText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.InsertText')
  - [Properties](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-Properties 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.Properties')
  - [SortText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-SortText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.SortText')
  - [Source](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-Source 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.Source')
  - [Suffix](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-Suffix 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.Suffix')
- [CompletionItemEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemEventArgs 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemEventArgs')
  - [#ctor()](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemEventArgs-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemEventArgs.#ctor(Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem)')
  - [Item](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemEventArgs-Item 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemEventArgs.Item')
- [CompletionItemSelectedEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelectedEventArgs 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemSelectedEventArgs')
  - [#ctor(selectedItem,suggestionModeSelected)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelectedEventArgs-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem,System-Boolean- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemSelectedEventArgs.#ctor(Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem,System.Boolean)')
  - [SelectedItem](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelectedEventArgs-SelectedItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemSelectedEventArgs.SelectedItem')
  - [SuggestionModeSelected](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelectedEventArgs-SuggestionModeSelected 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemSelectedEventArgs.SuggestionModeSelected')
- [CompletionItemSelection](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelection 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemSelection')
  - [NoChange](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelection-NoChange 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemSelection.NoChange')
  - [Selected](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelection-Selected 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemSelection.Selected')
  - [SoftSelected](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelection-SoftSelected 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemSelection.SoftSelected')
- [CompletionItemsWithHighlightEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemsWithHighlightEventArgs 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemsWithHighlightEventArgs')
  - [#ctor()](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemsWithHighlightEventArgs-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight}- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemsWithHighlightEventArgs.#ctor(System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight})')
  - [Items](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemsWithHighlightEventArgs-Items 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemsWithHighlightEventArgs.Items')
- [CompletionItemWithHighlight](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight')
  - [#ctor(completionItem)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight.#ctor(Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem)')
  - [#ctor(completionItem,highlightedSpans)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Text-Span}- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight.#ctor(Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Text.Span})')
  - [CompletionItem](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight.CompletionItem')
  - [HighlightedSpans](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight-HighlightedSpans 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight.HighlightedSpans')
- [CompletionPresentationViewModel](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionPresentationViewModel')
  - [#ctor(items,filters,applicableSpan,useSoftSelection,useSuggestionMode,selectSuggestionMode,selectedItemIndex,suggestionModeItem)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight},System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState},Microsoft-VisualStudio-Text-ITrackingSpan,System-Boolean,System-Boolean,System-Boolean,System-Int32,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-SuggestionItemOptions- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionPresentationViewModel.#ctor(System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight},System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState},Microsoft.VisualStudio.Text.ITrackingSpan,System.Boolean,System.Boolean,System.Boolean,System.Int32,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.SuggestionItemOptions)')
  - [ApplicableSpan](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-ApplicableSpan 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionPresentationViewModel.ApplicableSpan')
  - [Filters](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-Filters 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionPresentationViewModel.Filters')
  - [Items](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-Items 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionPresentationViewModel.Items')
  - [SelectedItemIndex](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-SelectedItemIndex 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionPresentationViewModel.SelectedItemIndex')
  - [SelectSuggestionMode](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-SelectSuggestionMode 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionPresentationViewModel.SelectSuggestionMode')
  - [SuggestionItemOptions](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-SuggestionItemOptions 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionPresentationViewModel.SuggestionItemOptions')
  - [SuggestionModeItem](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-SuggestionModeItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionPresentationViewModel.SuggestionModeItem')
  - [UseSoftSelection](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-UseSoftSelection 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionPresentationViewModel.UseSoftSelection')
  - [UseSuggestionMode](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-UseSuggestionMode 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionPresentationViewModel.UseSuggestionMode')
- [CompletionTrigger](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTrigger')
  - [#ctor(reason,character)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason,System-Char- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTrigger.#ctor(Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTriggerReason,System.Char)')
  - [#ctor(reason)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTrigger.#ctor(Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTriggerReason)')
  - [Character](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger-Character 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTrigger.Character')
  - [Reason](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger-Reason 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTrigger.Reason')
- [CompletionTriggeredEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggeredEventArgs 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTriggeredEventArgs')
  - [#ctor(completionSession,textView)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggeredEventArgs-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession,Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTriggeredEventArgs.#ctor(Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession,Microsoft.VisualStudio.Text.Editor.ITextView)')
  - [CompletionSession](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggeredEventArgs-CompletionSession 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTriggeredEventArgs.CompletionSession')
  - [TextView](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggeredEventArgs-TextView 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTriggeredEventArgs.TextView')
- [CompletionTriggerReason](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTriggerReason')
  - [Deletion](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason-Deletion 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTriggerReason.Deletion')
  - [Insertion](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason-Insertion 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTriggerReason.Insertion')
  - [Invoke](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason-Invoke 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTriggerReason.Invoke')
  - [InvokeAndCommitIfUnique](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason-InvokeAndCommitIfUnique 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTriggerReason.InvokeAndCommitIfUnique')
  - [Snippets](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason-Snippets 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTriggerReason.Snippets')
- [DetailsTemplateNameAttribute](#T-Microsoft-VisualStudio-Language-CodeLens-Remoting-DetailsTemplateNameAttribute 'Microsoft.VisualStudio.Language.CodeLens.Remoting.DetailsTemplateNameAttribute')
  - [#ctor()](#M-Microsoft-VisualStudio-Language-CodeLens-Remoting-DetailsTemplateNameAttribute-#ctor-System-String- 'Microsoft.VisualStudio.Language.CodeLens.Remoting.DetailsTemplateNameAttribute.#ctor(System.String)')
  - [DetailsTemplateName](#P-Microsoft-VisualStudio-Language-CodeLens-Remoting-DetailsTemplateNameAttribute-DetailsTemplateName 'Microsoft.VisualStudio.Language.CodeLens.Remoting.DetailsTemplateNameAttribute.DetailsTemplateName')
- [FilteredCompletionModel](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.FilteredCompletionModel')
  - [#ctor(items,selectedItemIndex)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight},System-Int32- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.FilteredCompletionModel.#ctor(System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight},System.Int32)')
  - [#ctor(items,selectedItemIndex,filters)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight},System-Int32,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState}- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.FilteredCompletionModel.#ctor(System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight},System.Int32,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState})')
  - [#ctor(items,selectedItemIndex,filters,selectionMode,uniqueItem)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight},System-Int32,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState},Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelection,System-Boolean,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.FilteredCompletionModel.#ctor(System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight},System.Int32,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState},Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemSelection,System.Boolean,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem)')
  - [CenterSelection](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-CenterSelection 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.FilteredCompletionModel.CenterSelection')
  - [Filters](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-Filters 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.FilteredCompletionModel.Filters')
  - [Items](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-Items 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.FilteredCompletionModel.Items')
  - [SelectedItemIndex](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-SelectedItemIndex 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.FilteredCompletionModel.SelectedItemIndex')
  - [SelectionMode](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-SelectionMode 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.FilteredCompletionModel.SelectionMode')
  - [UniqueItem](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-UniqueItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.FilteredCompletionModel.UniqueItem')
- [IAsyncCodeLensDataPoint](#T-Microsoft-VisualStudio-Language-CodeLens-Remoting-IAsyncCodeLensDataPoint 'Microsoft.VisualStudio.Language.CodeLens.Remoting.IAsyncCodeLensDataPoint')
  - [Descriptor](#P-Microsoft-VisualStudio-Language-CodeLens-Remoting-IAsyncCodeLensDataPoint-Descriptor 'Microsoft.VisualStudio.Language.CodeLens.Remoting.IAsyncCodeLensDataPoint.Descriptor')
  - [GetDataAsync()](#M-Microsoft-VisualStudio-Language-CodeLens-Remoting-IAsyncCodeLensDataPoint-GetDataAsync-System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.CodeLens.Remoting.IAsyncCodeLensDataPoint.GetDataAsync(System.Threading.CancellationToken)')
  - [GetDetailsAsync()](#M-Microsoft-VisualStudio-Language-CodeLens-Remoting-IAsyncCodeLensDataPoint-GetDetailsAsync-System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.CodeLens.Remoting.IAsyncCodeLensDataPoint.GetDetailsAsync(System.Threading.CancellationToken)')
- [IAsyncCodeLensDataPointProvider](#T-Microsoft-VisualStudio-Language-CodeLens-Remoting-IAsyncCodeLensDataPointProvider 'Microsoft.VisualStudio.Language.CodeLens.Remoting.IAsyncCodeLensDataPointProvider')
  - [CanCreateDataPointAsync(descriptor)](#M-Microsoft-VisualStudio-Language-CodeLens-Remoting-IAsyncCodeLensDataPointProvider-CanCreateDataPointAsync-Microsoft-VisualStudio-Language-CodeLens-Remoting-CodeLensDescriptor,System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.CodeLens.Remoting.IAsyncCodeLensDataPointProvider.CanCreateDataPointAsync(Microsoft.VisualStudio.Language.CodeLens.Remoting.CodeLensDescriptor,System.Threading.CancellationToken)')
  - [CreateDataPointAsync(descriptor)](#M-Microsoft-VisualStudio-Language-CodeLens-Remoting-IAsyncCodeLensDataPointProvider-CreateDataPointAsync-Microsoft-VisualStudio-Language-CodeLens-Remoting-CodeLensDescriptor,System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.CodeLens.Remoting.IAsyncCodeLensDataPointProvider.CreateDataPointAsync(Microsoft.VisualStudio.Language.CodeLens.Remoting.CodeLensDescriptor,System.Threading.CancellationToken)')
- [IAsyncCompletionBroker](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionBroker 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionBroker')
  - [GetSession(textView)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionBroker-GetSession-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionBroker.GetSession(Microsoft.VisualStudio.Text.Editor.ITextView)')
  - [IsCompletionActive(textView)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionBroker-IsCompletionActive-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionBroker.IsCompletionActive(Microsoft.VisualStudio.Text.Editor.ITextView)')
  - [IsCompletionSupported(textView)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionBroker-IsCompletionSupported-Microsoft-VisualStudio-Utilities-IContentType- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionBroker.IsCompletionSupported(Microsoft.VisualStudio.Utilities.IContentType)')
  - [TriggerCompletion(textView,triggerLocation,typeChar)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionBroker-TriggerCompletion-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-SnapshotPoint,System-Char- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionBroker.TriggerCompletion(Microsoft.VisualStudio.Text.Editor.ITextView,Microsoft.VisualStudio.Text.SnapshotPoint,System.Char)')
- [IAsyncCompletionCommitManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionCommitManager')
  - [PotentialCommitCharacters](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager-PotentialCommitCharacters 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionCommitManager.PotentialCommitCharacters')
  - [ShouldCommitCompletion(typeChar,location)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager-ShouldCommitCompletion-System-Char,Microsoft-VisualStudio-Text-SnapshotPoint- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionCommitManager.ShouldCommitCompletion(System.Char,Microsoft.VisualStudio.Text.SnapshotPoint)')
  - [TryCommit(view,buffer,item,applicableSpan,typedChar,token)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager-TryCommit-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-ITextBuffer,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem,Microsoft-VisualStudio-Text-ITrackingSpan,System-Char,System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionCommitManager.TryCommit(Microsoft.VisualStudio.Text.Editor.ITextView,Microsoft.VisualStudio.Text.ITextBuffer,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem,Microsoft.VisualStudio.Text.ITrackingSpan,System.Char,System.Threading.CancellationToken)')
- [IAsyncCompletionCommitManagerProvider](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManagerProvider 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionCommitManagerProvider')
  - [GetOrCreate(textView)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManagerProvider-GetOrCreate-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionCommitManagerProvider.GetOrCreate(Microsoft.VisualStudio.Text.Editor.ITextView)')
- [IAsyncCompletionItemManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager')
  - [SortCompletionListAsync(session,data,token)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager-SortCompletionListAsync-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData,System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intelsuglisense.AsyncCompletion.IAsyncCompletionItemManager.SortCompletionListAsync(Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInitialData,System.Threading.CancellationToken)')
  - [UpdateCompletionListAsync(session,data,token)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager-UpdateCompletionListAsync-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData,System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager.UpdateCompletionListAsync(Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInstantenousData,System.Threading.CancellationToken)')
- [IAsyncCompletionItemManagerProvider](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManagerProvider 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManagerProvider')
  - [GetOrCreate(textView)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManagerProvider-GetOrCreate-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManagerProvider.GetOrCreate(Microsoft.VisualStudio.Text.Editor.ITextView)')
- [IAsyncCompletionSession](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession')
  - [ApplicableSpan](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-ApplicableSpan 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession.ApplicableSpan')
  - [IsDismissed](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-IsDismissed 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession.IsDismissed')
  - [TextView](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-TextView 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession.TextView')
  - [Commit(typedChar,token)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-Commit-System-Char,System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession.Commit(System.Char,System.Threading.CancellationToken)')
  - [CommitIfUnique(token)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-CommitIfUnique-System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession.CommitIfUnique(System.Threading.CancellationToken)')
  - [Dismiss()](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-Dismiss 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession.Dismiss')
  - [GetBuilderItems()](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-GetBuilderItems-System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession.GetBuilderItems(System.Threading.CancellationToken)')
  - [GetItems()](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-GetItems-System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession.GetItems(System.Threading.CancellationToken)')
  - [GetSelectedItem()](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-GetSelectedItem-System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession.GetSelectedItem(System.Threading.CancellationToken)')
  - [OpenOrUpdate(trigger,triggerLocation,token)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-OpenOrUpdate-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger,Microsoft-VisualStudio-Text-SnapshotPoint,System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession.OpenOrUpdate(Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTrigger,Microsoft.VisualStudio.Text.SnapshotPoint,System.Threading.CancellationToken)')
  - [ShouldCommit(typedChar,triggerLocation,token)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-ShouldCommit-System-Char,Microsoft-VisualStudio-Text-SnapshotPoint,System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession.ShouldCommit(System.Char,Microsoft.VisualStudio.Text.SnapshotPoint,System.Threading.CancellationToken)')
- [IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource')
  - [GetCompletionContextAsync(trigger,triggerLocation,applicableSpan)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource-GetCompletionContextAsync-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger,Microsoft-VisualStudio-Text-SnapshotPoint,Microsoft-VisualStudio-Text-SnapshotSpan,System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource.GetCompletionContextAsync(Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTrigger,Microsoft.VisualStudio.Text.SnapshotPoint,Microsoft.VisualStudio.Text.SnapshotSpan,System.Threading.CancellationToken)')
  - [GetDescriptionAsync(item)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource-GetDescriptionAsync-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem,System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource.GetDescriptionAsync(Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem,System.Threading.CancellationToken)')
  - [TryGetApplicableSpan(typeChar,triggerLocation,applicableSpan)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource-TryGetApplicableSpan-System-Char,Microsoft-VisualStudio-Text-SnapshotPoint,Microsoft-VisualStudio-Text-SnapshotSpan@- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource.TryGetApplicableSpan(System.Char,Microsoft.VisualStudio.Text.SnapshotPoint,Microsoft.VisualStudio.Text.SnapshotSpan@)')
- [IAsyncCompletionSourceProvider](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSourceProvider 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSourceProvider')
  - [GetOrCreate(textView)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSourceProvider-GetOrCreate-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSourceProvider.GetOrCreate(Microsoft.VisualStudio.Text.Editor.ITextView)')
- [ICompletionPresenter](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.ICompletionPresenter')
  - [Close()](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenter-Close 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.ICompletionPresenter.Close')
  - [Open(presentation)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenter-Open-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.ICompletionPresenter.Open(Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionPresentationViewModel)')
  - [Update(presentation)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenter-Update-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.ICompletionPresenter.Update(Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionPresentationViewModel)')
- [ICompletionPresenterProvider](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenterProvider 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.ICompletionPresenterProvider')
  - [ResultsPerPage](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenterProvider-ResultsPerPage 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.ICompletionPresenterProvider.ResultsPerPage')
  - [GetOrCreate(textView)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenterProvider-GetOrCreate-Microsoft-VisualStudio-Text-Editor-ITextView- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.ICompletionPresenterProvider.GetOrCreate(Microsoft.VisualStudio.Text.Editor.ITextView)')
- [InitialSelectionOption](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-InitialSelectionOption 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.InitialSelectionOption')
  - [NoSelection](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-InitialSelectionOption-NoSelection 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.InitialSelectionOption.NoSelection')
  - [RegularSelection](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-InitialSelectionOption-RegularSelection 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.InitialSelectionOption.RegularSelection')
  - [SoftSelection](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-InitialSelectionOption-SoftSelection 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.InitialSelectionOption.SoftSelection')
- [PredefinedCompletionNames](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-PredefinedCompletionNames 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.PredefinedCompletionNames')
  - [CompletionCommandHandlers](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-PredefinedCompletionNames-CompletionCommandHandlers 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.PredefinedCompletionNames.CompletionCommandHandlers')
  - [DefaultCompletionItemManager](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-PredefinedCompletionNames-DefaultCompletionItemManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.PredefinedCompletionNames.DefaultCompletionItemManager')
  - [DefaultCompletionPresenter](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-PredefinedCompletionNames-DefaultCompletionPresenter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.PredefinedCompletionNames.DefaultCompletionPresenter')
  - [SuggestionModeInCompletionOptionName](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-PredefinedCompletionNames-SuggestionModeInCompletionOptionName 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.PredefinedCompletionNames.SuggestionModeInCompletionOptionName')
  - [SuggestionModeInDebuggerCompletionOptionName](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-PredefinedCompletionNames-SuggestionModeInDebuggerCompletionOptionName 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.PredefinedCompletionNames.SuggestionModeInDebuggerCompletionOptionName')
- [SessionInitialData](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInitialData')
  - [#ctor(initialList,snapshot,initialTrigger)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-CompletionItem},Microsoft-VisualStudio-Text-ITextSnapshot,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-InitialTrigger- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInitialData.#ctor(System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.CompletionItem},Microsoft.VisualStudio.Text.ITextSnapshot,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.InitialTrigger)')
  - [InitialList](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData-InitialList 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInitialData.InitialList')
  - [InitialTrigger](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData-InitialTrigger 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInitialData.InitialTrigger')
  - [Snapshot](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData-Snapshot 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInitialData.Snapshot')
- [SessionInstantenousData](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInstantenousData')
  - [#ctor(initialSortedList,snapshot,initialTrigger,updateTrigger,selectedFilters,isSoftSelected,isUnavailable)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-CompletionItem},Microsoft-VisualStudio-Text-ITextSnapshot,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-InitialTrigger,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-UpdateTrigger,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-CompletionFilterWithState},System-Boolean,System-Boolean- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInstantenousData.#ctor(System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.CompletionItem},Microsoft.VisualStudio.Text.ITextSnapshot,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.InitialTrigger,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.UpdateTrigger,System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.CompletionFilterWithState},System.Boolean,System.Boolean)')
  - [InitialSortedList](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-InitialSortedList 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInstantenousData.InitialSortedList')
  - [InitialTrigger](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-InitialTrigger 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInstantenousData.InitialTrigger')
  - [IsSoftSelected](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-IsSoftSelected 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInstantenousData.IsSoftSelected')
  - [IsUnavailable](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-IsUnavailable 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInstantenousData.IsUnavailable')
  - [SelectedFilters](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-SelectedFilters 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInstantenousData.SelectedFilters')
  - [Snapshot](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-Snapshot 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInstantenousData.Snapshot')
  - [UpdateTrigger](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-UpdateTrigger 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInstantenousData.UpdateTrigger')
- [SuggestionItemOptions](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-SuggestionItemOptions 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.SuggestionItemOptions')
  - [#ctor(displayTextWhenEmpty,toolTipText)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-SuggestionItemOptions-#ctor-System-String,System-String- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.SuggestionItemOptions.#ctor(System.String,System.String)')
- [UpdateTrigger](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-UpdateTrigger 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.UpdateTrigger')
  - [#ctor(reason,character)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-UpdateTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterReason,System-Char- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.UpdateTrigger.#ctor(Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterReason,System.Char)')
  - [#ctor(reason)](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-UpdateTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterReason- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.UpdateTrigger.#ctor(Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterReason)')
  - [Character](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-UpdateTrigger-Character 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.UpdateTrigger.Character')
  - [Reason](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-UpdateTrigger-Reason 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.UpdateTrigger.Reason')

<a name='assembly'></a>
# Microsoft.VisualStudio.Language [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitBehavior'></a>
## CommitBehavior [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitBehavior 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

Instructs the editor how to behave after invoking the custom commit method.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitBehavior-None'></a>
### None `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitBehavior-None 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Use the default behavior

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitBehavior-RaiseFurtherCommandHandlers'></a>
### RaiseFurtherCommandHandlers `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitBehavior-RaiseFurtherCommandHandlers 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Raises further invocation of the ReturnKey and Tab command handlers. By default, editor doesn't invoke ReturnKey and Tab command handlers after committing completion session.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitBehavior-SuppressFurtherCommandHandlers'></a>
### SuppressFurtherCommandHandlers `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitBehavior-SuppressFurtherCommandHandlers 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Surpresses further invocation of the TypeChar command handlers. By default, editor invoke these command handlers to enable features such as brace completion.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitResult'></a>
## CommitResult [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitResult 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

Tracks whether the commit occured, and provides instructions for behavior after committing.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitResult-#ctor-System-Boolean,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitBehavior-'></a>
### #ctor(isHandled,behavior) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitResult-#ctor-System-Boolean,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitBehavior- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a [CommitResult](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitResult 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CommitResult') with specified properties.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| isHandled | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether the commit occured |
| behavior | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CommitBehavior](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitBehavior 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CommitBehavior') | Desired behavior after committing |

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitResult-Handled'></a>
### Handled `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitResult-Handled 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Marks this commit as handled. No other [IAsyncCompletionCommitManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionCommitManager') will be asked to commit.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitResult-Unhandled'></a>
### Unhandled `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitResult-Unhandled 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Marks this commit as unhandled. Another [IAsyncCompletionCommitManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionCommitManager') will be asked to commit.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitResult-Behavior'></a>
### Behavior `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitResult-Behavior 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Desired behavior after committing, respected even when [IsHandled](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitResult-IsHandled 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CommitResult.IsHandled') is unset.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitResult-IsHandled'></a>
### IsHandled `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CommitResult-IsHandled 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether the commit occured. If true, no other [IAsyncCompletionCommitManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionCommitManager') will be asked to commit. If false, another [IAsyncCompletionCommitManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionCommitManager') will be asked to commit.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionClosedEventArgs'></a>
## CompletionClosedEventArgs [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionClosedEventArgs 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

This class is used to notify completion's logic when the UI closes

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionClosedEventArgs-#ctor-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### #ctor(textView) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionClosedEventArgs-#ctor-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs instance of [CompletionClosedEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionClosedEventArgs 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionClosedEventArgs').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| textView | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | [ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') that hosted this completion UI |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionClosedEventArgs-TextView'></a>
### TextView `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionClosedEventArgs-TextView 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

[ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') that hosted completion UI

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext'></a>
## CompletionContext [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

This type is used to transfer data from [IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource') to [IAsyncCompletionBroker](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionBroker 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionBroker') and further to [IAsyncCompletionItemManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager')

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem}-'></a>
### #ctor(items) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [CompletionContext](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionContext') with specified [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem')s. Completion will use default selection and no suggestion mode, unless overriden by another [IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem}') | Available completion items |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem},System-Boolean,System-Boolean,System-String-'></a>
### #ctor(items,useSoftSelection,useSuggestionMode,suggestionModeDescription) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem},System-Boolean,System-Boolean,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [CompletionContext](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionContext') with [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem')s with specified suggestion mode and soft selection properties.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem}') | Available completion items |
| useSoftSelection | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether UI should use soft selection |
| useSuggestionMode | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether UI should enter suggestion mode |
| suggestionModeDescription | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Explains why suggestion mode is active. It is displayed when applicableSpan is empty. Otherwise, UI displays content of applicableSpan. May be null. |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem},System-Boolean,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-SuggestionItemOptions-'></a>
### #ctor(items,useSoftSelection,suggestionModeOptions) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem},System-Boolean,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-SuggestionItemOptions- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Construsts [CompletionContext](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionContext') with specified [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem')s. Completion will use specified selection mode, and if [SuggestionModeOptions](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-SuggestionModeOptions 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionContext.SuggestionModeOptions') is not null, it will use suggestion mode with specified options.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem}') | Available completion items |
| useSoftSelection | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether UI should use soft selection. Default is false. Usually it is true when `suggestionModeOptions` is set |
| suggestionModeOptions | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.SuggestionItemOptions](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-SuggestionItemOptions 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.SuggestionItemOptions') | Whether there should be completion item |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem},Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-InitialSelectionOption,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-SuggestionItemOptions-'></a>
### #ctor(items,useSoftSelection,suggestionModeOptions) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem},Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-InitialSelectionOption,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-SuggestionItemOptions- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Construsts [CompletionContext](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionContext') with specified [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem')s. Completion will use specified selection mode, and if [SuggestionModeOptions](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-SuggestionModeOptions 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionContext.SuggestionModeOptions') is not null, it will use suggestion mode with specified options.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem}') | Available completion items |
| useSoftSelection | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.InitialSelectionOption](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-InitialSelectionOption 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.InitialSelectionOption') | Whether UI should use soft selection. Default is false. Usually it is true when `suggestionModeOptions` is set |
| suggestionModeOptions | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.SuggestionItemOptions](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-SuggestionItemOptions 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.SuggestionItemOptions') | Whether there should be completion item |

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-Default'></a>
### Default `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-Default 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Empty completion context, when [IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource') offers no items pertinent to given location.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-Items'></a>
### Items `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-Items 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set of completion items available at a location

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-SuggestionModeOptions'></a>
### SuggestionModeOptions `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-SuggestionModeOptions 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

When set, uses suggestion mode with options specified in this object. When null, this context does not provide a suggestion mode item.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-UseSoftSelection'></a>
### UseSoftSelection `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext-UseSoftSelection 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

When set to true, the completion list will be initially soft-selected. Soft selection means that typing commit characters will not commit the item. The item may be committed only by using TAB or double-clicking. Soft selection is represented by a border around the item, without a background fill. Selecting another item automatically disables soft selection and enables full selection.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter'></a>
## CompletionFilter [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

Identifies a filter that toggles exclusive display of [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem')s that reference it.

##### Example

static CompletionFilter MyFilter = new CompletionFilter("My items", "m", MyItemsImageMoniker);

##### Remarks

These instances should be singletons. All [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem')s that should be filtered using the same filter button must use the same reference to the instance of [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter').

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter-#ctor-System-String,System-String,Microsoft-VisualStudio-Text-Adornments-ImageElement-'></a>
### #ctor(displayText,accessKey,image) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter-#ctor-System-String,System-String,Microsoft-VisualStudio-Text-Adornments-ImageElement- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs an instance of CompletionFilter.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| displayText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Name of this filter |
| accessKey | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Key used in a keyboard shortcut that toggles this filter. |
| image | [Microsoft.VisualStudio.Text.Adornments.ImageElement](#T-Microsoft-VisualStudio-Text-Adornments-ImageElement 'Microsoft.VisualStudio.Text.Adornments.ImageElement') | Image that represents this filter |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter-AccessKey'></a>
### AccessKey `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter-AccessKey 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Key used in a keyboard shortcut that toggles this filter.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter-DisplayText'></a>
### DisplayText `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter-DisplayText 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Name of this filter.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter-Image'></a>
### Image `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter-Image 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

[ImageElement](#T-Microsoft-VisualStudio-Text-Adornments-ImageElement 'Microsoft.VisualStudio.Text.Adornments.ImageElement') that represents this filter.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterChangedEventArgs'></a>
## CompletionFilterChangedEventArgs [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterChangedEventArgs 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

This class is used to notify completion's logic of selection change in the filter UI

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterChangedEventArgs-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState}-'></a>
### #ctor(filters) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterChangedEventArgs-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs instance of [CompletionFilterChangedEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterChangedEventArgs 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterChangedEventArgs').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filters | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState}') | Current state of the filters |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterChangedEventArgs-Filters'></a>
### Filters `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterChangedEventArgs-Filters 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Current state of the filters

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterReason'></a>
## CompletionFilterReason [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterReason 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

Describes the kind of action that triggered completion to filter.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterReason-Deletion'></a>
### Deletion `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterReason-Deletion 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion was triggered via an action deleting a character from the document.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterReason-FilterChange'></a>
### FilterChange `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterReason-FilterChange 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Update was triggered by changing filters

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterReason-Initial'></a>
### Initial `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterReason-Initial 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion was triggered by a direct invocation of the completion feature using the Edit.ListMember command.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterReason-Insertion'></a>
### Insertion `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterReason-Insertion 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion was triggered via an action inserting a character into the document.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState'></a>
## CompletionFilterWithState [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

Immutable data transfer object used to communicate between the completion session and completion UI

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter,System-Boolean-'></a>
### #ctor(filter,isAvailable) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs a new instance of [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter') | Reference to [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter') |
| isAvailable | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether this [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter') is available |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter,System-Boolean,System-Boolean-'></a>
### #ctor(filter,isAvailable,isSelected) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter,System-Boolean,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs a new instance of [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState') when selected state is known.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter') | Reference to [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter') |
| isAvailable | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether this [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter') is available |
| isSelected | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether this [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter') is selected |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-Filter'></a>
### Filter `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-Filter 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Reference to the completion filter

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-IsAvailable'></a>
### IsAvailable `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-IsAvailable 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether the filter is available. Filter should be available when there are visible [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem')s that define this [Filter](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-Filter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState.Filter') in their [Filters](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-Filters 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.Filters')

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-IsSelected'></a>
### IsSelected `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-IsSelected 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether the filter is selected by the user.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-ToString'></a>
### ToString() `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-ToString 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Override for nice debugger display

##### Parameters

This method has no parameters.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-WithAvailability-System-Boolean-'></a>
### WithAvailability(isAvailable) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-WithAvailability-System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns instance of [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState') with specified [IsAvailable](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-IsAvailable 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState.IsAvailable')

##### Returns

Updated instance of [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| isAvailable | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Value to use for [IsAvailable](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-IsAvailable 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState.IsAvailable') |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-WithSelected-System-Boolean-'></a>
### WithSelected(availability) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-WithSelected-System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns instance of [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState') with specified [IsSelected](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-IsSelected 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState.IsSelected')

##### Returns

Updated instance of [CompletionFilterWithState](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| availability | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Value to use for [IsSelected](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState-IsSelected 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState.IsSelected') |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem'></a>
## CompletionItem [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

This class, returned from [IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource'), represents a single entry to be displayed in the completion UI. This class implements [IPropertyOwner](#T-Microsoft-VisualStudio-Utilities-IPropertyOwner 'Microsoft.VisualStudio.Utilities.IPropertyOwner')

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Core-Imaging-AccessibleImageId-'></a>
### #ctor(displayText,source,icon,suffix) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Core-Imaging-AccessibleImageId- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a completion item whose [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.DisplayText'), [InsertText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-InsertText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.InsertText'), [SortText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-SortText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.SortText') and [FilterText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-FilterText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.FilterText') are all the same, there is an image, and there are no filter, suffix nor attribute images associated with this item.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| displayText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Text to use in the UI, when sorting, filtering and completing |
| source | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource') | Reference to [IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource') that created this item |
| icon | [Microsoft.VisualStudio.Core.Imaging.AccessibleImageId](#T-Microsoft-VisualStudio-Core-Imaging-AccessibleImageId 'Microsoft.VisualStudio.Core.Imaging.AccessibleImageId') | Image displayed in the UI |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Core-Imaging-AccessibleImageId,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter}-'></a>
### #ctor(displayText,source,icon,filters) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Core-Imaging-AccessibleImageId,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a completion item whose [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.DisplayText'), [InsertText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-InsertText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.InsertText'), [SortText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-SortText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.SortText') and [FilterText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-FilterText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.FilterText') are all the same, there is an image, filters, and there are no suffix nor attribute images associated with this item.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| displayText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Text to use in the UI, when sorting, filtering and completing |
| source | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource') | Reference to [IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource') that created this item |
| icon | [Microsoft.VisualStudio.Core.Imaging.AccessibleImageId](#T-Microsoft-VisualStudio-Core-Imaging-AccessibleImageId 'Microsoft.VisualStudio.Core.Imaging.AccessibleImageId') | Image displayed in the UI |
| filters | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter}') | [ImmutableArray](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray') of references to [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter')s applicable to this item |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Core-Imaging-AccessibleImageId,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter},System-String-'></a>
### #ctor(displayText,source,icon,filters,suffix) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Core-Imaging-AccessibleImageId,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter},System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a completion item whose [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.DisplayText'), [InsertText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-InsertText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.InsertText'), [SortText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-SortText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.SortText') and [FilterText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-FilterText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.FilterText') are all the same, there is an image, filters, suffix, and there are no attribute images associated with this item.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| displayText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Text to use in the UI, when sorting, filtering and completing |
| source | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource') | Reference to [IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource') that created this item |
| icon | [Microsoft.VisualStudio.Core.Imaging.AccessibleImageId](#T-Microsoft-VisualStudio-Core-Imaging-AccessibleImageId 'Microsoft.VisualStudio.Core.Imaging.AccessibleImageId') | Image displayed in the UI |
| filters | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter}') | [ImmutableArray](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray') of references to [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter')s applicable to this item |
| suffix | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Additional text to display in the UI |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Core-Imaging-AccessibleImageId,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter},System-String,System-String,System-String,System-String,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Core-Imaging-AccessibleImageId}-'></a>
### #ctor(displayText,source,icon,filters,suffix,insertText,sortText,filterText,attributeIcons) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Core-Imaging-AccessibleImageId,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter},System-String,System-String,System-String,System-String,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Core-Imaging-AccessibleImageId}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a completion item, allowing customization of all of its properties.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| displayText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Text used in the UI |
| source | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource') | Reference to [IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource') that created this item |
| icon | [Microsoft.VisualStudio.Core.Imaging.AccessibleImageId](#T-Microsoft-VisualStudio-Core-Imaging-AccessibleImageId 'Microsoft.VisualStudio.Core.Imaging.AccessibleImageId') | Image displayed in the UI |
| filters | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter}') | [ImmutableArray](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray') of references to [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter')s applicable to this item |
| suffix | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Additional text to display in the UI |
| insertText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Text inserted when completing this item |
| sortText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Text used by [IAsyncCompletionItemManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager') when sorting against other items |
| filterText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Text used by [IAsyncCompletionItemManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager') when matching against the applicable span |
| attributeIcons | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Core.Imaging.AccessibleImageId}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Core.Imaging.AccessibleImageId}') | Additional images to display in the UI |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource-'></a>
### #ctor(displayText,source) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a completion item whose [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.DisplayText'), [InsertText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-InsertText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.InsertText'), [SortText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-SortText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.SortText') and [FilterText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-FilterText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.FilterText') are all the same, and there are no icon, filter, suffix nor attribute icons associated with this item.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| displayText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Text to use in the UI, when sorting, filtering and completing |
| source | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource') | Reference to [IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource') that created this item |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Text-Adornments-ImageElement-'></a>
### #ctor(displayText,source,icon,suffix) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Text-Adornments-ImageElement- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a completion item whose [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.DisplayText'), [InsertText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-InsertText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.InsertText'), [SortText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-SortText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.SortText') and [FilterText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-FilterText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.FilterText') are all the same, there is an image, and there are no filter, suffix nor attribute images associated with this item.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| displayText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Text to use in the UI, when sorting, filtering and completing |
| source | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource') | Reference to [IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource') that created this item |
| icon | [Microsoft.VisualStudio.Text.Adornments.ImageElement](#T-Microsoft-VisualStudio-Text-Adornments-ImageElement 'Microsoft.VisualStudio.Text.Adornments.ImageElement') | Image displayed in the UI |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Text-Adornments-ImageElement,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter}-'></a>
### #ctor(displayText,source,icon,filters) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Text-Adornments-ImageElement,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a completion item whose [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.DisplayText'), [InsertText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-InsertText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.InsertText'), [SortText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-SortText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.SortText') and [FilterText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-FilterText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.FilterText') are all the same, there is an image, filters, and there are no suffix nor attribute images associated with this item.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| displayText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Text to use in the UI, when sorting, filtering and completing |
| source | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource') | Reference to [IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource') that created this item |
| icon | [Microsoft.VisualStudio.Text.Adornments.ImageElement](#T-Microsoft-VisualStudio-Text-Adornments-ImageElement 'Microsoft.VisualStudio.Text.Adornments.ImageElement') | Image displayed in the UI |
| filters | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter}') | [ImmutableArray](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray') of references to [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter')s applicable to this item |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Text-Adornments-ImageElement,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter},System-String-'></a>
### #ctor(displayText,source,icon,filters,suffix) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Text-Adornments-ImageElement,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter},System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a completion item whose [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.DisplayText'), [InsertText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-InsertText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.InsertText'), [SortText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-SortText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.SortText') and [FilterText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-FilterText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.FilterText') are all the same, there is an image, filters, suffix, and there are no attribute images associated with this item.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| displayText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Text to use in the UI, when sorting, filtering and completing |
| source | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource') | Reference to [IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource') that created this item |
| icon | [Microsoft.VisualStudio.Text.Adornments.ImageElement](#T-Microsoft-VisualStudio-Text-Adornments-ImageElement 'Microsoft.VisualStudio.Text.Adornments.ImageElement') | Image displayed in the UI |
| filters | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter}') | [ImmutableArray](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray') of references to [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter')s applicable to this item |
| suffix | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Additional text to display in the UI |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Text-Adornments-ImageElement,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter},System-String,System-String,System-String,System-String,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Text-Adornments-ImageElement}-'></a>
### #ctor(displayText,source,icon,filters,suffix,insertText,sortText,filterText,attributeIcons) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-#ctor-System-String,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource,Microsoft-VisualStudio-Text-Adornments-ImageElement,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter},System-String,System-String,System-String,System-String,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Text-Adornments-ImageElement}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a completion item, allowing customization of all of its properties.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| displayText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Text used in the UI |
| source | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource') | Reference to [IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource') that created this item |
| icon | [Microsoft.VisualStudio.Text.Adornments.ImageElement](#T-Microsoft-VisualStudio-Text-Adornments-ImageElement 'Microsoft.VisualStudio.Text.Adornments.ImageElement') | Image displayed in the UI |
| filters | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter}') | [ImmutableArray](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray') of references to [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter')s applicable to this item |
| suffix | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Additional text to display in the UI |
| insertText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Text inserted when completing this item |
| sortText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Text used by [IAsyncCompletionItemManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager') when sorting against other items |
| filterText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Text used by [IAsyncCompletionItemManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager') when matching against the applicable span |
| attributeIcons | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Text.Adornments.ImageElement}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Text.Adornments.ImageElement}') | Additional images to display in the UI |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-AttributeIcons'></a>
### AttributeIcons `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-AttributeIcons 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Additional images to display in the UI. Usually, these images are displayed on the far right side of the UI.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-DisplayText'></a>
### DisplayText `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-DisplayText 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Text used in the UI

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-Filters'></a>
### Filters `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-Filters 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

[ImmutableArray](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray') of references to [CompletionFilter](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilter')s applicable to this item

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-FilterText'></a>
### FilterText `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-FilterText 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Text used by [IAsyncCompletionItemManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager') when matching against the applicable span

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-Icon'></a>
### Icon `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-Icon 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Image displayed in the UI

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-InsertText'></a>
### InsertText `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-InsertText 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Text inserted when completing this item

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-Properties'></a>
### Properties `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-Properties 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The collection of properties controlled by the property owner. See [Properties](#P-Microsoft-VisualStudio-Utilities-IPropertyOwner-Properties 'Microsoft.VisualStudio.Utilities.IPropertyOwner.Properties')

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-SortText'></a>
### SortText `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-SortText 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Text used by [IAsyncCompletionItemManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager') when sorting against other items

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-Source'></a>
### Source `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-Source 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Reference to the instance that will provide tooltip and custom commit method. Usually it is the same instance as the one that created this [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem')

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-Suffix'></a>
### Suffix `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-Suffix 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Additional text to display in the UI, after [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.DisplayText'). This text has less emphasis than [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.DisplayText') and is usually right-aligned.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemEventArgs'></a>
## CompletionItemEventArgs [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemEventArgs 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

This class is used to notify of an operation that affects a single [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem').

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemEventArgs-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-'></a>
### #ctor() `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemEventArgs-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs instance of [CompletionItemEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemEventArgs 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemEventArgs').

##### Parameters

This constructor has no parameters.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemEventArgs-Item'></a>
### Item `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemEventArgs-Item 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Relevant item

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelectedEventArgs'></a>
## CompletionItemSelectedEventArgs [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelectedEventArgs 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

This class is used to notify completion's logic of selecting through the UI

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelectedEventArgs-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem,System-Boolean-'></a>
### #ctor(selectedItem,suggestionModeSelected) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelectedEventArgs-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs instance of [CompletionItemSelectedEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelectedEventArgs 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemSelectedEventArgs').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| selectedItem | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem') | User-selected item |
| suggestionModeSelected | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether the selected item is a suggestion mode item |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelectedEventArgs-SelectedItem'></a>
### SelectedItem `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelectedEventArgs-SelectedItem 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Selected item. Might be null if there is no selection

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelectedEventArgs-SuggestionModeSelected'></a>
### SuggestionModeSelected `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelectedEventArgs-SuggestionModeSelected 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether selected item is a suggestion mode item

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelection'></a>
## CompletionItemSelection [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelection 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelection-NoChange'></a>
### NoChange `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelection-NoChange 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Don't change the current selection mode.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelection-Selected'></a>
### Selected `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelection-Selected 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set selection mode to regular selection: item is committed using Tab, mouse, enter and commit characters.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelection-SoftSelected'></a>
### SoftSelected `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelection-SoftSelected 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set selection mode to soft selection: item is committed only using Tab or mouse.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemsWithHighlightEventArgs'></a>
## CompletionItemsWithHighlightEventArgs [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemsWithHighlightEventArgs 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

This class is used to notify of an operation that affects multiple [CompletionItemWithHighlight](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight')s.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemsWithHighlightEventArgs-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight}-'></a>
### #ctor() `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemsWithHighlightEventArgs-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs instance of [CompletionItemEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemEventArgs 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemEventArgs').

##### Parameters

This constructor has no parameters.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemsWithHighlightEventArgs-Items'></a>
### Items `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemsWithHighlightEventArgs-Items 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Relevant items

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight'></a>
## CompletionItemWithHighlight [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

Wraps [CompletionItem](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight.CompletionItem') with information about highlighted parts of its [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.DisplayText').

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-'></a>
### #ctor(completionItem) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [CompletionItemWithHighlight](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight') without any highlighting. Used when the [CompletionItem](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight.CompletionItem') appears in the completion list without being a text match.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| completionItem | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem') | Instance of the [CompletionItem](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight.CompletionItem') |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Text-Span}-'></a>
### #ctor(completionItem,highlightedSpans) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Text-Span}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [CompletionItemWithHighlight](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight') with given highlighting. Used when text used to filter the completion list can be found in the [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.DisplayText').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| completionItem | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem') | Instance of the [CompletionItem](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight.CompletionItem') |
| highlightedSpans | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Text.Span}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Text.Span}') | [Span](#T-Microsoft-VisualStudio-Text-Span 'Microsoft.VisualStudio.Text.Span')s of [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.DisplayText') to highlight |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight-CompletionItem'></a>
### CompletionItem `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight-CompletionItem 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The completion item

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight-HighlightedSpans'></a>
### HighlightedSpans `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight-HighlightedSpans 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Which parts of [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.DisplayText') to highlight

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel'></a>
## CompletionPresentationViewModel [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

This class contains completion items, filters and other pieces of information used by [ICompletionPresenter](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.ICompletionPresenter') to render the completion UI.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight},System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState},Microsoft-VisualStudio-Text-ITrackingSpan,System-Boolean,System-Boolean,System-Boolean,System-Int32,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-SuggestionItemOptions-'></a>
### #ctor(items,filters,applicableSpan,useSoftSelection,useSuggestionMode,selectSuggestionMode,selectedItemIndex,suggestionModeItem) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight},System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState},Microsoft-VisualStudio-Text-ITrackingSpan,System-Boolean,System-Boolean,System-Boolean,System-Int32,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-SuggestionItemOptions- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [CompletionPresentationViewModel](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionPresentationViewModel')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight}') | Completion items to display with their highlighted spans |
| filters | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState}') | Completion filters with their available and selected state |
| applicableSpan | [Microsoft.VisualStudio.Text.ITrackingSpan](#T-Microsoft-VisualStudio-Text-ITrackingSpan 'Microsoft.VisualStudio.Text.ITrackingSpan') | Span pertinent to the completion session |
| useSoftSelection | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Controls whether selected item should be soft selected |
| useSuggestionMode | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Controls whether suggestion mode item is visible |
| selectSuggestionMode | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Controls whether suggestion mode item is selected |
| selectedItemIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Controls which item is selected. Use -1 in suggestion mode |
| suggestionModeItem | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem') | Suggestion mode item to display |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-ApplicableSpan'></a>
### ApplicableSpan `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-ApplicableSpan 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Span pertinent to the completion session.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-Filters'></a>
### Filters `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-Filters 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion filters with their available and selected state.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-Items'></a>
### Items `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-Items 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion items to display with their highlighted spans.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-SelectedItemIndex'></a>
### SelectedItemIndex `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-SelectedItemIndex 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Controls which item is selected. Use -1 in suggestion mode.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-SelectSuggestionMode'></a>
### SelectSuggestionMode `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-SelectSuggestionMode 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Controls whether suggestion mode item is selected.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-SuggestionItemOptions'></a>
### SuggestionItemOptions `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-SuggestionItemOptions 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

How to display the suggestion mode completion.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-SuggestionModeItem'></a>
### SuggestionModeItem `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-SuggestionModeItem 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Suggestion mode item to display.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-UseSoftSelection'></a>
### UseSoftSelection `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-UseSoftSelection 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Controls whether selected item should be soft selected.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-UseSuggestionMode'></a>
### UseSuggestionMode `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-UseSuggestionMode 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Controls whether suggestion mode item is visible.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger'></a>
## CompletionTrigger [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

What triggered the completion, but not where it happened. The reason we don't expose location is that for each extension, we map the point to a buffer with matching content type.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason,System-Char-'></a>
### #ctor(reason,character) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason,System-Char- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a [CompletionTrigger](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTrigger') associated with a text edit

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reason | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTriggerReason](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTriggerReason') | The kind of action that triggered completion to start |
| character | [System.Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') | Character that triggered completion |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason-'></a>
### #ctor(reason) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a [CompletionTrigger](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTrigger') not associated with a text edit

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reason | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTriggerReason](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTriggerReason') | The kind of action that triggered completion to start |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger-Character'></a>
### Character `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger-Character 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The text edit associated with the triggering action.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger-Reason'></a>
### Reason `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger-Reason 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The reason that completion was started.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggeredEventArgs'></a>
## CompletionTriggeredEventArgs [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggeredEventArgs 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

This class is used to notify about new [IAsyncCompletionSession](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession') being triggered

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggeredEventArgs-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession,Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### #ctor(completionSession,textView) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggeredEventArgs-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession,Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs instance of [CompletionItemSelectedEventArgs](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelectedEventArgs 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemSelectedEventArgs').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| completionSession | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession') | Newly created [IAsyncCompletionSession](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession') |
| textView | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | [ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') where completion was triggered |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggeredEventArgs-CompletionSession'></a>
### CompletionSession `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggeredEventArgs-CompletionSession 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Newly created [IAsyncCompletionSession](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession').

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggeredEventArgs-TextView'></a>
### TextView `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggeredEventArgs-TextView 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

[ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') where completion was triggered.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason'></a>
## CompletionTriggerReason [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

Describes the kind of action that initially triggered completion to open.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason-Deletion'></a>
### Deletion `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason-Deletion 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion was triggered via an action deleting a character from the document.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason-Insertion'></a>
### Insertion `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason-Insertion 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion was triggered via an action inserting a character into the document.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason-Invoke'></a>
### Invoke `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason-Invoke 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion was triggered by a direct invocation of the completion feature using the Edit.ListMember command.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason-InvokeAndCommitIfUnique'></a>
### InvokeAndCommitIfUnique `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason-InvokeAndCommitIfUnique 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion was triggered with a request to commit if a single item would be selected using the Edit.CompleteWord command.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason-Snippets'></a>
### Snippets `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTriggerReason-Snippets 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion was triggered for snippets only.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel'></a>
## FilteredCompletionModel [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

This class, returned from [IAsyncCompletionItemManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager'), contains completion items to display in the UI, recommended item to display, selection mode and available filters.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight},System-Int32-'></a>
### #ctor(items,selectedItemIndex) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight},System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [FilteredCompletionModel](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.FilteredCompletionModel') without completion filters.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight}') | Items to display in the completion UI. |
| selectedItemIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Recommended item index to select. |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight},System-Int32,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState}-'></a>
### #ctor(items,selectedItemIndex,filters) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight},System-Int32,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [FilteredCompletionModel](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.FilteredCompletionModel') with completion filters.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight}') | Items to display in the completion UI. |
| selectedItemIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Recommended item index to select. |
| filters | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState}') | Completion filters with their availability and selection state. |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight},System-Int32,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState},Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelection,System-Boolean,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-'></a>
### #ctor(items,selectedItemIndex,filters,selectionMode,uniqueItem) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemWithHighlight},System-Int32,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterWithState},Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelection,System-Boolean,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [FilteredCompletionModel](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.FilteredCompletionModel') with completion filters, indication regarding selection mode and the unique item

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemWithHighlight}') | Items to display in the completion UI. |
| selectedItemIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Recommended item index to select. |
| filters | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterWithState}') | Completion filters with their availability and selection state. |
| selectionMode | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemSelection](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItemSelection 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItemSelection') | Allows [IAsyncCompletionItemManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager') to influence the selection mode. |
| uniqueItem | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Provides [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem') to commit using "commit if unique" command despite displaying more than one item. |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-CenterSelection'></a>
### CenterSelection `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-CenterSelection 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether selected item should be displayed in the center of the list. Usually, this is true

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-Filters'></a>
### Filters `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-Filters 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Completion filters with their availability and selection state.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-Items'></a>
### Items `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-Items 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Items to display in the completion UI.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-SelectedItemIndex'></a>
### SelectedItemIndex `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-SelectedItemIndex 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Recommended item index to select. Presence of a suggestion mode item may override

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-SelectionMode'></a>
### SelectionMode `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-SelectionMode 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Controls the selection mode of the selected item.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-UniqueItem'></a>
### UniqueItem `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-FilteredCompletionModel-UniqueItem 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Optionally, provides an item that should be committed using the "commit if unique" command.


<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionBroker'></a>
## IAsyncCompletionBroker [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionBroker 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

Represents a class that manages the completion feature. The editor uses this class to trigger completion and obtain instance of [IAsyncCompletionSession](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession') which contains methods and events relevant to the active completion session.

##### Example

[Import] IAsyncCompletionBroker CompletionBroker { get; set; }

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionBroker-GetSession-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### GetSession(textView) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionBroker-GetSession-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns [IAsyncCompletionSession](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession') if active or null if not

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| textView | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionBroker-IsCompletionActive-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### IsCompletionActive(textView) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionBroker-IsCompletionActive-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns whether completion is active in given view

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| textView | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionBroker-IsCompletionSupported-Microsoft-VisualStudio-Utilities-IContentType-'></a>
### IsCompletionSupported(textView) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionBroker-IsCompletionSupported-Microsoft-VisualStudio-Utilities-IContentType- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns whether there are any completion item sources available for the top buffer in the provided view.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| textView | [Microsoft.VisualStudio.Utilities.IContentType](#T-Microsoft-VisualStudio-Utilities-IContentType 'Microsoft.VisualStudio.Utilities.IContentType') | View to check for available completion source exports |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionBroker-TriggerCompletion-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-SnapshotPoint,System-Char-'></a>
### TriggerCompletion(textView,triggerLocation,typeChar) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionBroker-TriggerCompletion-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-SnapshotPoint,System-Char- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Activates completion and returns [IAsyncCompletionSession](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession'). If completion was already active, returns the existing session without changing it. Must be invoked on UI thread.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| textView | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |
| triggerLocation | [Microsoft.VisualStudio.Text.SnapshotPoint](#T-Microsoft-VisualStudio-Text-SnapshotPoint 'Microsoft.VisualStudio.Text.SnapshotPoint') | Location of completion on the view's top buffer. Used to pick relevant [IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource')s and [IAsyncCompletionItemManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager') |
| typeChar | [System.Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') | Character that triggered completion, or default |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager'></a>
## IAsyncCompletionCommitManager [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

Represents a class that provides means to commit [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem')s and other information relevant to the completion feature at a specific [SnapshotPoint](#T-Microsoft-VisualStudio-Text-SnapshotPoint 'Microsoft.VisualStudio.Text.SnapshotPoint').

##### Remarks

Instances of this class should be created by [IAsyncCompletionCommitManagerProvider](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManagerProvider 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionCommitManagerProvider'), which is a MEF part.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager-PotentialCommitCharacters'></a>
### PotentialCommitCharacters `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager-PotentialCommitCharacters 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns characters that may commit completion. When completion is active and a text edit matches one of these characters, [ShouldCommitCompletion](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager-ShouldCommitCompletion-System-Char,Microsoft-VisualStudio-Text-SnapshotPoint- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionCommitManager.ShouldCommitCompletion(System.Char,Microsoft.VisualStudio.Text.SnapshotPoint)') is called to verify that the character is indeed a commit character at a given location. Called on UI thread.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager-ShouldCommitCompletion-System-Char,Microsoft-VisualStudio-Text-SnapshotPoint-'></a>
### ShouldCommitCompletion(typeChar,location) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager-ShouldCommitCompletion-System-Char,Microsoft-VisualStudio-Text-SnapshotPoint- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns whether this character is a commit character in a given location. If every character returned by [PotentialCommitCharacters](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager-PotentialCommitCharacters 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionCommitManager.PotentialCommitCharacters') should always commit the active completion session, return true. Called on UI thread.

##### Returns

True if this character should commit the active session.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| typeChar | [System.Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') | Character typed by the user |
| location | [Microsoft.VisualStudio.Text.SnapshotPoint](#T-Microsoft-VisualStudio-Text-SnapshotPoint 'Microsoft.VisualStudio.Text.SnapshotPoint') | Location in the snapshot of the view's topmost buffer. The character is not inserted into this snapshot. |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager-TryCommit-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-ITextBuffer,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem,Microsoft-VisualStudio-Text-ITrackingSpan,System-Char,System-Threading-CancellationToken-'></a>
### TryCommit(view,buffer,item,applicableSpan,typedChar,token) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager-TryCommit-Microsoft-VisualStudio-Text-Editor-ITextView,Microsoft-VisualStudio-Text-ITextBuffer,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem,Microsoft-VisualStudio-Text-ITrackingSpan,System-Char,System-Threading-CancellationToken- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Requests commit of specified [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem'). Called on UI thread.

##### Returns

Instruction for the editor how to proceed after invoking this method

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| view | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | View that hosts completion and relevant buffers |
| buffer | [Microsoft.VisualStudio.Text.ITextBuffer](#T-Microsoft-VisualStudio-Text-ITextBuffer 'Microsoft.VisualStudio.Text.ITextBuffer') | Reference to the buffer with matching content type to perform text edits etc. |
| item | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem') | Which completion item is to be applied |
| applicableSpan | [Microsoft.VisualStudio.Text.ITrackingSpan](#T-Microsoft-VisualStudio-Text-ITrackingSpan 'Microsoft.VisualStudio.Text.ITrackingSpan') | Span augmented by completion, on the view's top buffer |
| typedChar | [System.Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') | Text change associated with this commit |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation token |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManagerProvider'></a>
## IAsyncCompletionCommitManagerProvider [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManagerProvider 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

Provides instances of [IAsyncCompletionItemManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager') which filters and sorts available [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem')s given the current state of the editor.

##### Example

[Export(typeof(IAsyncCompletionCommitManagerProvider))] [Name(nameof(MyCompletionCommitManagerProvider))] [ContentType("text")] [TextViewRoles(PredefinedTextViewRoles.Editable)] [Order(Before = "OtherCompletionCommitManager")] public class MyCompletionCommitManagerProvider : IAsyncCompletionCommitManagerProvider

##### Remarks

This is a MEF component and should be exported with [ContentType] and [Name] attributes and optional [Order] and [TextViewRoles] attributes. An instance of [IAsyncCompletionItemManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager') is selected first by matching ContentType with content type of the view's top buffer, and then by Order. Only one [IAsyncCompletionItemManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager') is used in a given view.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManagerProvider-GetOrCreate-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### GetOrCreate(textView) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManagerProvider-GetOrCreate-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates an instance of [IAsyncCompletionCommitManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionCommitManager') for the specified [ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView').

##### Returns

Instance of [IAsyncCompletionItemManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| textView | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | Text view that will host the completion. Completion acts on buffers of this view. |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager'></a>
## IAsyncCompletionItemManager [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

Represents a class that filters and sorts available [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem')s given the current state of the editor. It also declares which completion filters are available for the returned subset of [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem')s. All methods are called on background thread.

##### Remarks

Instances of this class should be created by [IAsyncCompletionItemManagerProvider](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManagerProvider 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManagerProvider'), which is a MEF part.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager-SortCompletionListAsync-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData,System-Threading-CancellationToken-'></a>
### SortCompletionListAsync(session,data,token) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager-SortCompletionListAsync-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData,System-Threading-CancellationToken- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

This method is first called before completion is about to appear, and then on subsequent typing events and when user toggles completion filters. The result of this method will be used in subsequent invocations of [UpdateCompletionListAsync](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager-UpdateCompletionListAsync-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData,System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager.UpdateCompletionListAsync(Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInstantenousData,System.Threading.CancellationToken)')`session` tracks user user's input tracked with [ApplicableSpan](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-ApplicableSpan 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession.ApplicableSpan'). `data` provides applicable [Snapshot](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-Snapshot 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInstantenousData.Snapshot') and

##### Returns

Instance of [FilteredCompletionModel](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-FilteredCompletionModel 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.FilteredCompletionModel') that contains completion items to render, filters to display and recommended item to select

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| session | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession') | The active [IAsyncCompletionSession](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession'). See [ApplicableSpan](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-ApplicableSpan 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession.ApplicableSpan') and [TextView](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-TextView 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession.TextView') |
| data | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInitialData](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInitialData') | Contains properties applicable at the time this method is invoked. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation token that may interrupt this operation |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager-UpdateCompletionListAsync-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData,System-Threading-CancellationToken-'></a>
### UpdateCompletionListAsync(session,data,token) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager-UpdateCompletionListAsync-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData,System-Threading-CancellationToken- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

This method is first called before completion is about to appear, and then on subsequent typing events and when user toggles completion filters. `session` tracks user user's input tracked with [ApplicableSpan](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-ApplicableSpan 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession.ApplicableSpan'). `data` provides applicable [Snapshot](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-Snapshot 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInstantenousData.Snapshot') and and [SelectedFilters](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-SelectedFilters 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInstantenousData.SelectedFilters')s that indicate user's filter selection.

##### Returns

Instance of [FilteredCompletionModel](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-FilteredCompletionModel 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.FilteredCompletionModel') that contains completion items to render, filters to display and recommended item to select

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| session | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession') | The active [IAsyncCompletionSession](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession'). See [ApplicableSpan](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-ApplicableSpan 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession.ApplicableSpan') and [TextView](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-TextView 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession.TextView') |
| data | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInstantenousData](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInstantenousData') | Contains properties applicable at the time this method is invoked. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation token that may interrupt this operation |


<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManagerProvider'></a>
## IAsyncCompletionItemManagerProvider [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManagerProvider 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

Provides instances of [IAsyncCompletionItemManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager') which filters and sorts available [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem')s given the current state of the editor.

##### Example

[Export(typeof(IAsyncCompletionItemManagerProvider))] [Name(nameof(MyCompletionItemManagerProvider))] [ContentType("text")] [TextViewRoles(PredefinedTextViewRoles.Editable)] [Order(Before = "OtherCompletionItemManager")] public class MyCompletionItemManagerProvider : IAsyncCompletionItemManagerProvider

##### Remarks

This is a MEF component and should be exported with [ContentType] and [Name] attributes and optional [Order] and [TextViewRoles] attributes. An instance of [IAsyncCompletionItemManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager') is selected first by matching ContentType with content type of the view's top buffer, and then by Order. Only one [IAsyncCompletionItemManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager') is used in a given view.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManagerProvider-GetOrCreate-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### GetOrCreate(textView) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManagerProvider-GetOrCreate-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates an instance of [IAsyncCompletionItemManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager') for the specified [ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView').

##### Returns

Instance of [IAsyncCompletionItemManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| textView | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | Text view that will host the completion. Completion acts on buffers of this view. |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession'></a>
## IAsyncCompletionSession [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

Represents a class that tracks completion within a single [ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView'). Constructed and managed by an instance of [IAsyncCompletionBroker](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionBroker 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionBroker')

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-ApplicableSpan'></a>
### ApplicableSpan `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-ApplicableSpan 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets span applicable to this completion session. The span is defined on the session's [TextBuffer](#P-Microsoft-VisualStudio-Text-Editor-ITextView-TextBuffer 'Microsoft.VisualStudio.Text.Editor.ITextView.TextBuffer').

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-IsDismissed'></a>
### IsDismissed `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-IsDismissed 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns whether session is dismissed. When session is dismissed, all work is canceled.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-TextView'></a>
### TextView `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-TextView 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns the [ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') this session is active on.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-Commit-System-Char,System-Threading-CancellationToken-'></a>
### Commit(typedChar,token) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-Commit-System-Char,System-Threading-CancellationToken- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Commits the currently selected [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem'). Must be called on UI thread.

##### Returns

Instruction for the editor how to proceed after invoking this method

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| typedChar | [System.Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') | The text edit which caused this action. May be default(char). |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Token used to cancel this operation |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-CommitIfUnique-System-Threading-CancellationToken-'></a>
### CommitIfUnique(token) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-CommitIfUnique-System-Threading-CancellationToken- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Commits the single [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem') or opens the completion UI. Must be called on UI thread.

##### Returns

Whether the unique item was committed.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Token used to cancel this operation |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-Dismiss'></a>
### Dismiss() `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-Dismiss 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Stops the session and hides associated UI. May be called from any thread.

##### Parameters

This method has no parameters.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-GetBuilderItems-System-Threading-CancellationToken-'></a>
### GetBuilderItems() `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-GetBuilderItems-System-Threading-CancellationToken- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets suggestion items visible in the UI. This is a blocking call. As a side effect, prevents the UI from displaying.

##### Parameters

This method has no parameters.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-GetItems-System-Threading-CancellationToken-'></a>
### GetItems() `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-GetItems-System-Threading-CancellationToken- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets items visible in the UI. This is a blocking call. As a side effect, prevents the UI from displaying.

##### Parameters

This method has no parameters.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-GetSelectedItem-System-Threading-CancellationToken-'></a>
### GetSelectedItem() `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-GetSelectedItem-System-Threading-CancellationToken- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets currently selected item. This is a blocking call. As a side effect, prevents the UI from displaying.

##### Parameters

This method has no parameters.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-OpenOrUpdate-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger,Microsoft-VisualStudio-Text-SnapshotPoint,System-Threading-CancellationToken-'></a>
### OpenOrUpdate(trigger,triggerLocation,token) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-OpenOrUpdate-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger,Microsoft-VisualStudio-Text-SnapshotPoint,System-Threading-CancellationToken- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Request completion to be opened or updated in a given location, the completion items to be filtered and sorted, and the UI updated. Must be called on UI thread. Enqueues work on a worker thread.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| trigger | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTrigger](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTrigger') | What caused completion |
| triggerLocation | [Microsoft.VisualStudio.Text.SnapshotPoint](#T-Microsoft-VisualStudio-Text-SnapshotPoint 'Microsoft.VisualStudio.Text.SnapshotPoint') | Location of the trigger on the subject buffer |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Token used to cancel this and other queued operation. |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-ShouldCommit-System-Char,Microsoft-VisualStudio-Text-SnapshotPoint,System-Threading-CancellationToken-'></a>
### ShouldCommit(typedChar,triggerLocation,token) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession-ShouldCommit-System-Char,Microsoft-VisualStudio-Text-SnapshotPoint,System-Threading-CancellationToken- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns whether given text edit should result in committing this session. Since this method is on a typing hot path, it uses [PotentialCommitCharacters](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager-PotentialCommitCharacters 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionCommitManager.PotentialCommitCharacters') to quickly return if `typedChar` is not a potential commit character. Else, we map `triggerLocation` to subject buffers and query [ShouldCommitCompletion](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionCommitManager-ShouldCommitCompletion-System-Char,Microsoft-VisualStudio-Text-SnapshotPoint- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionCommitManager.ShouldCommitCompletion(System.Char,Microsoft.VisualStudio.Text.SnapshotPoint)'). Must be called on UI thread.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| typedChar | [System.Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') | The text edit which caused this action. May be null. |
| triggerLocation | [Microsoft.VisualStudio.Text.SnapshotPoint](#T-Microsoft-VisualStudio-Text-SnapshotPoint 'Microsoft.VisualStudio.Text.SnapshotPoint') | Location on the view's top buffer |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Token used to cancel this operation |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource'></a>
## IAsyncCompletionSource [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

Represents a class that provides [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem')s and other information relevant to the completion feature at a specific [SnapshotPoint](#T-Microsoft-VisualStudio-Text-SnapshotPoint 'Microsoft.VisualStudio.Text.SnapshotPoint').

##### Remarks

Instances of this class should be created by [IAsyncCompletionSourceProvider](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSourceProvider 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSourceProvider'), which is a MEF part.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource-GetCompletionContextAsync-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger,Microsoft-VisualStudio-Text-SnapshotPoint,Microsoft-VisualStudio-Text-SnapshotSpan,System-Threading-CancellationToken-'></a>
### GetCompletionContextAsync(trigger,triggerLocation,applicableSpan) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource-GetCompletionContextAsync-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger,Microsoft-VisualStudio-Text-SnapshotPoint,Microsoft-VisualStudio-Text-SnapshotSpan,System-Threading-CancellationToken- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Called once per completion session to fetch the set of all completion items available at a given location. Called on a background thread.

##### Returns

A struct that holds completion items and applicable span

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| trigger | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTrigger](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTrigger') | What caused the completion |
| triggerLocation | [Microsoft.VisualStudio.Text.SnapshotPoint](#T-Microsoft-VisualStudio-Text-SnapshotPoint 'Microsoft.VisualStudio.Text.SnapshotPoint') | Location where completion was triggered, on the subject buffer that matches this [IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource')'s content type |
| applicableSpan | [Microsoft.VisualStudio.Text.SnapshotSpan](#T-Microsoft-VisualStudio-Text-SnapshotSpan 'Microsoft.VisualStudio.Text.SnapshotSpan') | Location where completion will take place, on the view's top buffer |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource-GetDescriptionAsync-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem,System-Threading-CancellationToken-'></a>
### GetDescriptionAsync(item) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource-GetDescriptionAsync-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem,System-Threading-CancellationToken- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns tooltip associated with provided completion item. The returned object will be rendered by [IViewElementFactoryService](#T-Microsoft-VisualStudio-Text-Adornments-IViewElementFactoryService 'Microsoft.VisualStudio.Text.Adornments.IViewElementFactoryService'). See its documentation for supported types. Called on a background thread, so UIElement may not be returned.

##### Returns

Return type is pending what we agree to describe GUI in cross platform fashion

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem') |  |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource-TryGetApplicableSpan-System-Char,Microsoft-VisualStudio-Text-SnapshotPoint,Microsoft-VisualStudio-Text-SnapshotSpan@-'></a>
### TryGetApplicableSpan(typeChar,triggerLocation,applicableSpan) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource-TryGetApplicableSpan-System-Char,Microsoft-VisualStudio-Text-SnapshotPoint,Microsoft-VisualStudio-Text-SnapshotSpan@- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Provides the span applicable to the prospective session. Called on UI thread and expected to return very quickly, based on syntactic information. This method is called sequentially on available [IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource')s until one of them returns true. Returning false does not exclude this source from participating in completion session. If no [IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource')s return true, there will be no completion session.

##### Returns

Whether completion should use the supplied applicable span.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| typeChar | [System.Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') | Character typed by the user |
| triggerLocation | [Microsoft.VisualStudio.Text.SnapshotPoint](#T-Microsoft-VisualStudio-Text-SnapshotPoint 'Microsoft.VisualStudio.Text.SnapshotPoint') | Location on the subject buffer that matches this [IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource')'s content type |
| applicableSpan | [Microsoft.VisualStudio.Text.SnapshotSpan@](#T-Microsoft-VisualStudio-Text-SnapshotSpan@ 'Microsoft.VisualStudio.Text.SnapshotSpan@') | Applicable span for the prospective completion session. You may set it to default(SnapshotSpan) if returning false. |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSourceProvider'></a>
## IAsyncCompletionSourceProvider [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSourceProvider 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

Provides instances of [IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource') which filters and sorts available [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem')s given the current state of the editor.

##### Example

[Export(typeof(IAsyncCompletionSourceProvider))] [Name(nameof(MyCompletionSource))] [ContentType("text")] [TextViewRoles(PredefinedTextViewRoles.Editable)] public class MyCompletionSource : IAsyncCompletionSource

##### Remarks

This is a MEF component and should be exported with [ContentType] and [Name] attributes and optional [TextViewRoles] attribute. Completion feature will request data from all exported [IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource')s whose ContentType matches content type of any buffer in the completion's trigger location.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSourceProvider-GetOrCreate-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### GetOrCreate(textView) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSourceProvider-GetOrCreate-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates an instance of [IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource') for the specified [ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView'). Called on the UI thread.

##### Returns

Instance of [IAsyncCompletionSource](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSource 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSource')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| textView | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | Text view that will host the completion. Completion acts on buffers of this view. |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenter'></a>
## ICompletionPresenter [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenter 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

Represents a class that manages user interface for the completion feature. All methods are called on UI thread.

##### Remarks

Instances of this class should be created by [ICompletionPresenterProvider](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenterProvider 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.ICompletionPresenterProvider'), which is a MEF part.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenter-Close'></a>
### Close() `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenter-Close 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Hides the completion UI

##### Parameters

This method has no parameters.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenter-Open-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-'></a>
### Open(presentation) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenter-Open-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Opens the UI and displays provided data

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| presentation | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionPresentationViewModel](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionPresentationViewModel') |  |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenter-Update-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel-'></a>
### Update(presentation) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenter-Update-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Displays provided data on the UI

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| presentation | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionPresentationViewModel](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionPresentationViewModel 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionPresentationViewModel') |  |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenterProvider'></a>
## ICompletionPresenterProvider [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenterProvider 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

Represents a class that produces instances of [ICompletionPresenter](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.ICompletionPresenter')

##### Example

[Export(typeof(ICompletionPresenterProvider))] [Name(nameof(MyCompletionPresenterProvider))] [ContentType("any")] [TextViewRoles(PredefinedTextViewRoles.Editable)] [Order(Before = KnownCompletionNames.DefaultCompletionPresenter)] public class MyCompletionPresenterProvider : ICompletionPresenterProvider

##### Remarks

This is a MEF component and should be exported with [ContentType] and [Name] attributes and optional [Order] attribute. An instance of [ICompletionPresenterProvider](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenterProvider 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.ICompletionPresenterProvider') is selected first by matching ContentType with content type of the view's top buffer, and then by Order. Only one [ICompletionPresenterProvider](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenterProvider 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.ICompletionPresenterProvider') is used in a given view.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenterProvider-ResultsPerPage'></a>
### ResultsPerPage `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenterProvider-ResultsPerPage 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Declares size of the jump when user presses PageUp and PageDown keys.

##### Remarks

This value needs to be known before the UI is created, hence it is defined on this class instead of [ICompletionPresenter](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.ICompletionPresenter'). Note that [ICompletionPresenter](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.ICompletionPresenter') is just a view that doesn't participate in keyboard scrolling

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenterProvider-GetOrCreate-Microsoft-VisualStudio-Text-Editor-ITextView-'></a>
### GetOrCreate(textView) `method` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenterProvider-GetOrCreate-Microsoft-VisualStudio-Text-Editor-ITextView- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns instance of [ICompletionPresenter](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.ICompletionPresenter') that will host completion for given [ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView')

##### Returns

Instance of [ICompletionPresenter](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenter 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.ICompletionPresenter')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| textView | [Microsoft.VisualStudio.Text.Editor.ITextView](#T-Microsoft-VisualStudio-Text-Editor-ITextView 'Microsoft.VisualStudio.Text.Editor.ITextView') | Text view that will host the completion. Completion acts on buffers of this view. |

##### Remarks

It is encouraged to reuse the UI over creating new UI each time this method is called.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-InitialSelectionOption'></a>
## InitialSelectionOption [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-InitialSelectionOption 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-InitialSelectionOption-NoSelection'></a>
### NoSelection `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-InitialSelectionOption-NoSelection 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

There is no selected item. Completion UI will initially not appear. Pressing Tab will dismiss the invisible session. This option is used only in narrow corner cases.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-InitialSelectionOption-RegularSelection'></a>
### RegularSelection `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-InitialSelectionOption-RegularSelection 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Item is selected. It will be committed by pressing a commit character, e.g. a token delimeter, Tab, Enter and mouse click.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-InitialSelectionOption-SoftSelection'></a>
### SoftSelection `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-InitialSelectionOption-SoftSelection 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Item is soft selected. It will be committed only by pressing Tab or clicking the item.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-PredefinedCompletionNames'></a>
## PredefinedCompletionNames [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-PredefinedCompletionNames 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

Provides names used by the Async Completion feature.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-PredefinedCompletionNames-CompletionCommandHandlers'></a>
### CompletionCommandHandlers `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-PredefinedCompletionNames-CompletionCommandHandlers 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Name of the completion's [ICommandHandler](#T-Microsoft-VisualStudio-Commanding-ICommandHandler 'Microsoft.VisualStudio.Commanding.ICommandHandler'). Use to order your MEF part.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-PredefinedCompletionNames-DefaultCompletionItemManager'></a>
### DefaultCompletionItemManager `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-PredefinedCompletionNames-DefaultCompletionItemManager 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Name of the default [IAsyncCompletionItemManagerProvider](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManagerProvider 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManagerProvider'). Use to order your MEF part.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-PredefinedCompletionNames-DefaultCompletionPresenter'></a>
### DefaultCompletionPresenter `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-PredefinedCompletionNames-DefaultCompletionPresenter 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Name of the default [ICompletionPresenterProvider](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-ICompletionPresenterProvider 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.ICompletionPresenterProvider'). Use to order your MEF part.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-PredefinedCompletionNames-SuggestionModeInCompletionOptionName'></a>
### SuggestionModeInCompletionOptionName `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-PredefinedCompletionNames-SuggestionModeInCompletionOptionName 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Name of the editor option that stores user's preference for the completion mode.

<a name='F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-PredefinedCompletionNames-SuggestionModeInDebuggerCompletionOptionName'></a>
### SuggestionModeInDebuggerCompletionOptionName `constants` [#](#F-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-PredefinedCompletionNames-SuggestionModeInDebuggerCompletionOptionName 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Name of the editor option that stores user's preference for the completion mode during debugging.

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data

##### Summary

Contains data of [IAsyncCompletionSession](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession') valid at a specific, instantenous moment pertinent to current computation. This data is passed to [IAsyncCompletionItemManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager') to initially sort the list prior to filtering and selecting.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-CompletionItem},Microsoft-VisualStudio-Text-ITextSnapshot,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-InitialTrigger-'></a>
### #ctor(initialList,snapshot,initialTrigger) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-CompletionItem},Microsoft-VisualStudio-Text-ITextSnapshot,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-InitialTrigger- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [SessionInitialData](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInitialData')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| initialList | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.CompletionItem}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.CompletionItem}') | Set of [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.CompletionItem')s to sort |
| snapshot | [Microsoft.VisualStudio.Text.ITextSnapshot](#T-Microsoft-VisualStudio-Text-ITextSnapshot 'Microsoft.VisualStudio.Text.ITextSnapshot') | The [ITextSnapshot](#T-Microsoft-VisualStudio-Text-ITextSnapshot 'Microsoft.VisualStudio.Text.ITextSnapshot') applicable for this computation. The snapshot comes from the view's top buffer |
| initialTrigger | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.InitialTrigger](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-InitialTrigger 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.InitialTrigger') | The [InitialTrigger](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData-InitialTrigger 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInitialData.InitialTrigger') that started this completion session |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData-InitialList'></a>
### InitialList `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData-InitialList 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set of [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.CompletionItem')s to sort.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData-InitialTrigger'></a>
### InitialTrigger `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData-InitialTrigger 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The [InitialTrigger](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData-InitialTrigger 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInitialData.InitialTrigger') that started this completion session.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData-Snapshot'></a>
### Snapshot `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData-Snapshot 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The [ITextSnapshot](#T-Microsoft-VisualStudio-Text-ITextSnapshot 'Microsoft.VisualStudio.Text.ITextSnapshot') applicable for this computation. The snapshot comes from the view's top buffer.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData'></a>
## SessionInstantenousData [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data

##### Summary

Contains data of [IAsyncCompletionSession](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession') valid at a specific, instantenous moment pertinent to current computation. This data is passed to [IAsyncCompletionItemManager](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager') to filter the list and select appropriate item.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-CompletionItem},Microsoft-VisualStudio-Text-ITextSnapshot,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-InitialTrigger,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-UpdateTrigger,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-CompletionFilterWithState},System-Boolean,System-Boolean-'></a>
### #ctor(initialSortedList,snapshot,initialTrigger,updateTrigger,selectedFilters,isSoftSelected,isUnavailable) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-#ctor-System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-CompletionItem},Microsoft-VisualStudio-Text-ITextSnapshot,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-InitialTrigger,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-UpdateTrigger,System-Collections-Immutable-ImmutableArray{Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-CompletionFilterWithState},System-Boolean,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructs [SessionInstantenousData](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInstantenousData')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| initialSortedList | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.CompletionItem}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.CompletionItem}') | Set of [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.CompletionItem')s to filter and sort, originally returned from [SortCompletionListAsync](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager-SortCompletionListAsync-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData,System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager.SortCompletionListAsync(Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInitialData,System.Threading.CancellationToken)') |
| snapshot | [Microsoft.VisualStudio.Text.ITextSnapshot](#T-Microsoft-VisualStudio-Text-ITextSnapshot 'Microsoft.VisualStudio.Text.ITextSnapshot') | The [ITextSnapshot](#T-Microsoft-VisualStudio-Text-ITextSnapshot 'Microsoft.VisualStudio.Text.ITextSnapshot') applicable for this computation. The snapshot comes from the view's top buffer |
| initialTrigger | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.InitialTrigger](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-InitialTrigger 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.InitialTrigger') | The [InitialTrigger](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-InitialTrigger 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInstantenousData.InitialTrigger') that started this completion session |
| updateTrigger | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.UpdateTrigger](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-UpdateTrigger 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.UpdateTrigger') | The [UpdateTrigger](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-UpdateTrigger 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInstantenousData.UpdateTrigger') for this update |
| selectedFilters | [System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.CompletionFilterWithState}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Immutable.ImmutableArray 'System.Collections.Immutable.ImmutableArray{Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.CompletionFilterWithState}') | Filters, their availability and selection state |
| isSoftSelected | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Inidicates whether the session is using soft selection |
| isUnavailable | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Inidicates whether completion is in special mode where it is invisible |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-InitialSortedList'></a>
### InitialSortedList `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-InitialSortedList 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Set of [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.CompletionItem')s to filter and sort, originally returned from [SortCompletionListAsync](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionItemManager-SortCompletionListAsync-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-IAsyncCompletionSession,Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInitialData,System-Threading-CancellationToken- 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionItemManager.SortCompletionListAsync(Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.IAsyncCompletionSession,Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInitialData,System.Threading.CancellationToken)').

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-InitialTrigger'></a>
### InitialTrigger `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-InitialTrigger 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The [InitialTrigger](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-InitialTrigger 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInstantenousData.InitialTrigger') that started this completion session.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-IsSoftSelected'></a>
### IsSoftSelected `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-IsSoftSelected 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Inidicates whether the session is using soft selection

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-IsUnavailable'></a>
### IsUnavailable `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-IsUnavailable 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Inidicates whether completion is in special mode where it is invisible.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-SelectedFilters'></a>
### SelectedFilters `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-SelectedFilters 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Filters, their availability and selection state.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-Snapshot'></a>
### Snapshot `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-Snapshot 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The [ITextSnapshot](#T-Microsoft-VisualStudio-Text-ITextSnapshot 'Microsoft.VisualStudio.Text.ITextSnapshot') applicable for this computation. The snapshot comes from the view's top buffer.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-UpdateTrigger'></a>
### UpdateTrigger `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-UpdateTrigger 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The [UpdateTrigger](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-Data-SessionInstantenousData-UpdateTrigger 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.Data.SessionInstantenousData.UpdateTrigger') for this update.

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-SuggestionItemOptions'></a>
## SuggestionItemOptions [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-SuggestionItemOptions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

Instructs the editor if and how to display the suggestion mode completion. Suggestion mode displays a single [CompletionItem](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem') whose [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.DisplayText') and [InsertText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-InsertText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.InsertText') is equal to text typed by the user so far. This class specifies the tooltip to use for this item, and [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.DisplayText') when user has not typed anything.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-SuggestionItemOptions-#ctor-System-String,System-String-'></a>
### #ctor(displayTextWhenEmpty,toolTipText) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-SuggestionItemOptions-#ctor-System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates instance of SuggestionModeOptions with specified text. Provide this instance to [CompletionContext](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionContext 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionContext') to activate suggestion mode.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| displayTextWhenEmpty | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | [DisplayText](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionItem-DisplayText 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionItem.DisplayText') for the suggestion item when user has not typed anything |
| toolTipText | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Tooltip for the suggestion item |

<a name='T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-UpdateTrigger'></a>
## UpdateTrigger [#](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-UpdateTrigger 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion

##### Summary

What triggered updating of completion.

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-UpdateTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterReason,System-Char-'></a>
### #ctor(reason,character) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-UpdateTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterReason,System-Char- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a [UpdateTrigger](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-UpdateTrigger 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.UpdateTrigger') associated with a text edit

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reason | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterReason](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterReason 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterReason') | The kind of action that triggered completion to update |
| character | [System.Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') | Character that triggered the update |

<a name='M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-UpdateTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterReason-'></a>
### #ctor(reason) `constructor` [#](#M-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-UpdateTrigger-#ctor-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterReason- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a [CompletionTrigger](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionTrigger 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionTrigger') not associated with a text edit

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reason | [Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterReason](#T-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-CompletionFilterReason 'Microsoft.VisualStudio.Language.Intellisense.AsyncCompletion.CompletionFilterReason') | The kind of action that triggered completion to update |

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-UpdateTrigger-Character'></a>
### Character `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-UpdateTrigger-Character 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The text edit associated with the triggering action.

<a name='P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-UpdateTrigger-Reason'></a>
### Reason `property` [#](#P-Microsoft-VisualStudio-Language-Intellisense-AsyncCompletion-UpdateTrigger-Reason 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The reason that completion was updated.
