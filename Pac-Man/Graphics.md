- am getting how to use the configuration endpointes in my pov to complete the project check the conversation to know how 

## Drawing on screen 
### How MLX displays something
##### There are four main steps:
1. **Initialize MLX pointer**:
   ```python
   # Import mlx
   from mlx import Mlx
   
   # Initial the Mlx class
   my_mlx = Mlx()
   mlx_ptr = my_mlx.mlx_init()
   win_ptr = mlx.mlx_new_window(mlx_ptr, WIDTH, HEIGHT, TITLE)
   ```
 This creates the main display surface.
2. **Draw on the screen**
	```python
    screen.fill((0, 0, 0))pygame.draw.rect(    screen,    (255, 0, 0),    (100, 100, 50, 50))
	```
You modify the contents of the screen surface.

3. **Update the display**
	```py
	 pygame.display.flip()
	```
This presents the completed frame on the monitor.

4. **Repeat**
Get events, update game logic, draw the next frame, and display it.


---
### MLX events 
MLX is Different on how it handle event from `pygame` :
**<u>pygame</u>**: You retrieve the event from a event que as list and you loop over it and you decide what to do for each event.
<u>mlx.hook</u>: You give it a `event_hadler` and you assigne it to a hook that listen for event and when an event occure it call it as callback



