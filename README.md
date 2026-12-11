#SEWING TOOLS DEMO
Name: Jess
Student Number: C24453362
Class group: 

TU984/3


https://github.com/user-attachments/assets/6661b393-c9be-43e2-8d1f-a71f27c2285b
 (had to compress video sorry >.<

An XR demo showing off different sewing tools. Includes 3D models made entirely by me :)

Use grab to pick up and inspect the different sewing tools.
Read the descriptions on each table.
Figure out where each sewing tool goes, and learn its purpose.
A tool is in the right spot once it snaps into place!

Use the left stick to walk around and the right stick to turn
Turn your head to look around

The project works using the Godot XR-Tools asset. This allows for xr development in godot.
The player scene holds the xr camera and hand controls. Using the Quest controllers, the left stick allows movement,
while the right stick allows camera controls. Both hands have the ability to grab objects. The player body
contains a collision object, to stop the player from walking through any tables or objects. 
<img width="343" height="367" alt="image" src="https://github.com/user-attachments/assets/b7ca7346-7c56-4abc-a8a4-c6d064407f3f" />

The table assets contain dedicated snap zones, telling the game which items can be placed there 
<img width="352" height="242" alt="image" src="https://github.com/user-attachments/assets/27daedae-9c32-46e5-bba7-d734f99824a6" />

This snap zone shows that only items in the "thread" group will snap to the table, and a sound will play when it happens.
<img width="361" height="271" alt="image" src="https://github.com/user-attachments/assets/69facfab-1a14-4608-aab0-6dc7248a44e3" />

Additionally, each object is instantiated from the xr-tools "pickable" scene, with the mesh replaced by one of my own models.
Each object also has a left and right hand grab point, to make the pickup feel a bit more realistic.
<img width="343" height="137" alt="image" src="https://github.com/user-attachments/assets/463b95a4-c489-4adf-86a5-d455f468f0e6" />

Each 3D model was made by me in blender. I exported them as .glb files. After importing them to godot,
I added each model to its own scene to get the mesh from each model. I then used this mesh as a replacement
for the pickable object mesh.

IN THIS PROJECT I USED

Godot XR Tools for Godot 4 (https://godotengine.org/asset-library/asset/1698)
Godot Open XR Vendors Plugin (Godot asset store)
Sound effect from Freesound
Music from Nintendo New Style Boutique - Composed by Toshiyuki Sudo, Asuka Ito, Daisuke Shiiba. 
Steam VR/Steam Link
Quest 3s
All 3D models made and textured by me :))

I am most proud of the 3D models in the assignment,
as I spent a long time working on them.
<img width="1056" height="635" alt="image" src="https://github.com/user-attachments/assets/a1fe3c37-d344-42ca-b480-3039f4e36ce5" />


I learned how to set up the basics of XR in Godot, and how to
run a Godot project on a VR headset. 



# XR 26 Class Assignment

For my project, I want to teach the user the basics of sewing!

This will include learning about basic sewing tools and simple stitches.
To do this, I will use hand tracking to mimic the holding of tools.
Upon picking up a tool, the pop-up will appear, telling the player what the item is and what it is used for. 
Additionally, the player will have a book of stitches to choose from, containing instructions on how to complete the stitch. 
After selecting a stitch, the player must hold the needle in the xr space, and guide it through the correct spot on the fabric to sew. 
After finishing a row of one stitch, it will be marked as "learned"
This forces the player to do one stitch multiple times, learning through repetitive action.
The stitch book will also teach the player about when to use certain stitches; whether they are functional and strong, or mainly for decoration and detail.

The tools in the game will include :
 - different needle types
 - fabrics
 - thread types
 - scissors
 - pins
 - pin cushions
 - needle threaders
 - stitch rippers
 - thimbles
 - safety pins
 - buttons
   
The stitches will include :
 - running stitch
 - back stitch
 - whip stitch
 - blanket stitch
 - cross stitch
 - chain stitch
 - ladder stitch

To create the project I will use the Godó Hands project as a base, as I want to have hand tracking and interactions in my game. 
I will also use Godot XR Tools, as well as the xr25 and xr26 repos.

I will be working solo on this project.
