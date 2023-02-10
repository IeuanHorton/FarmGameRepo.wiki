# Design Document

For any design choices not already listed here feel free to either utilize what [Stardew Valley](https://www.stardewvalley.net/) already has or reach out to [Ieuan](mailto:Hortonieuan@gmail.com).

## The Camera

* Use the 2D camera within Unity
* The camera should follow the player but not go beyond any bounds set by the world map
  * Don’t have the camera be hard-locked to the player but instead allow the player to move a bit before the camera starts trailing
* The camera is at a bird's eye view so it is not 100% topdown graphically.
* This means the side of objects (mainly the front) can be seen by the camera.

## Movement

* The player moves around on a 2D Plane
* The player should not snap to a tile, the movement should be free-flowing