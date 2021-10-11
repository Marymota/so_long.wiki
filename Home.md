Welcome to the so_long wiki!

# so_long

Step-by-step 
Started by following the tutorial "Getting started with the minilibx" by Aurelien Brabant 
  Instalation info (https://github.com/42Paris/minilibx-linux) 
  Compilation  -> clang main.c -lX11 -lXext -lmlx
  
  MINILIBX
  ------------------------------------------------  https://aurelienbrabant.fr/blog/getting-started-with-the-minilibx
    
    Initialization and destruction of the program 
    Creating a window
    Error checking
    Closing a window
    
  ------------------------------------------------  https://aurelienbrabant.fr/blog/events-with-the-minilibx
    
    Hooks & events (quick understanding... need to revisit)
    
  ------------------------------------------------  https://aurelienbrabant.fr/blog/pixel-drawing-with-the-minilibx
    
    Draw in the window
      Square & Triangle
      
  Followed the tutorial 42 Docs Minilibx (https://harm-smits.github.io/42docs/libs/minilibx)    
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

    
  