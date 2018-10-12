The NES native resolution is 256x240 px but the NES are most commonly configured to a default 256x224.

![NES full colour palette](https://cdn.shopify.com/s/files/1/2330/7513/files/NES-13_large_ffa91dcc-b83c-4fa3-b9ec-ea3f9cff8a60.jpg?v=1505281845)
Above is the limited colours you have to choose from.

# Tile map
The map is a 2 dimensional array of tile indexes. Backgrounds are still loaded as 8x8 tiles and pieced together into a larger image, palettes are assigned in 16x16 attribute tables. So if you were to break your background into a 16x16 grid, each cell of the grid has to share one of the four color palettes, shown below. 
![](https://cdn.shopify.com/s/files/1/2330/7513/files/NES-14_large_42fa8909-2730-4553-93e3-1ce2b851d1f0.jpg?v=1505282056)

## Refrences
- https://en.wikibooks.org/wiki/Super_NES_Programming/Graphics_tutorial
- https://megacatstudios.com/blogs/press/creating-nes-graphics