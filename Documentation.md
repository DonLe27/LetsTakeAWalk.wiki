### Installation and Workflow
https://docs.google.com/document/d/1rv3udoNkd7chzT9CftV121htS6r8RA4K9aCDctQpDj8/edit?usp=sharing

## Project Structure
### Gameplay Scene
The Gameplay scene contains 9 prefabs (ex. Part02), each of which has a Transform to represent the anchor point and a ScenePartLoader script. The script is responsible for detecting when the player is within a certain distance of the anchor point. When the player is near the anchor point, the script additively loads the corresponding Part0* scene. 

## Features
### Kayak
1. Copy the material from the Low Poly Modular Terrain and add it to the _Project/Features/Kayak
2. Change the copied material's shader to the ColorSpreader shader. 
3. Drag and drop both the new material and the ColorSpread.cs script on to affected terrains.
4. Change the center point and trigger distance in the ColorSpread.cs script. 
