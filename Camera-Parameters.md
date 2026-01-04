The camera can be modified in a lot of different ways!
This list contains all of the parameters
```cpp
/* instance that is going to be the target for the cam */
target

/* follow speed */
follow_speed

/* how much zoom and speed */
zoom_level
zoom_speed

/* offsets */ 
offset_x
offset_y
lookahead_amount

/* "how much you can walk before it starts following" */ 
deadzone_w
deadzone_h

/* the cam that base_w and base_h will reference to. by default, its the first cam */ 
cam

/* the width and height of the camera. defining "cam", you define those
 * (i dont recommend using those) 
 */
base_w
base_h

/* structure containing the limit of the cam (like the boundaries) */
/* the structure contains x1, y1, x2 and y2*/
limit_rect
``` 