# Description

Animating foliage can be a complex task in game development and there is a number of different approaches to such a task. Some of them include giving an animation to each object, other use GPU instancing. To keep production time, visual appeal, and most importantly, performance at reasonable level, GPU instancing is widely used to to animate large quantities of foliage. This is the technique I chose to explore and test it’s performance here.

# Implementation

Project is crated in 2D, using the Godot game engine and making use of MultiMeshInstance2D. Foliage consists of only grass, each grass blade is a separate instance of a mesh. Wind is a noise texture scrolling through the world and displacing grass meshes accordingly. Each grass blade bends in shape of quadratic function, depending on wind strength at given time at that point. Color of the blades also shits slightly depending on wind, grass blades squash a bit as well. The wind texture is a variation of cellular noise with a few octaves and domain warping. Grass blades do not use a texture, instead have a slight gradient to them, also applied by the shader. Shader allows to adjust wind direction, speed, frequency, winds affect on vertical and horizontal aspect of grass movement and more.

# Comparing mesh complexity vs performance and visual appeal
| Vertex count per grass blade  | Image |
|---|---|
| 3 | ![image](https://github.com/Seventyy/CMGT_advenced_tools/assets/48164890/2e8f8a9a-c6e4-4c03-8d9b-8ed9f78200ff) |
| 5 | ![image](https://github.com/Seventyy/CMGT_advenced_tools/assets/48164890/65ecb50d-302e-4302-bb5b-a55b68b367a5) |
| 9 | ![image](https://github.com/Seventyy/CMGT_advenced_tools/assets/48164890/025d5aad-b221-4d30-a265-c8e9484a5287) |
| 17| ![image](https://github.com/Seventyy/CMGT_advenced_tools/assets/48164890/2121d87d-6a3d-4013-802d-da858f8d5ea9) |
| 33 | ![image](https://github.com/Seventyy/CMGT_advenced_tools/assets/48164890/2427c10b-a51b-467f-b4a1-5573f478f7d3) |
| 65 | ![image](https://github.com/Seventyy/CMGT_advenced_tools/assets/48164890/7ace9e11-5aa9-4fbd-82e0-76ae77053c75) |
| 129 | ![image](https://github.com/Seventyy/CMGT_advenced_tools/assets/48164890/cfede41f-2067-4794-b498-4e2b92adbde4) |
