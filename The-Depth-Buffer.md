One of ReShade's most defining features is generic access to the depth buffer of almost every game. The depth buffer is an image of the game scene, except it does not show the color of any object onscreen, but its distance to the camera.

<img src="https://raw.githubusercontent.com/martymcmodding/ReShade-Guide/master/wiki-images/depth/colorvsdepth.png"
 width="800"/>

It can be used to generate more advanced effects such as Ambient Occlusion, Depth of Field, screen-space ray tracing and more. Many of the most popular ReShade filters depend on working depth access.
Games often use hundreds of different buffers (a "buffer" is really nothing else than some memory region holding some data) and each game works differently, hence it is a great challenge to automatically detect the correct buffer holding the depth. ReShade employs sophisticated methods for that and guesses right most of the time, but it is important to know how to troubleshoot when it does not.

Furthermore, the data stored in the depth buffer is not in a ready format for the shaders to use, hence they have to be transformed/unpacked in a way that the depth data is proportional to object distance (as seen above). This is called _linearizing_ the depth buffer. Luckily, there are only a few ways the data can be stored, so it's more or less a trial and error to find the right way of linearizing it.

**If ReShade did not find the correct depth buffer or it is not properly linearized, depth depending effects might not do anything or produce various visual bugs.**

The following sections will cover how to check if everything is set up correctly and how to handle cases when it is not.

**Shaders rely on proper input to generate proper output. If a shader works for other users but not for you, it is very likely that this issue is related to the depth settings and the shader is not responsible for it.**

### Verifying the depth buffer is set up correctly

Open up the ReShade GUI and enable the `DisplayDepth` shader which is included in the standard effects. Should you not have this effect, check the [custom shaders](https://github.com/martymcmodding/ReShade-Guide/wiki/Custom-shaders) page to find out how.

<img src="https://raw.githubusercontent.com/martymcmodding/ReShade-Guide/master/wiki-images/depth/dd.png"
 width="400"/>

By default, the right side will show the depth buffer (linearized with the currently selected method), whereas the left side will show a normal buffer. Since the normals are generated from the depth buffer, any problem with the depth buffer will show up in the normal buffer as well. Should the game have a vast draw distance, the depth buffer may be 
mostly black indoors, in which case the normal buffer is also very useful.

Ideally, the output looks like this (depth increasing with distance, normal buffer has green areas facing upwards):

<img src="https://raw.githubusercontent.com/martymcmodding/ReShade-Guide/master/wiki-images/depth/normalvsdepth.png"
 width="800"/>

If that's the case, you're golden and everything is set up correctly! If not, proceed.

### Fixing depth buffer settings

Here is a flowgraph that covers every case that can happen when depth is improperly set up. Follow it from start to end. 

<img src="https://raw.githubusercontent.com/martymcmodding/ReShade-Guide/master/wiki-images/depth/depthflow.png"
 width="1000"/>

Should you end up at "No solution", this is just a limitation of ReShade, on some games it just does not find the correct buffer and there is nothing you can do. 

