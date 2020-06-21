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