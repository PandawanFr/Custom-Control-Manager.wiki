# Adding Axes
An Axis is a way to get two states from keys. For example, you want to setup vertical controls, you would make it so the Up Arrow returns 1, while the Down Arrow, returns -1.

### Parameters 
1. Axis Name, string, name that you want to use when calling the Axis. Ex: Vertical
2. Positive Key, string, name of the Key that will return 1. Ex: Forward
3. Negative Key, string, name of the Key that will return -1. Ex: Back

### Example
`CustomInput.input.AddAxis(new Axis("Vertical", "Forward", "Back"));`

# Check if an Axis exists

If you want to make sure that an Axis exists, use the AxisExists method

### Parameters
1. Axis Name, string, the name of the Axis that you want to check. Ex: Vertical

### Example
`CustomInput.input.AxisExists("Vertical");`

# Removing Axes
To remove an axis, use the RemoveAxis method.

### Parameters 
1. Axis Name, string, name of Axis that you want to remove. Ex: Vertical

### Example
`CustomInput.input.RemoveAxis("Vertical");`