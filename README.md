# Network Tank Arena

Network Tank Arena - Speed boost
Linnea Lindgren, Futuregames
Unreal Engine 5.7.4, my work is on the branch LinneaLindgren

This is built on CalleFreme's Network Tank Arena starter. These were included in the starter:
- tanks
- movement
- shooting
- the basic networking

What I added:
-  speed boost that you can pick up.

What it does:
When a tank drives into the item it disappears for both players, but only the tank that took it gets faster. 
After 5 seconds it slows down again. I also changed the size and material on the projectile and made a grass material.

The server spawns the item and it's replicated, so both players can see it. 
The overlap check only runs on the server, so a client can't give itself a boost. 
When someone picks it up the server destroys the item, and then it's gone for the client too. 
The speed itself isn't replicated. It doesn't have to be, since the server is the one moving the tanks
and the clients just get the new positions.

Most of the code is in SpeedBoost and TankPawn. The spawning is in TankGameMode.

To run it:
- clone the repo (don't download the zip, the assets use Git LFS)
- switch to my branch. 
- open NetworkTankArena.uproject
- build if it asks, and open TestMap. 
- Set number of players to 2 and net mode to Play As Listen Server
- press play and drive into the item. 
- W/S to drive, A/D to turn
- aim with the mouse and left click to shoot.

Network test: I tested with [WRITE LATENCY / PACKET LOSS HERE]. What happened was [WRITE WHAT YOU SAW HERE].

Things that could be better: the item doesn't respawn after you take it, and the boost only works forwards, not in reverse. 
There is no prediction, so with high latency the client sees the pickup and the boost a bit late.