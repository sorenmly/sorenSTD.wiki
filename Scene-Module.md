The **Scene** module let you transition between rooms in a stylish way whilst being easy to use!

_Namespace_ ref: **Scene**

## Example
```python
/* This is how we wan't the transition to be */
var _a = new Scene.transition_config_class(c_black, SCENE_TRANSITION.FADE, Math.ease_linear, Math.ease_linear)

/* Going to "rm_1" with the configs of "_a" */
Scene.transition(rm_1, _a);
```

## Functions
**load**
```python
Scene.load(<room>);
```
This function loads a room without transition.
1. **room**: The room you want to load.

**transition**
```cpp
Scene.transition(<room>, <config_class>);
```
This function loads a room with transition.
1. **room**: The room you want to transition to
2. **config_class**: Object from `transition_config_class` containing all of the parameters.


**transition_config_class**
```python
Scene.transition_config_class(<color>, <transition_type>, <in_ease>, <out_ease>, [<arg_1>], [<arg_2>]);
```
This constructor holds a bunch of parameters to use in the `transition` function.
1. **color**: The color of the transition.
2. **transition_type**: How the transition will come or go. Use the `enum` SCENE_TRANSITION
3. **in_ease**: How the "in" motion will be. You can use a curve from the `Math` module or you can use an animation curve index (0-1)
4.  **out_ease**: How the "out" motion will be. You can use a curve from the `Math` module or you can use an animation curve index (0-1)
5. **arg_1**: Optional parameter. Some transitions can be configured with this arg
6. **arg_2**: Optional parameter. Some transitions can be configured with this arg

