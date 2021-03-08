This project has gone through many iterations of lighting. The first is a basic flood fill. The second is using Bresenham’s line algorithm to cast outward light rays from a certain point. The third is ray casting points to all corners, but the version of OpenGL in the pixel game engine is 1.0, which does not support shaders for optimization. 

The fourth and final version we are curing using is recursive shadow casting. This algorithm determines the RGBA values of a light tile by percolating the light source and adding attenuated values to each channel. To smooth out the lighting, we use bilinear interpolation. We calculate the average RGBA values four corners of each tile to smooth out lights and shadows. The shadowcasting algorithm balances performance in terms of calculations on the CPU and pleasant light visuals. However, an updated version with shader capability should revert back to ray casting.

To keep simplicity, we are naively recalculating and re-rendering every light tile affected by every light source within the screen. The PGE runs on OpenGL 1.0. This version has only “immediate mode,” which means the programmer does not have flexibility to write shader programs. Therefore, light calculations will be executed by the CPU. This may require executing hundreds of thousands to millions of CPU arithmetic operations every frame. 

Here is an example of having light calculations and rendering on the same thread in a world with 
many light sources:



We do not want the player’s screen to freeze or the frames per second to drop significantly if many light sources (say torches) are on the screen and have to be repeatedly recalculated light tiles. The bottleneck is clearly the light calculations. Hence, the CPU usage for recursive shadowcasting and bilinear interpolation mandates being run on a thread separate from the render thread. However, the difficulty with most multithreading problems is synchronization between threads. We are continuously overwriting light tiles with new data in case that an opaque tile appears to block a light source, or a projectile comes in and out of the light rays, or a player removes a light source entirely. This is done in the LightingThread. We are simultaneously reading the light values to know how to render each light based on its RGBA values. This is done in the RenderThread. Therefore, our mutually exclusive memory is the light data: RGBA values for every light tile. Even if we use GLSL to calculate the lighting significantly faster using the GPU, we have the threading problem of mutual memory exclusivity. We do not want a situation in which we render a world in which some light tiles are updated and some have not finished yet. While our frames per second is fine, this causes “blinking” of tiles and screen tearing.






The key to solving this issue is to render only entire screen-calculated lighting tiles. Notice that this is different from rendering only when the entire screen of lighting tiles is updated. The first idea is to render the frame where the entire screen has tile lights that have finished calculation. If all the tile lights for the next frame have not finished updating yet, then re-render the already finished previous frame again. Once the calculations for the next frame is done, we can render the new frame instead of the previous one. This process extrapolates for the future frames. Thus, the RenderThread is redrawing and not waiting. The second idea, erroneous, involves the RenderThread waiting for the LightingThread to finish calculating an entire screen and then drawing the frame. There is no such previous frame to redraw while the next frame's lights are being calculated. Having the RenderThread wait is what drops fps! In fact, if the RenderThread is always waiting for the LightingThread to finish, we might as well have one single combined thread. The second idea degrades our multithreading to a single thread behavior, only now we have extra overhead from locks and context switches. So let’s go with the first idea.

To implement this, notice that we need one buffer to store the light data of the previous frame (the FinishedFrame to render) and another buffer to store the light data of a frame currently being calculated (the UpdatingFrame). Therefore, we will need twice the memory used to store lighting data--FinishedFrame lighting data and the UpdatingFrame lighting data. The lighting data can be thought of as “encapsulated render commands.” The memory of FinishedFrame and UpdatingFrame can be thought of as two buffers. This technique for asynchronous rendering is known as Double Buffering. This cost for the two buffers is negligible in modern hardware. The resulting advantage is that we can render the lighting from the FinishedFrame until the UpdatingFrame is finished. Therefore, every render will guarantee lighting that is completely calculated. The disadvantage is that the lighting is not guaranteed to match the world for a frame (or more depending on how long the calculation takes for the UpdatingFrame). But usually, the delay is not noticeable.

Once the calculation for the UpdatingFrame is done, it is ready to be rendered. Copying all the data from thousands of light tiles from the completed UpdatingFrame buffer into the FinishedBuffer may be slow. The trick here is to swap the pointers between the two buffers. Now our UpdatingFrame becomes the FinishedFrame to be referenced and drawn. Our FinishedFrame is no longer needed and will be used as the buffer to calculate the next frame. Swapping two pointers is faster than copying data among buffers. However, now our mutually exclusive memory becomes the two pointers to their respective buffers! We need to add a lock before we swap the buffers. Then release the lock after the buffers have been swapped. Notice that is much faster than adding a lock before calculating the entire UpdatingFrame buffer, copying the UpdatingFrame buffer to the FinishedFrame buffer, and then releasing the lock. If you want to get more scrupulous, another mutually exclusive memory is the world chunk pointers that could switch when loading in new chunks. Therefore, we can add a conditional variable where UpdatingChunks daemon thread waits upon. The variable is notified when the calculation of lights and swapping of buffers are completed.


In most circumstances, where there are few light sources, the lighting can update hundreds of times per second--faster than the human can perceive. However, having hundreds of light sources means that calculating the UpdatingFrame will take a few milliseconds. This means we are redrawing the FinishedFrame, which captures data from the game from a few milliseconds in the past. A lot of things can happen in the few milliseconds that the lighting can not account for when updating. But this is nothing serious in terms of gameplay. Also, the lighting will still have just a small millisecond delay before updating. One could argue that having that many light sources on the screen would actually “lighten out the entire world.” Therefore, there would be only a few shadows that need to be updated, and will not be noticeable through the frames. Nevertheless, this edge case should rarely happen. Even more, the RenderThread is free to run almost independently from the lighting thread (except for the negligible amount of time to swap buffers). Having delayed lighting in the worst case is better than having 1-2 fps or constant flickering lighting.





Another optimization to reduce this lighting delay problem is to perhaps use a Triple Buffer implementation instead of our Double Buffer implementation. Another micro optimization is to split the screen into multiple SubScreens. Then create a thread pool where a thread accounts for every SubScreens to recalculate light data for light sources within the SubScreens. Choosing the optimal amount of threads/size of the SubScreens to maximize performance is done through trial-and-error. We are essentially breaking down the screen to SubScreens and calculating their light values in parallel.














