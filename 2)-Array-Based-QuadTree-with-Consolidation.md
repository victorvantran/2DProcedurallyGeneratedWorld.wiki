Let’s say our screen resolution is 1920x1080. Each tile is 16x16. If the entire screen is covered in tiles, there will be 8100 tiles to render. Instead of having to render one single and lookup one single texture, we can optimize the lookup time by caching bigger textures of tiles. If the entire screen is a dirt tile (which has tessellation properties), we can draw one large tile that encapsulates smaller tiles. The render would still look the same. The new upside is that we do not waste time unnecessarily switching texture states. We are taking advantage of the tessellation properties of tiles for faster texture lookups. 

Here is a comparison of two ways to render. The first is naively rendering all single tiles. 

![Right click and select "Load image" to load image (Action may need to be repeated)](https://drive.google.com/uc?export=view&id=1Mo4xuiitMspEB_VZVhwLuf8Y0OXSEFpd)

The second uses consolidation of tiles. Notice the fps drop of the first method (500 -> 200), and the lack of fps drop in the second method (500 -> 500).

![Right click and select "Load image" to load image (Action may need to be repeated)](https://drive.google.com/uc?export=view&id=1eHthOX7qBdy-SfWBy5OyGYOI2o8blbXv)


Rendering single tiles, while inefficient, is easy. We simply loop through all the world chunks on the screen, loop through the 2D array of tiles of each chunk, and render based on the tileId. But how can we tell if neighboring tiles are the same, so we can perform tessellation lookups for larger texture sizes? We will use a Quad Tree.

Quad Trees are specialized tree data structures that recursively subdivide 2D space into four quadrants. Each internal node has four children that represent the four subdivisions. There are many types of Quad Trees used for different purposes: image compression, collision detection, storage of data points. Our purpose is to store tiles and consolidated tiles, similar to storing data points. Single tiles can be thought of as discrete points. Consolidated tiles are the consolidation of points that reside in their respective encapsulate areas. For example, four 16x16 tiles of the same tileId stacked in a 2x2 formation can be encapsulated to one 32x32 tile. Further, four of these 32x32 tiles stacked in a 2x2 formation can be encapsulated to one 64x64 tile. This process can be extrapolated to a single tile of NxN size, for N grows exponentially.

Further, to optimize, we are going to make this tree array-based instead of tree-based. Having a tightly packed array of QuadTrees is faster than creating quad trees scattered randomly throughout the heap. The lookup time based on indexing is faster. Also, destroying and building the quad tree, which we constantly do for lighting rendering, is faster. Each QuadTree will hold information about their encapsulate area, whether or not it is consolidated, and the references to their 4 children tiles. The array of QuadTrees looks and maps in this recursive pattern:

![Right click and select "Load image" to load image (Action may need to be repeated)](https://drive.google.com/uc?export=view&id=17hBJusjtB1m-2O04Gtu-GrnoMM8sRjGU)

What does it mean for a consolidated tile to be “consolidated”? A consolidated tile needs to have four children tiles that have the same tileId and border configuration. If even one of the children tiles differs (whether it be by tileId or borders value), we cannot consolidate.

![Right click and select "Load image" to load image (Action may need to be repeated)](https://drive.google.com/uc?export=view&id=1xSuHMXuAOU_weVc2IimLL5AUieKN63tr)

However, if the children tiles have the same properties mentioned before, we can consolidate. This starts from the ground up using tail recursion. Whenever a tile is inserted into the world, we recursively call insert down the array from the biggest consolidated tile to the smallest consolidated tile to fill, the 32x32 consolidated tile. Say, that the 32x32 consolidated tile is now filled with tiles of the same id and border configurations. We now mark that tile as properly consolidated. We recur back up to the parent consolidated of size 64x64 tile that encapsulates the 32x32 tile. We check all its children to see if they are marked consolidated. If so, mark the 64x64 tile as consolidated and recur up, following the same process to the largest consolidated tile. Deleting tiles is the same process where we recursively check down for smaller consolidated tiles. Although this time after deleting, we unmark the consolidation flag for every consolidated tile as we recur up. A tile cannot be consolidated if all its children are not consolidated.

![Right click and select "Load image" to load image (Action may need to be repeated)](https://drive.google.com/uc?export=view&id=1Pv_uEaQQZaKkdw78B9Ck5L6570ZnrZQt)

So now when we render our tiles, we can do a Breadth-First-Search of the quad tree to search through the biggest consolidated tiles first down to the smallest single tile last. If a tile is consolidated, we can just render that one big tile and preemptively stop searching for children tiles. Remember, however, that our QuadTree is array-based. Instead of doing a Breadth-First-Search, we can simply iterate starting from the 0 index.


The advantage to our array-based QuadTree with consolidation is having lesser redundant texture lookups when rendering. On the pixel game engine, we are able to increase our fps with a screen full of the same tiles from 60fps to over 300fps. Of course, the ideal situation where all tiles are tessellated and thus all tiles are consolidated will rarely happen. However, consolidated tiles are more common than not. As discussed from the palette system section, the natural world is made up of chunks of similar tiles like dirt, stone, and water--not unique tiles stippled about.

There are some disadvantages though. The implementations to include all these optimizations are more difficult. Also, we need to cache tile atlases that consume more memory. This is due to storing tessellated tile textures of larger size to be able to render the larger-sized consolidated tile. Hence, we trade additional memory to store “mipmapped” textures for a speedup in rendering. The additional memory is negligible, however. Each .png file for our texture atlas is still within the magnitude of a few thousands kilobytes.

![Right click and select "Load image" to load image (Action may need to be repeated)](https://drive.google.com/uc?export=view&id=1dgVxhW0tIKKw2vN6A61P4Lc8g9_3scec)

Remember that quad trees need both tile id and border configuration to determine consolidation. To determine border configuration, we can follow the [Wang tileset blob methodology](http://www.cr31.co.uk/stagecast/wang/blob.html). To simplify, consider a tile. Treat each edge and corner of a tile to be 1 bit, called a neighbor bit. A tile is a square that has four edges and four corners, totaling eight total neighboring tiles. A neighbor bit is set to 0 if the neighboring tile does not have the same tileId as the tile in consideration. A neighbor bit is set to 0 if the neighboring tile does have the same tileId. Having eight bits gives a value from 0 to 255. We can map these values to respective tile textures with particular borders. Note that many of the neighbor bit values map to the same texture. In fact, we have 47 distinct border textures instead of 256. Whenever we add or delete a tile, we have to refresh eight additional tile border values for the neighbors.




