With the input module, you can assign a key to a lot of different binds! (useful for bigger projects)

_Namespace_ ref: **Input**

## Example
```python
// create
Input.create_key("right");
Input.bind_key("right", ord("D"));
Input.bind_key("right", vk_right);

Input.create_key("left");
Input.bind_key("left", ord("A"));
Input.bind_key("left", vk_left);

// step
velh = (Input.is_down("right") - Input.is_down("left")) * 10;
velv = (Input.is_down("down") - Input.is_down("up")) * 10;
```
## Functions
**create_key**
```python
Input.create_key(<key_name>);
```
Creates a key in the system so you can assign.
1. **key_name**: The name of the key as a string.

**bind_key**
```python
Input.bind_key(<key_name>, <bind>);
```
Assign a bind to a previously created key with **create_key**
1. **key_name**: The name of the key as a string.
2. **bind**: The bind of the key (like vk_enter, ord("A), mb_left)...

**is_down**
```python
Input.is_pressed(<key_name>);
```
Checks if the key is currently down (like keyboard_check());
1. **key_name**: The name of the key as a string.

**is_pressed**
```python
Input.is_pressed(<key_name>);
```
Checks if the key was pressed (like keyboard_check_pressed());
1. **key_name**: The name of the key as a string.

**is_released**
```python
Input.is_pressed(<key_name>);
```
Checks if the key was released (like keyboard_check_released());
1. **key_name**: The name of the key as a string.


**fetch_keys**
```python
Input.fetch_keys();
```
Fetches all of the keys for debugging and prints it.