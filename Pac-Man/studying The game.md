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

**time.monotonic()** is designed to measure elapsed time reliably, and its reference point can remain consistent across a system restart, get in time in a point and time in another point and you can get the elapsed time between them in seconds

**image_handle**: is the return of mlx\_xpm\_file\_to\_image() that contains the _img\_ptr_, _width_, and _higth_ and  

**bake_image**: proces image and optimization, The function takes those pixels, processes them, and writes them into an MLX image.
- using the _alpha\_threshold_ decide if the pixel should be displayed if `a>=128 `or skiped if its less.
- 

**Mlx_image**:

**blit**: it copy an image to a destination imag in the memory to add the effect of paused game

**spans**: Span = Tuple\[int, bytes\] instead of copying pixel by pixel we group neighboring visible pixels and put them in one span indicating the start of the span and the number of bytes

**chunk**: in bake_image its used to 

**start** : in bake_image used to store the start of visible spans .

**write_spans**:  

new_image

--- 
Questions :
### Draw tools Explained
  
- what `get_data` address do ? 
	retreive informations from mlx memroy block about a pixel of image memory
- What `xpm_size` : 
	   it retreive the hieght and width of a xpm image just from the file header informations
- where `ticks` are used 
	- i use it to draw efficiently the frames according the 60fps per second
- What `new_image` do :
	- allocate new mlx image
- what `offset` calculate:
	- calculate the position of the pixel in the buffer     -> the buffer contains data in consicutive line in memory so the x and y arrent corresponding to access the buffer so we need its realy position and by identifying how much each row of pixels occupate in memory and each pixel how occupate we can get the exact position using`line` that contains how much bytes in each row and `bytepp` 
- what `write_span` do?
	- it takes the spans and put them in Mlximage.buffer list for future rendering 
- `pack` vs `unpack` ? 
	- pack returns a encoded (r,g,b,a) but unpack return a decoded r, g, b, a 
- what `put_pixel` do ? 
	- put a pixel in the Mlx.image buffer.
- what `get_pixel` do ?
	- read a pixel from the `Mlx.buffer` by its `x` and `y`
- What `fill_rect` do?
	- Fill a `Mlx.buff` of image with on color rgb based on its `x, y` and `heigth, width`
- what `blit` do ? 
	- blis stands for `block image transfer` it used to copy an mlx image at the top of another image
- what `bake` do exactly?
	- It takes a sequence of pixels and make compatiple with the `Mlximages` format.
- What `load_image` do exactly?
	- Load image used to load an image from its xpm files to a buffer
- draw_rounded_rect 
	- it use the mathimaticall relationship x2 + y2 = r2
	- we make it x = racine(r2 - y2)
	- and in the buffer based on the formla you get the x in each row to skipp
--- 
### Maze_drawing
- what `build_maze_view` do:
- What `MAX_WALL` means
- 