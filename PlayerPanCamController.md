Camera will rotate when the mouse is on the edges of the screen. Pans around the room.

# Instructions
Moving your mouse to the edges of the screen will rotate the camera to look around.

# Variables

### Public
Horizontal_rot_speed: Affects how fast the camera rotates to look left and right.

Vertical_rot_speed: Affects how fast the camera rotates to look up and down.

Invert_y: If set to true, then moving your mouse down makes the camera look up. 

Width_section_size: How much of the screen is used for panning in a horizontal direction. When set to 5, one-fifth of the screen will be used to pan left, and another one-fifth will be used to pan right. This means, horizontally, there is only three-fifths of the screen left that won't manipulate the camera.

Height_section_size: How much of the screen is used for panning in a vertical direction. When set to 5, one-fifth of the screen will be used to pan down, and another one-fifth will be used to pan up. This means, vertically, there is only three-fifths of the screen left that won't manipulate the camera.

### Serialized
State: What state the camera is in. When "Locked", the cursor cannot escape the game window (when built out).

