# Lists, trees and speed search

Jewel lists and trees implement IDE keyboard navigation, range selection, and selection
changes after filtering. Use these components when you need those behaviours in place
of a plain `LazyColumn`.

## Selectable lists

Choose the list component for your selection model:

```kotlin
import androidx.compose.runtime.Composable
import org.jetbrains.jewel.foundation.lazy.MultiSelectionLazyColumn
import org.jetbrains.jewel.foundation.lazy.SingleSelectionLazyColumn
import org.jetbrains.jewel.foundation.lazy.rememberSingleSelectionLazyListState

@Composable
fun Files(paths: List<String>) {
    SingleSelectionLazyColumn(state = rememberSingleSelectionLazyListState()) {
        // items go here
    }
}
```

Import `SingleSelectionLazyColumn` or `MultiSelectionLazyColumn` from
`org.jetbrains.jewel.foundation.lazy`. Create state with the matching
`rememberSingleSelectionLazyListState()` or `rememberMultiSelectionLazyListState()`.

**Shift**, **Ctrl** and **Cmd** do not change what a right-click selects. Right-clicking a
selected item keeps the current selection. Right-clicking an item that is not selected
selects only that item.

`SelectableLazyColumn` is deprecated. Replace it with the component matching the required
single-selection or multi-selection model.

## Trees

For themed trees, use `LazyTree` from `org.jetbrains.jewel.ui.component`. The ambient
theme supplies its colours and metrics.

To supply every colour and padding value, use `BasicLazyTree` from the foundation module.
This underlying component supplies behaviour without theme styling.

Across Jewel, `foundation` provides behaviour with little styling. The `ui` module builds
themed components on that behaviour.

## Speed search

To add type-to-find, put a `SpeedSearchableLazyColumn` or `SpeedSearchableTree` inside
`SpeedSearchArea`. Both components are in `org.jetbrains.jewel.ui.component.search` and
are annotated experimental. Typing opens a small search field and highlights matching text
in the content.

```kotlin
import org.jetbrains.jewel.ui.component.SpeedSearchArea

SpeedSearchArea {
    // SpeedSearchableLazyColumn or SpeedSearchableTree goes here
}
```

The search field hides on focus loss when `dismissOnLoseFocus` is `true`, its default.
`SpeedSearchArea` is annotated experimental, so its signature can change.

### Where selection goes when the filter moves

If filtering hides the selected item, an existing selection anchor selects its closest
visible match. Without an anchor, selection scans forward. It chooses the topmost visible
match, then the first match below the viewport. If neither exists, selection wraps to the
first match from the top of the list.

This selection rule preserves position during filtering, matching IDE behaviour.

## Scrollbars

`VerticallyScrollableContainer` and `HorizontallyScrollableContainer` add a themed
scrollbar to content. Each container has two overloads.

For content that does not scroll itself, use the overload that takes a `ScrollState`. The
container scrolls the content. The state defaults to `rememberScrollState()`.

```kotlin
import org.jetbrains.jewel.ui.component.VerticallyScrollableContainer

VerticallyScrollableContainer {
    // content
}
```

For content that scrolls itself, such as a `LazyColumn`, pass the content's state as the
first argument. The container draws the scrollbar and leaves scrolling to the content.

```kotlin
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.rememberLazyListState
import org.jetbrains.jewel.ui.component.VerticallyScrollableContainer

val listState = rememberLazyListState()

VerticallyScrollableContainer(listState) {
    LazyColumn(state = listState) {
        // items
    }
}
```

The default scrollbar supports `ScrollState`, `LazyListState`, `LazyGridState` and
`TextFieldScrollState`. For any
other state, or when the scrollable content differs from the container's own content, pass
a `ScrollbarAdapter` as `adapter`. The adapter controls the thumb size and position.

### Content that scrolls on both axes

`Scrollable2DContainer` adds themed vertical and horizontal scrollbars to content that
scrolls on both axes at the same time. Import it from
`org.jetbrains.jewel.ui.component`. It is annotated experimental.

Give the container a finite size on both axes. Nesting it inside another scrollable
layout often leaves one axis unbounded, which the container does not support.

For content that does not scroll itself, use the overload that takes a `Scroll2DState`.
The container scrolls the content. The state defaults to `rememberScroll2DState()`, from
`org.jetbrains.jewel.foundation.scroll`.

```kotlin
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import org.jetbrains.jewel.foundation.ExperimentalJewelApi
import org.jetbrains.jewel.ui.component.Scrollable2DContainer

@OptIn(ExperimentalJewelApi::class)
@Composable
fun Grid() {
    Scrollable2DContainer(modifier = Modifier.fillMaxWidth().height(200.dp)) {
        // content larger than the container on both axes
    }
}
```

Do not apply a scroll modifier to that content. The container owns the scroll.

To jump or animate to a position, call `scrollTo()` or `animateScrollTo()` on the
`Scroll2DState`. `value` is the current position in pixels. It increases when the content
scrolls forward: down, and toward the end edge. In a right-to-left layout, the content
starts at the right edge, and a `value` of zero still means the start edge is visible.

This container does not scroll a focused child into view, and it does not handle the
**Page Up** and **Page Down** keys.

For content that scrolls itself, such as a lazy 2D layout, use the overload that takes a
horizontal and a vertical `ScrollableState` as the first two arguments. The container
draws the scrollbars and leaves scrolling to the content. When a default adapter is not
enough, pass `horizontalAdapter` or `verticalAdapter`. The axis views
`horizontalScrollableState` and `verticalScrollableState` on a `Scroll2DState` work with
the default adapter.

When both scrollbars show, the corner between them stays empty. To keep content clear of
overlay scrollbars, give it padding of `scrollbarContentSafePadding()` on the end and
bottom.

To scroll on both axes without the container, apply `Modifier.scroll2D()` from
`org.jetbrains.jewel.foundation.scroll`, and pass a `Scroll2DState`. The same finite-size
rule applies. `enabled` defaults to `true`. A scroll through the state still works when
`enabled` is `false`.

To add a scrollbar to a layout without wrapping it in a container, use
`Modifier.scrollIndicator()`. The modifier draws the scrollbar over the layout it
modifies, and handles thumb drags and track clicks. Pass the same state that scrolls the
layout:

```kotlin
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.rememberLazyListState
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import org.jetbrains.jewel.foundation.ExperimentalJewelApi
import org.jetbrains.jewel.ui.component.scrollIndicator

@OptIn(ExperimentalJewelApi::class)
@Composable
fun Results() {
    val listState = rememberLazyListState()

    LazyColumn(state = listState, modifier = Modifier.scrollIndicator(listState)) {
        // items
    }
}
```

On macOS with always-visible scrollbars, the indicator takes its own space beside the
content. In all other cases, the indicator draws over the content. To keep text and
controls clear of the indicator, give them padding of `scrollbarContentSafePadding()` on
that side. For a horizontal indicator, pass `orientation = Orientation.Horizontal`, from
`androidx.compose.foundation.gestures`. `Modifier.scrollIndicator()` is annotated
experimental.

`ScrollbarVisibility` supports `AlwaysVisible` and `WhenScrolling`. On macOS, Jewel
follows **System Settings → Appearance → Show scroll bars**. Always-visible scrollbars
occupy space beside content. When-scrolling scrollbars overlay the content. Styles control
track thickness, expansion animation, and linger duration. `expandDelay` and
`collapseDelay` set how long the track waits before it expands on hover and collapses
after the pointer leaves. Both default to no delay.

## See also

- [Theming](theming.md) — styling the components above
- [Components](components.md) — filterable lists, search fields and group headers
