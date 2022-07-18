# Introduction to Vulkan 3D Renderer

Vulkan 3D Renderer or V3D Renderer is a 3D Rendere built on Vulkan API.

This renderer is a part of another unannounced project.



Following is the architecture of V3D



1. Core contains all the containers/data structures, serializers and memory allocators

```mermaid
graph TD
    subgraph Core
    A[Memory Allocator]
    B[Containers] --> C[dictionary]
    B --> D[mult_buffer]
    E[Serializers] --> F[Struct Serializers]
    end

```

2. Primitive Objects contains all the indivislbe objects in V3D, meaning you can create your own rendering system (rendering pipelines) with these primitives.
   
```mermaid
graph
    subgraph Primitive Objects
    TextMesh
    Mesh
    Texture
    Material
    Shader
    end

```

3. High Level Objects contains all the in-built high level objects which define the built-in rendering system and pipelines.

```mermaid
graph
    subgraph High Level Objects
    A[Render Object]
    B[Render Queue]
    G[Camera]
    F[Render Scene] --> C[Render Queues]
    E[Camera System] --> D[Cameras]
    L[Light]
    end
```
