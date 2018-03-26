Class for the helicopter object. The helicopter is one of the entities the police is using to pursue the player. It has no interaction with map geography, but it can beat the player if it stays on top of the user's car for more than 2 seconds. The methods relative to this class are the following:

## Initialization

Initializes position and movement parameters, such as angle, speed, center of .rect sprite, etc.

## Follow

Changes position on map geography based on the distance vector between the helicopter and the player.

## Update Position

Updates object position and rotation on map geography after _follow()_ is executed.