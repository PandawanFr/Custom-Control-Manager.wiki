# Add Key

If you want to add a new key, you can easily call the AddKey method.
This will automatically create a new key with those parameters and will be automatically applied.
Note that you can't use Add Key when the Key Name already exists, you have to use Change Key for that.

### Parameters
1. Key Name, the name of the key that you want to use when calling for OnKey. Ex: Fire
2. Primary Key, the key to press to trigger the action. Ex: Space
3. Secondary Key, _(Optional)_ the secondary key if you want to make support for two different inputs. Ex: Return

(Note that the 2 and 3 have to follow the [KeyCode names](http://docs.unity3d.com/ScriptReference/KeyCode.html))

### Example
`CustomControls.AddKey("Fire", "Space", "Return");`

# Change Key

If you want to modify an existing key, you can easily call the ChangeKey method.
This will automatically modify the key with those parameters and will be automatically applied.

### Parameters
1. Key Name, string, the name of the key that you want to use when calling for OnKey. Ex: Fire
2. Primary Key, string, the key to press to trigger the action. Ex: Return
3. Secondary Key, string, _(Optional)_ the secondary key if you want to make support for two different inputs. Ex: Space

### Example
`CustomControls.ChangeKey("Fire", "Return", "Space");`

(Note that the 2 and 3 have to follow the [KeyCode names](http://docs.unity3d.com/ScriptReference/KeyCode.html))

# Remove Key

If you want to remove an existing key, you can easily call the RemoveKey method.
This will automatically remove the key with those parameters and will be automatically applied.

### Parameters
1. Key Name, string, the name of the key that you want to delete.

### Example
`CustomControls.RemoveKey("Fire");`
