# WebGPU Scene Graph Demo

This is the demo program for the
[WebGPU Scene Graph](https://github.com/perryiv/wgsg)
project.

## Using the demo

The
[demo](https://perryiv.github.io/wgsg_demo/)
runs in your browser.
Make sure you are using a browser that
[supports WebGPU](https://github.com/gpuweb/gpuweb/wiki/Implementation-Status).
For the under-the-hood details visit [WebGPU Report](https://webgpureport.org/).

When the viewer first loads there will be a simple, programmatically created scene.
Left mouse rotates, right mouse "pans" (translates in the plane of the screen), and the mouse wheel will "zoom" (translate along the global z-axis).

Drag-and-drop a model file to load it:
[STL](https://en.wikipedia.org/wiki/STL_(file_format)),
[PLY](https://en.wikipedia.org/wiki/PLY_(file_format)),
or
[glTF](https://www.khronos.org/gltf/)
(`.glb`, or `.gltf` with its buffers and images embedded).
There is no server involved when you do this. All processing happens in the JavaScript running in your browser.
