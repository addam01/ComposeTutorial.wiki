### Compose in XML
- Just need to add androidx.compose.ui.platform.ComposeView tag in XML with ID, and reference it in the DataBinding variable to setContent of the compose function
- XML 
```xml
<androidx.compose.ui.platform.ComposeView 
        android:id = "@+id/composeView”
/>
```
- Code

```kotlin
    val binding = DatabindingUtil.setContent().apply{
        composeView.setContent {
    // You're in Compose!
    MaterialTheme{
        PlantDetailDescription()
    }
}}
```

### Views in Compose Code
- Some text are HTML, compose doesn’t support HTML yet on the go but by using view binding via AndroidView from the androidx.compose.ui:ui-viewbinding. We can handle a HTML code into the compose text.
- Example in a compose:

```kotlin
@Composable
fun ShowHtmlText(){
    // Remembers the HTML formatted description. Re-executes on a new description
    val htmlDescription = remember(description){
        HtmlCompat.fromHtml(description, HtmlCompat.FROM_HTML_MODE_COMPACT)
    }

    // AndroidView is a generic composable widget container factory
    // Displays the TextView on the screen and updates with the HTML description when inflated
    // Updates to htmlDescription will make AndroidView recompose and update the text
    AndroidView(
        factory = { context ->
            TextView(context).apply {
                movementMethod = LinkMovementMethod.getInstance()
            }
        },
        update = {
            it.text = htmlDescription
        }
    )
}
```

### View Composition Strategy
- This applies when you are mixing XML with Compose via `androidx.compose.ui.platform.ComposeView`
- Compose disposes of the Composition whenever the ComposeView becomes detached from a window. 
- This is undesirable when ComposeView is used in fragments.
- You will want to keep the compose in accordance to the parent Activity lifecycle. So that if the Activity is `onPause`, the compose doesn’t need to recompose again upon `onResume` which resets the states in it.
- Example in by using the XML at the top:

```kotlin
    val binding = DatabindingUtil.setContent().apply{
        //The compose view is dispose when detached from active UI
        setViewCompositionStrategy(ViewCompositionStrategy.DisposeOnDetachedFromWindow)

        composeView.setContent {
    // You're in Compose!
    MaterialTheme{
        PlantDetailDescription()
    }
}}
```
- Refer to [Compose Strategy](https://developer.android.com/reference/kotlin/androidx/compose/ui/platform/ViewCompositionStrategy) for more strategy usage.