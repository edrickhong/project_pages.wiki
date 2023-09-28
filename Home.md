# Short wiki detailing my projects

## Cu_std
Found [here](https://github.com/edrickhong/cu_std).
Library provides a common layer to handle and open windows, audio devices, input/output, math operations and more. The following projects listed below will be using this library.

## Simple Ray Tracer
More detailed wiki can be found [here](https://github.com/edrickhong/raytracer/wiki)

![](https://github.com/edrickhong/screens/blob/master/raytracer/trace002.png)

Above is the final results of the simple ray tracer by shooting rays from the camera origin and writing pixels according to the materials of the objects in the scene. Showcases more diffuse materials, reflections and object emission.

## Cu engine
Toy game engine. Several key features will be demo'ed below

### Virtual Textures (VT)
Virtual textures mimics the virtual address space. In this case, the texture coordinates don't map onto pixel data, but are treated as virtual addresses. The values returned from reading a virtual texture are the actual physical addresses where the actual data is stored. To support this mapping, every texture mip is split into 128 x 128 tiles which maps onto a single physical address. The image below demonstrates the splitting of the textures into square tiles. The yellow lines corresponds the the tile boundary and the pink highlights show the currently visible area, thus the tiles that need to be present in physical memory.
![](https://media.giphy.com/media/1OKwR6bOoJRlV4BupC/giphy-downsized-large.gif)

While large and complex textures are often used, only a portion of the textures are viewable at any given time, as dictated by the screen size. Thus, instead of keeping all texture data resident in memory, virtual textures can be used to swap them in and out as required and the interface would look no different than a normal texture read.

![](https://github.com/edrickhong/screens/blob/master/screens/initial.jpg)
![](https://github.com/edrickhong/screens/blob/master/screens/feedback_buffer.jpg)

Above shows the initial frame buffer. The model is black because there isn't any texture data in physical memory at the moment. The following buffer shown is the feedback buffer. Each colored pixel in this buffer contains the texture ID, mip level and virtual tile addresses. At the end of the frame, the feedback buffer is read on the host. Quad-trees are used to keep track of resident tiles. Not only are the requested mips fetched, but the corresponding child mips from the lower level mips are found by traversing the quad-tree, and all of them are read from disk.

![](https://github.com/edrickhong/screens/blob/master/screens/virutal_texture.jpg)
![](https://github.com/edrickhong/screens/blob/master/screens/phys_texture.jpg)

The quad-trees are then updated to contain the physical tile addresses where the new tiles will be written too. These changes reflected by writes to the virtual texture. The black and brown texture above is the virtual texture, with white pixels corresponding to invalid tiles that do not have a physical memory backing. The actual texture data is then written to the physical texture in the locations specified in the virtual textures. This is scene above where the texture tiles are lined up linearly in the second image.


![](https://github.com/edrickhong/screens/blob/master/screens/final.jpg)

Finally, when the virtual texture is read, the returned physical address is used to perform another texture read on the physical texture, which gives the desired pixel color output for the model.

### Custom Metaprogramming + Live Code Editing - Entity Component System

A custom C parser was created to read C structs and generate information about these structs. This along with the live reloading of compiled code powers the engine editor.

![](https://github.com/edrickhong/screens/blob/master/screens/comp-meta-file.jpg)

The above file is automatically generated for any tagged structs. Having their named fields and memory offsets, and being able to generically loop over any meta-data information allows direct access to view and modify in memory items without specialized code paths nor a scripting language that executes separate from the main engine. 

![](https://media.giphy.com/media/cGEcDzk4sYh5AY15V3/giphy-downsized-large.gif)
![](https://media.giphy.com/media/XXscO6gHclZZHovGzj/giphy-downsized-large.gif)
![ERROR](https://media.giphy.com/media/tBy4mWx3FDkIOjW2Rm/giphy-downsized-large.gif)

The above showcases variables being edited in editor at runtime and the combination of the dynamic code reload to arbitrarily add new structs to the engine which are then used as components like in an entity component system.

## Research

This is a short show case of what I have written during my time helping out at NYU....

![](https://media.giphy.com/media/cRzlgFWa6JTvN8kReX/giphy.gif)
![](https://media.giphy.com/media/dmSYtzdRaS97b0ipX5/giphy-downsized-large.gif)

The first one shown above is the interactive particle system. The simulation is ran entirely on the GPU. As shown, the user can define particle paths by simply drawing on the screen with their mouse. These particles can also interact with in engine objects. The next screen shows particles bouncing off a bounding sphere.

[//]: # ( TODO -- path sim -- A* path finding)