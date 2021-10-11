1. While calling the function mlx_xpm_file_to_image(void *mlx_ptr, char *filename, int *width, int *height) why do I need to pass '&game->img_width' and '&game->img_height' (that have value 0 because they were not initiated previously)? Tried to call it just with '0' as arguments and didn't work because of segmentation fault.

2. How to do image overlap? character or collectible over path.
