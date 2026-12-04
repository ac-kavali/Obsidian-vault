
###### 1. Variable and constant initialisations 
###### 2. the game loop
- Should handle the keyboard events _(keyboard input, closing the window, etc.)_
- Updating the game _(moving Pac-Man, ghosts, checking collisions.)_
- rendring graphics:drawing the maze, Pac-Man, ghosts, and score.
- Controlling FPS keeping the game running at a consistent speed.






---
### Loop game 

![[Pasted image 20261030105612.png|458]]

You have the base code of the [main.py](https://github.com/ac-kavali/Pac-man-game-with-python/blob/main/code_base), You should replace every title with appropriate peice of code

## Logic behind Graphics 
_The main loop continuously updates and draws the game. Each completed image displayed on the screen is called a frame._
![[Pasted image 20261030111535.png]]
Each frame draws Pac-Man in a slightly different position, creating the illusion of movement.


--- 
What I need now 

```
config = parser.parse_config(input_json, default_param)
game = Game(config)
```
---
## Main menu



--- 
## Calling the maze generator
```
# Pseudocode — these are not verified package methods.
settings = config["level"][level_index]

maze = generate_with_assigned_package(
    width=settings["width"],
    height=settings["height"],
    seed=config["seed"] if level_index == 0 else random_seed,
    perfect=False,
)

level = Level(
    maze=maze,
    time_limit=config["level_max_time"],
)
```

`Level` would be your own class. It receives the generated maze; it does not replace the maze generator.

---
- [ ] Draw the maze graphically 
	- use the `build_maze_view(maze, top_margin)` that initial coordinates to be synced with the windows pixels each level cause each level you change the maze.

--- 
What i did :
- i added a level initializer you need to conferm if you need it or its already have its equivalent in youness code 
- i showed the maze alone with drawing i need to understand it and merge its logic with sessions logic 
- so you decided to put all the game info into one place and use just one game loop you should understand how you render and the keyboard event handeling please 

--- 
The point where i am is Initializing the hooks to listen for events 

* bake images
* blit 
* flip 
* scale 
* load 