# SearchResultsExample

A Swift and UIKit sample that shows how to display feedback over a `UISearchController` while someone types. The eleventh character triggers an orange overlay. Delete it and the results view returns.

## Try it in the simulator

1. Open `SearchResultsExample.xcodeproj` in Xcode on a Mac.
2. Select the **SearchResultsExample** scheme and an iPhone simulator running iOS 15.4 or later. Press **⌘R**.
3. Tap the search bar on the **List** screen and try the following sequence.

| Action | Character count | Expected view |
| --- | ---: | --- |
| Type `0123456789` | 10 | `SEARCH RESULTS CONTROLLER` |
| Add `a` | 11 | Orange `FEEDBACK VIEW` |
| Press backspace | 10 | `SEARCH RESULTS CONTROLLER` |

The initial list loads Pokémon names from PokéAPI over the network. The search screen uses a placeholder so you can focus on the view transition. Typing checks the text length locally and leaves the list unfiltered.

## Follow a keystroke

- [ListViewController.swift](SearchResultsExample/Scenes/List/ListViewController.swift) receives `updateSearchResults(for:)` and compares the text count with the limit in [ListViewModel.swift](SearchResultsExample/Scenes/List/ListViewModel.swift).
- [ListSearchController.swift](SearchResultsExample/Scenes/List/ListSearchController.swift) creates the feedback view once, pins it to the safe area and toggles its visibility.
- [ListFeedbackView.swift](SearchResultsExample/Scenes/List/ListFeedbackView.swift) draws the orange overlay. [ListSearchResultsController.swift](SearchResultsExample/Scenes/List/ListSearchResultsController.swift) owns the results view underneath.

To experiment, change `maximumTextLength` in `ListViewModel.swift` to `3`. Run again and type `abc`, then `d`. The fourth character should now trigger the overlay.
