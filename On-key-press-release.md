# OnKey
If you want to test when a key is pressed, you can simply use the OnKey method.
This is the same as using Input.GetKey() with the default input manager. 

### Parameters
1. Key Name, string, the name of the key. Ex: Fire

### Example
`if(CustomControls.OnKey("Fire")){
    Debug.Log("Pressed Fire!"); // Will repeat Pressed Fire as long as you continue pressing
}`

# OnKeyDown
If you want to test when a key is pressed only on the first frame that it is pressed, you can simply use the OnKeyDown method.
This is the same as using Input.GetKeyDown() with the default input manager. 

### Parameters
1. Key Name, string, the name of the key. Ex: Fire

### Example
`if(CustomControls.OnKeyDown("Fire")){
    Debug.Log("Pressed Fire!"); // Will output Pressed Fire only once at first frame of press
}`

# OnKeyUp
If you want to test when a key is released only on the first frame that it is released, you can simply use the OnKeyUp method.
This is the same as using Input.GetKeyUp() with the default input manager. 

### Parameters
1. Key Name, string, the name of the key. Ex: Fire

### Example
`if(CustomControls.OnKeyUp("Fire")){
    Debug.Log("Released Fire!"); // Will output Released Fire only once at first frame of release
}`


