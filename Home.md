Welcome to the so_long wiki!

# so_long

# Step-by-step 
Started by following the tutorial "Getting started with the minilibx" by Aurelien Brabant 
   Instalation info (https://github.com/42Paris/minilibx-linux) 
  Compilation  -> clang main.c -lX11 -lXext -lmlx
  
  ## MINILIBX
  ------------------------------------------------  https://aurelienbrabant.fr/blog/getting-started-with-the-minilibx
    
    Initialization and destruction of the program 
    Creating a window
    Error checking
    Closing a window
    
  ------------------------------------------------  https://aurelienbrabant.fr/blog/events-with-the-minilibx
    
###     Hooks & events (quick understanding... need to revisit)
    
  ------------------------------------------------  https://aurelienbrabant.fr/blog/pixel-drawing-with-the-minilibx
    
    Draw in the window
      Square & Triangle
      
###   Followed the tutorial 42 Docs Minilibx (https://harm-smits.github.io/42docs/libs/minilibx)    
  ------------------------------------------------  https://harm-smits.github.io/42docs/libs/minilibx/images.html     
    
     Add XPM images to the window
  
     Read Map
        Get map height and width
        Convert it to a string
        
     Draw board
        For each different character in the board print the respective image (0: path, 1: walls, P: player, C: collectibles.. etc) 
           Pass the path to the asset 'relative_path'
           mlx_xpm_file_to_image()
           mlx_put_image_to_window()       

                           
### Followed 42 Docs X11 events     
--------------------------------------------------------------- (https://harm-smits.github.io/42docs/libs/minilibx/events.html)   

        Associate keys to movements (WASD && arrows)
           mlx_hook()
           handle_keypress()


      
### Animations   
   The collectibles animations are done by changing the sprite after X movements have been counted.       
   The player and enemy animations are done by changing the sprite for each time a key is pressed.
          
### Counter
   mlx_string_put()   
   It is necessary to add the background image again each time the number of moves are update so that the numbers will not be overlaying   

### Enemy
   The enemy moves each time the player moves but in the contrary direction.    
   The collision is checked for when the player finished in the same coordinates as the enemy and also when they pass each other   
   [P] -> [ ] <- [X]   
   [P] <-> [X]     



    
  