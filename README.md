# CS-330 Computational Graphics and Visualization

This repository holds my final project for CS-330, a 3D scene built in C++ and OpenGL. The scene recreates a few everyday items from my house (my dog Niko's food bowl on its wooden stand, his rope pull toy, a rubber mallet, and a coffee mug) using basic shapes, textures, Phong lighting, and a camera you can move around with the keyboard and mouse.

## How do I approach designing software?

This project definitely helped me get better at breaking a big idea down into smaller pieces. Before I wrote any code, I took pictures of the real objects and figured out which basic shapes each one could be built from, like a cylinder and a torus for the mug or two crossed boxes and a cylinder for the bowl and stand. That planning step made the rest of the project a lot easier because I already knew what I was building before I started. As far as future work goes, I can see that same approach working on pretty much anything, since planning out the parts first and then building them one at a time keeps a project from getting overwhelming.

## How do I approach developing programs?

I developed the scene one piece at a time and tested it after every change, which was honestly the only way to keep track of what was working. Iteration was a big part of it, because a lot of things didn't look right on the first try and I had to adjust positions, sizes, and lighting values over and over until they did. One of the biggest lessons came when I first turned on the lighting and the whole screen went black, and I eventually figured out the light names in my code didn't match the names the shader was expecting. Over the milestones my code also went from everything living in one long function to being split into separate functions for each object, along with ones for the textures, materials, and lights, which made it way easier to read and fix.

## How can computer science help me in reaching my goals?

Even though my goal is to work in cloud engineering, this course gave me a better understanding of how graphics actually work behind the scenes. Cloud providers rent out powerful GPU servers for rendering, simulations, and visualizations, so knowing what's going on with that kind of work would help me support it. In school, the problem solving and debugging from this project will carry over into my other programming courses, and professionally, visualization is a big part of making data easier to understand, which is something I can see myself using no matter where I end up.
