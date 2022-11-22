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

### Text
- A text widget
- XML = 
```xml
<TextView android:text = "Hello"/>
```

- Compose =
```kotlin
@Compose
fun DemoText(){
    Text("Hello")
}
```