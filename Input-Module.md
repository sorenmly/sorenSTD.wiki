With the input module, you can assign a key to a lot of different binds! (useful for bigger projects)

_Namespace_ ref: Input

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
docs coming soon!