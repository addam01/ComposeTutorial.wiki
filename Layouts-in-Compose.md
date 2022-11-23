### Modifiers
- Modifiers are like the attribute params in your layout or widget XML.
- It is a class with inherited params.
- Example:
```kotlin
Column(
        Modifier
            .clickable(onClick = onClick)
            .padding(padding)
            .fillMaxWidth()
    ) {
        Row(verticalAlignment = Alignment.CenterVertically) { /*...*/ }
        Spacer(Modifier.size(padding))
        Card(elevation = 4.dp) { /*...*/ }
    }
```

### Column
- Arrange compose child widgets function in a vertical orientation.
- XML = 
    ```xml
    <LinearLayout android:orientation="vertical">
    ```
- Compose =
```kotlin
@Compose
fun DemoLayout(){
    Column(){
        Text("HI")
        Text("WORLD")
    }
}
```

### Row
- Arrange compose child widget in a horizontal orientation.
- XML = 
```xml
<LinearLayout android:orientation = "horizontal">
```

- Compose =
```kotlin
@Compose
fun DemoLayout(){
    Row(){
        Text("HI")
        Text("WORLD")
    }
}
```

### Box
- Put elements or widgets atop of each other
- XML = 
```xml
<FrameLayout/>
```

- Compose = 
```kotlin
@Composable
fun ArtistAvatar(artist: Artist) {
    Box {
        Image(/*...*/)
        Icon(/*...*/)
    }
}
```

### Constraint layout
- Similar to Constraint layout in XML.
- Add these into your `build.gradle` `implementation "androidx.constraintlayout:constraintlayout-compose:1.0.1"`
- You will need to declare a `createRefs()` for all your child widgets.
- And then link them to each other via `linkTo()`
- Example of a composable using top is a Button, and below is a Text

```kotlin
@Composable
fun ConstraintLayoutContent() {
    ConstraintLayout {
        // Create references for the composables to constrain
        val (button, text) = createRefs()

        Button(
            onClick = { /* Do something */ },
            // Assign reference "button" to the Button composable
            // and constrain it to the top of the ConstraintLayout
            modifier = Modifier.constrainAs(button) {
                top.linkTo(parent.top, margin = 16.dp)
            }
        ) {
            Text("Button")
        }

        // Assign reference "text" to the Text composable
        // and constrain it to the bottom of the Button composable
        Text("Text", Modifier.constrainAs(text) {
            top.linkTo(button.bottom, margin = 16.dp)
        })
    }
}
```

- Output is like
`Button`

`Text`

- Reference
[Constraint Layout](https://developer.android.com/jetpack/compose/layouts/constraintlayout)