You can create your own theme or modify some of MaterialThemes by creating your own theme via composable.

Colors are defined for both light and dark mode.
    - `lightColors`
    - `darkColors`

Typography are defined into an array of FontFamily, which can be included into a Typography class that has `h1`, `h2`, `h3`, `subtitle1`, `body1` and many more.

Defaults, Material defaults to a `baseline` theme, that is the purple color scheme, Roboto type scale and slightly rounded shapes.

### Surface & Content colors
- Many components accept a pair of `color` and `content colors`.
- Example: 
```kotlin
Surface(
  	color: Color = MaterialTheme.colors.surface,
  	contentColor: Color = contentColorFor(color)
    )
{}
```
- `contentColor` is the colour of the child composables or widgets in it.
- `Surface` is always the main parent of your layout and it will only allowed 1 child compose layout.

### Content Alpha
- When we want to emphasise or deemphasise certain widget or content, implements this via `LocalContentAlpha` for a hierarchy by providing a value for this `CompositionLocalProvider`.
- It more like you want to reduce certain opacity or boldness of a wording so that it is less noticeable compared to the surrounding contents.
- Example:
```kotlin
@Composable
private fun PostMetadata(
    post: Post,
    modifier: Modifier = Modifier
) {
    //This applies a less focused theme on the text view since it is medium
    //So the color will be a little greyed out in contrast with parent
    CompositionLocalProvider(LocalContentAlpha provides ContentAlpha.medium) {
        Text(
            text = text,
            style = MaterialTheme.typography.body2,
            modifier = modifier
        )
    }
}
```

### Dark Theme
- You can check if app is running on dark/light theme via
```kotlin
val isLightTheme = MaterialTheme.colors.isLight
```

-The variable will return true/false, and you can perform a condition to show which theme for your composables.
-Example:
```kotlin
@Composable
private fun NavigationButtons(){
    val context = LocalContext.current
    val isLightTheme = MaterialTheme.colors.isLight
    Column(
        modifier = Modifier.fillMaxWidth()
    ){
        Button(
            onClick = {
                      context.startActivity(Intent(context, LoginActivity::class.java))
            },
            shape = RoundedCornerShape(16.dp),
            modifier = Modifier
                .padding(8.dp)
                .fillMaxWidth()
        ){ 
            //Can add check here also
            if(isLightTheme){
                Text(stringResource(R.string.login_form)) 
            }
            else Text("Dark theme")
        }
    }
```
- If a content has an elevation param, the color will be adjusted accordingly like lighter background adjustment and margin applied to show its elevated.

### Multiple Styles
- You can use the AnnotatedString class to apply markup, adding `SpanStyle` to a range of text.
```kotlin
val text = buildAnnotatedString {
  append("This is some unstyled text\n")
  withStyle(SpanStyle(color = Color.Red)) {
    append("Red text\n")
  }
  withStyle(SpanStyle(fontSize = 24.sp)) {
    append("Large text")
  }
}
```

### Using Styles resource instead of MaterialTheme
Interop Theme
- The `MaterialTheme` overrides the theme in your `Style` resource.
- To reuse your View system Material Design Components (MDC) theme in Compose, you can use `compose-theme-adapter` from `com.google.android.material:compose-theme-adapter`.
- Replace the `MaterialTheme` with `MdcTheme` which will use the styles from `Style.xml`