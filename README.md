# HDRP Ray Tracing Demo

This sample uses HDPR ray tracing effects in combination with mesh instancing and Shader Graph materials.

<img src="Images/Screenshot.png" width="1280">


It's an almost one to one copy of another git repo found here: https://github.com/danielzeller/RTXInstancingExamples/tree/master

In this repo, some shader errors and leaks are fixed. The project is upgraded to use Unity 6.3 LTS.

Shader Graph materials are used by the meshes in both rasterization and ray tracing. 

In RenderMeshInstancedIndirect, for the animated spheres, the SG will use per-instance colors that are passed from C# using the [_SphereData](Assets/RenderMeshIndirect/Shaders/InstancedVertexPosition.cginc) StructuredBuffer.

## Setup and Interaction

When in Play Mode, hold right mouse button down and use WASD keys to navigate through the scene.
