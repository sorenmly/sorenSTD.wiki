The **PostProcessing** module applies effects to the screen.
This Library comes with cool shaders by default! All of them starting with __shader_*_pp

_Namespace_ ref: PostProcessing

## Example
```python
/* this automatically draws a shader to the application surface! (yes, object chaining!!!)*/
PostProcessing.add("my_shader", __shader_bayer_dithering_4x4_game_color_pp)
    .set_param("u_quantize", 4.0)
    .set_param("u_factor", 1.0);
```

## Functions
**add**
```python
PostProcessing.add(<identifier>, <shader>);
```
Renders a shader in the application surface!
1. **identifier**: How it'll be named for further parameter setting. You can set parameters with chaining too, like in the example. _[Click here if you didn't understood!](https://github.com/RExDlol/sorenSTD/wiki/Chaining-in-PostProcessing)_
2. **shader**: The shader that's going to be rendered!

_Returns_ -> **Post-Effect-Object**

**get**
```python
PostProcessing.get(<identifier>);
```
Returns the identifier's object so you can modify it (like setting a parameter)

1. **identifer**: The identifier that was created with **add**.

_Returns_ -> **Post-Effect-Object**

**remove**
```python
PostProcessing.remove(<identifier>);
```
Removes a shader of being rendered using it's identifer.

1. **identifer**: The identifier that was created with **add**

_Returns_ -> **Boolean**