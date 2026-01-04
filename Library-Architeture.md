## How it Works

## Setting the Library
So to make this library work, you'll need to Setup it!! (sorry, this was the only way i found to make the library easier)
To Set-up it, it is really simple:
1. Go to the `sorenSTD_Mr_PleaseEditMe` and set the initial room/default instance layer
2. Click on the `__sorenSTD_Init_Room` and set it to be the first room to load in the game (it'll laod the initial room)

And that's it!

## Modules 
Every **module** is "inside" a _Namespace_. This prevents naming conflicts while keeping the library organized and easy. We can access a **module** this way:
```python
Module.function();
```
So, to access the Scene module and run a function, we would do this:
```python
Scene.load(rm_a);
```