# Description

Animating foliage can be a complex task in game development and there is a number of different approaches to such a task. Some of them include giving an animation to each object, other use GPU instancing. To keep production time, visual appeal, and most importantly, performance at reasonable level, GPU instancing is widely used to to animate large quantities of foliage. This is the technique I chose to explore and test it's performance here.

# Implementation

Project is crated in 2D, using the Godot game engine and making use of MultiMeshInstance2D. Foliage consists of only grass, each grass blade is a separate instance of a mesh. Wind is a noise texture scrolling through the world and displacing grass meshes accordingly. Each grass blade bends in shape of quadratic function, depending on wind strength at given time at that point. Color of the blades also shits slightly depending on wind. The wind texture is a variation of cellular noise with a few octaves and domain warping. 

# Comparing mesh complexity vs performance and visual appeal