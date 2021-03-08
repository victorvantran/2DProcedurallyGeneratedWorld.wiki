Procedural Generation:
Perlin Noise allows us to create a world that is procedurally generated based on perceived randomness with some local coherence. That is, Perlin noise is not the same as complete randomness. There is a general randomized pattern with small random intricacies. Our world needs to have large areas of stone that may mesh with large areas of dirt, water, and other substances. If we go the purely random route, we’ll have single blocks of stone, dirt, and water, fragmented nonsensically about. Whereas using Perlin noise gives us a natural looking world.


How does Perlin noise work? Perlin noise is based on an array of “purely random” values called a seed. Although these seeds are perceived to be random, it is derived from concrete information of the world, say the x-coordinate values. The x-coordinate values are fed through a hash function which generates a “purely random” seed value that is usually normalized. For instance, having a seed of 1024 random values created based on 1024 contiguous x-coordinates will ultimately generate a Perlin noise that is based on the 1024 contiguous x-coordinates. There will be a one-to-one mapping from the x-coordinate to the Perlin value. This mapping will always be consistent because the Perlin value is consistent to the seed value and the seed value is consistent to the x-coordinate through our hashing function.

Now that we have established that Perlin noise values are based on seed values which are based on concrete information of the world, how do we calculate the output Perlin values and form local coherence from these randomized seed input values? The seed values are parsed through multiple iterations. Each increasing iteration is known as an octave. The zero octave parses through the first seed value and the last wrapped seed value in a given range. This range is known as a pitch. For instance, calculating the Perlin value using just the zero octave will return the value of seed0. A straight line. As we add more octaves, our pitch is halved. Essentially our frequency for parsing is getting doubled. The one octave will have a pitch of seed0 to seed512 to seed0. We are adding these values and interpolating the results through the x-coordinates. We are also scaling this addition by half for each octave iteration. This is a ScalingBias function which can be adjusted. The purpose of this is to add information from higher octaves (high frequencies) with a smaller bias. This keeps the low frequencies of Perlin values more prevalent. Our local coherence comes from the lower frequencies and the perceived randomness comes from the higher frequencies. The lower frequencies are more heavily weighted compared to the higher frequencies. We therefore have the general pattern of noise based on biased low-frequency values, while still accounting for the tiny intricacies of higher-filtered values.

![Right click and select "Load image" to load image (Action may need to be repeated)](https://drive.google.com/uc?export=view&id=1PuAfO2bIhcImhNVrI11KD4IdRyKX-Nvz)

What we have explained is PerlinNoise1D, as we used a 1D seed array. What if we want to map x-coordinates and y-coordinates? We would need a 2D array as a seed. However, calculating the PerlinNoise2D value from this seed can be extrapolated. There are slight adjustments with more variables and interpolations between iterations. Regardless, [JavidX9](https://www.youtube.com/watch?v=6-0UaeJBumA&ab_channel=javidx9) has a more comprehensive tutorial explaining PerlinNoise1D, PerlinNoise2D, and coding it.


We can also see the algorithm in effect for 1D and 2D seeds. Notice how higher octaves gives a more detailed map. Also notice how _less_ coherent our graph becomes when the scaling bias decreases. 

![Right click and select "Load image" to load image (Action may need to be repeated)](https://drive.google.com/uc?export=view&id=1wNwmGSiG2TDyZ68SQ4VA_Hh-1uK6-RL9)

We can also clamp our Perlin values within specific ranges. Give these Perlin values within the range a certain color, and we get a colormap. These clamped values can represent height. The colormap can be thought of as a down-view perspective of a world. The white color is snow from mountain top peaks. The green color is valley grass. The orange color is sand. The light blue color is shallow water. The dark blue color is deep water.

![Right click and select "Load image" to load image (Action may need to be repeated)](https://drive.google.com/uc?export=view&id=1ELcjK7n6t7OgExerc6kC_bFXx1ChMRgr)


In summary, our project uses both 1D Perlin Noise and 2D Perlin Noise. The dimensions are based on the dimension of the array used as the perlin noise seed. Perlin values dependent on one dimension, say the x-coordinate, uses an array of seeds based on the x-coordinate. Perlin values dependent on two dimensions, say the x-coordinate and y-coordinates, uses an array of seeds based on the x-coordinate and y-coordinate. The seed values are randomly generated through plugging the respective coordinate values into a randomizing hash function. Therefore, the same coordinate inputs given to the hash function would always output the same random seed value.

Let’s start with a simple world example. Our goal is to map an x and y coordinates to their respective normalized Perlin values between [0.0, 1.0]. Based on the Perlin value, we can set artificial ranges/clamps to specify certain substances. Given an example world, [0.0, 0.7] can be water, [0.7, 0.8] can be dirt, and [0.8, 1.0] can be stone. Our world would be mostly water in this case. To add, the Perlin noise values are not separated evenly between [0.0, 1.0]. You’d expect the world to be majority water, probably 70% (0.0 -> 0.7). The dirt would occupy 10% (0.7 -> 0.8). The stone would occupy 20% (0.8 -> 1.0). However, this is not necessarily the case. Given a histogram mapping Perlin values to the number of occurrences, we see a normalized distribution curve showing that middle numbers are more frequent than end numbers.

![Right click and select "Load image" to load image (Action may need to be repeated)](https://drive.google.com/uc?export=view&id=1zdsC4s-sQwy_lU_c29bgKAWAT3fPbIAI)

Although our Perlin value is normalized between [0.0, 1.0], the values are not evenly distributed. We need to put the function through another normalization function (empirically created by [function approximation with regression analysis](https://planetcalc.com/5992/)) to receive an evenly distributed output.

![Right click and select "Load image" to load image (Action may need to be repeated)](https://drive.google.com/uc?export=view&id=1t8NErhAi7IQuRHMs_a6njiPRg5GPuYRE)

Here is the ideal result after passing the histogram though the redistribution function above. The frequencies of all numbers are the relatively the same.

![Right click and select "Load image" to load image (Action may need to be repeated)](https://drive.google.com/uc?export=view&id=1fCjzviuERgwtRu3U0COUZIVCwQNLWbzr)


Now that we have an evenly distributed output of normalized Perlin values based on x and y coordinate inputs, we can safely expect our example world to be 70% water, 10% dirt, and 20% stone.

But our world is a bit more complicated than three different substances. We have different heights of terrains, biomes, and substances and foliage that may appear in certain or multiple biomes. Let us model our world in layers, general attributes to a world to more specific attributes. For instance, let us have our world divided by terranean and subterranean height. The terranean area will be home to various biomes and substances found in those biomes. For instance, a tundra biome may have many snow tiles deep into the terrain. On the other hand, a tropical rainforest may have a shallow layer of moss on the top of the terrain. The subterranean area may have underground biomes, each with its own specialized features such as cave size, minerals, monsters, lava, and so on. The order in determining what tile to generate at a certain x,y position is: terrainHeightMap -> biomeMap -> substanceMap. Finally, we need to have a cave map to dig out tiles in a randomized but connected cave pattern.

Our world follows after the Biome graph by Navarra. Observing this graph, biomes are mainly created by two variables: temperature and precipitation. We can basically create a function that takes two inputs (temperaturePerlinValue and precipitationPerlinValue) and output the correct biome.

![Right click and select "Load image" to load image (Action may need to be repeated)](https://drive.google.com/uc?export=view&id=1nG9ltapWt014I-IZZuqmik0BSY4Fpe71)

Here is a map of colored biomes based on temperature and precipitation maps.

![Right click and select "Load image" to load image (Action may need to be repeated)](https://drive.google.com/uc?export=view&id=1ubHmVr5xdrqxCqnCx5tJqVfGK9pF1BYX)

Remember that we reserved the terranean space for biomes, but how can we differentiate biomes between each other? Now that we have identified the biome, we can map substance over our biome, and specify the substance using the same clamping process. Here is a map of detailed biomes with substances. Each pixel represents a tile.

![Right click and select "Load image" to load image (Action may need to be repeated)](https://drive.google.com/uc?export=view&id=1mGTJLiNc7HMNHAqGGAYe8e6sdFFPVJWh)

We can port the exact same generated instance to our game using the exact same seed.

![Right click and select "Load image" to load image (Action may need to be repeated)](https://drive.google.com/uc?export=view&id=1CBedD7CpiBlnb94U5vPFNQrvaEjlJ6yP)

Adding foliage can use the same process. Just place a foliage map over the biome map to have biome-specified foliage. However, some foliages are complicated. Let us focus on just creating trees. Trees of different species vary differently in looks. Compare a maple tree to a coconut tree--widely different in terms of size, color, the density of leaves, and pattern. More importantly, it is difficult to clamp our perlin noise into specific ranges that would form into a natural-looking tree. Notice our clamping really just gives us clumps and rings, like with our cave system.

Therefore, we should procedurally add artificially-made trees. For instance, make several maple trees of different patterns, size, and color. Now we can have multiple classes of pre-made artificial trees that hold data about size, position of the seed, and an array of tiles that composes the tree. Examples are MapleTree_Red_Small_Pattern0, MapleTree_Red_Small_Pattern1, MapleTree_Red_Small_Pattern2, MapleTree_Red_Medium_Pattern0, MapleTree_Yellow_Large_Pattern0, etc. We need to spawn these trees in procedurally generated spawn points. Let’s call this spawn point the tree’s “seed.”

One problem we run into is that the tree is only generated when the chunk that has the tree’s seed. What if the tree’s seed occurs in one chunk to the right that has not been generated yet, but its leaves extend to reach the already generated, left neighboring chunk of the seed. We should see the leaves of the tree in the left chunk, but according to our basic generation algorithm, our tree can not spawn because the seed is not generated yet. Therefore, we are going to set a limit on how big a foliage can be. I chose a radius of two chunks. Now every time we generate a chunk (central chunk), we need to look at the neighboring chunks (two deep) to search for a potential seed. Although this may seem like a lot more calculations, it is not in the case of trees. For one, tree’s should only grow on the very tip layer of the terrain map. We do not need to check all tiles in the x and y coordinates of a chunk. We only need to check if the chunk includes the top of the terranean value. Then we need to calculate the 1D Perlin values based on the x-coordinates of the two neighboring chunks to the left and two neighboring chunks to the right. Afterwards, we iterate through only the tiles that fit the coordinates of (x, terrainTipHeight). We check the tiles and see what type of foliage, and more importantly, the size of the foliage from its center. If the foliage happens to reach from a neighboring chunk to the central chunk, we need to generate that portion of the foliage onto the central chunk. Now we can have trees and other foliage/models that span over multiple chunks.


In this example, I have Maple Trees of different colors and sizes only spawning in temperate seasonal rainforest biomes. The higher the temperature and precipitation within the biomes, the larger the tree. Other types of trees can spawn in the temperate seasonal rainforest: Elm and Hickory. These are represented by different colored trunks. Other biomes may hold different (or perhaps the same) types of foliage. All these properties are controlled through mapping Perlin noise.

![Right click and select "Load image" to load image (Action may need to be repeated)](https://drive.google.com/uc?export=view&id=1yKVLo4srhw1fy8Eo-68ldzfHO9hdTrq4)


