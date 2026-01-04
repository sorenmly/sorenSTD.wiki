Configure the **camera** for your game (a lot of configs!)!!

_Namespace_ ref: **Camera**

## Example
```python
/* Creates the config file (this one is used by returning the configs) */

var _conf = new Camera.create_config_class();
_conf.target = obj_srn;
_conf.follow_speed = 0.5;
_conf.lookahead_amount = 0;
_conf.deadzone_w = 48;
_conf.deadzone_h = 72;
/* will pick the height and width of this automatically */

_conf.cam        = view_camera[0];
_conf.limit_rect = {x1: 150, y1: 100, x2: room_width, y2: room_height};

/* sets the camera */

Camera.set(_conf);
```
## Functions
**set**
```python
Camera.set(<conf>)
``` 
This function sets the Camera with the all configs
1. **conf**: An object from `Camera.create_config_class`.

**create_config_class**
```python
var _a = new Camera.create_config_class(); /* -> returns object */
``` 
This function returns the object (like a normal constructor) with all of the [camera parameters](https://github.com/RExDlol/sorenSTD/wiki/Camera-Parameters), which you can modify and set to the Camera.

**shake**
```python
Camera.shake(<amount>, <frames>)
``` 
This function shakes the Camera!
1. **amount**: How much the shake (intensity).
2. **frames**: For how many frames

