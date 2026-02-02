# GL-Scrapbook: Minecraft-Style Lighting Engine

> *Read this in [Spanish](README_es.md)*

Experimental 3D graphics engine written from scratch in **C++ and OpenGL**.
The goal of this project is the manual implementation of a rendering pipeline, focusing on a **Phong lighting** system with multiple point lights and custom GLSL shaders.

Minecraft-style assets are used for texturing and UV mapping tests.

## Preview

![Preview](Media/Gameplay.gif)

---

## Technical Features

### Advanced Lighting System

Manual implementation of the Phong reflection model in fragment shaders:

* **Multiple Point Lights:** Simultaneous management of different light sources in the scene.
* **Realistic Attenuation:** Calculation of light falloff over distance using `constant`, `linear`, and `quadratic` terms.
* **Demo Light Sources:**
  * **Furnace:** Warm pulsing light.
  * **Redstone:** Dim reddish light.
  * **Flashlight:** Light attached to the player's camera.

### Camera and Rendering

* **Orbital Camera:** Camera system controlled by mouse dragging. It allows orbiting and inspecting the scene from different angles.
* **Texturing:** Loading and mapping of Minecraft-style textures.

### Controls

* Mouse to rotate the camera
* `ESC` to exit  
* `F` to toggle furnace light
* `C` to toggle camera light
* `V` to toggle redstone light
* `-> / <-` (Arrows) to move the minecart

---

## Dependencies

This project is built with **CMake** and requires the following libraries:

* **OpenGL 3.3+ Core Profile**
* **GLFW** – Window creation and input handling  
* **GLAD** – OpenGL function loading  
* **GLM** – 3D Mathematics  
* **STB Image** – Image and texture loading  

## Compilation

```bash
cmake .
make
./gl-scrapbook
```

### Textures
The textures used in this project are property of Mojang Studios ©. They are included for educational purposes only. If removal is necessary for copyright reasons, they can be deleted without issue.

## References and Credits
This project was developed following the educational resources from [LearnOpenGL.com](https://learnopengl.com/).

* The initial GLFW setup and the base structure of the `Camera` class follow the methodology of their tutorials.

* The code has been adapted and extended to implement the specific logic of this scene (lighting of specific objects, input management, and custom shaders).