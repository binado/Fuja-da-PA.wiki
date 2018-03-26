# Player Class

The Player Class concentrates all the methods that act directly on a player object. These methods were divided in the following categories:

***
## Initialization

Initialization of the player object. Sets up position and movement parameters, as well as auxiliary variables to assist in keyboard input implementation.

***
## Handle Event

Changes the state of the auxiliary variables declared in _Initialization_ depending on keyboard presses by the user.

***
## Move

Attributes a new position to the player object based on the auxiliary variables modified in _Handle Event._ Accounts for changes in direction and angle of movement, as well as the speed multiplier that depends on the map geography.

***
## Update

Updates sprite's position and rotation after move() is executed.