### Home page 
- Main page with logo and mouse clicks using pygame

### Github work tracking:
[help with github](https://chatgpt.com/share/6ae470e3-7778-83ea-bb8d-f6ef1d3d407d)

----
## Objects 
**Mlx_backend** : is  a class where you initilize mlx as your backend graphic library ^mlxbackend

**g**: is a [[#^mlxbackend|Mlx_backend]] Object hold mlx as the graphic library.

**set_backend** : used to register the MLX backend used to allocate images cause [[#^images|images]].

**images** : images in MLX are basically a block of memory where you store pixels before displaying them on the window. ^images
**RGBA** : its rgb plus alpha that is the capacity.
**_on_key_press**: Rout  a key press to to the function that handle the current screen key events .
**_on_frame**: update game

**_guard(func)**: Is a like a protective layer around the callback , it add a try execpt to code like a protection when it bee called using c code