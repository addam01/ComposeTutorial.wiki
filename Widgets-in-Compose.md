### Spacer
- Just an empty widget to define space with its own modifiers
- XML =
```xml
<View android:padding = "8dp">
```

- Compose = 
```kotlin
Spacer(Modifier.size(8.dp))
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

### Button
- XML = 
```xml
<Button
    android:text = "Hello"
    android:src = "some drawable res"
    android:onClick = "some click action"
/>
```

- Compose = 
```kotlin
Button(
        onClick = {//some click res
        },
        shape = RoundedCornerShape(16.dp),
        modifier = Modifier
            .padding(8.dp)
            .fillMaxWidth()
        ){ 
            Icon(
                imageVector = //some drawable res,
                contentDecription = "Some Desc"
            )
            Text("Hello") 
        }
```

### Input text field
- XML = 
```xml
<EditText/>
```

- Compose = 
```kotlin
OutlinedTextField(
        value = username, //Initial value
        onValueChange = setUsername, // Function to collect text value
        label = { Text("Username") }, //Label header
        placeholder = { Text("Please enter your username") }, //Hint
        modifier = Modifier,
        textStyle = MaterialTheme.typography.bodyMedium
    )
```