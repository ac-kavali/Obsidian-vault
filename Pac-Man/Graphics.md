- am getting how to use the configuration endpointes in my pov to complete the project check the conversation to know how 

## Drawing on screen 
### How MLX displays something
##### There are four main steps:
1. **Initialize MLX pointer**:
   ```py
   # Import mlx
   from mlx import Mlx
   
   # Initial the Mlx class
   my_mlx = Mlx()
   mlx_ptr = my_mlx.mlx_init()
   ```
 This creates the main display surface.
2. **Draw on the screen**
	```py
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