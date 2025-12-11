# Requirement 2: Player Shooting & Collision Detection

Description: 
Player can shoot multiple bullets continuously.  
Collision detection destroys aliens when hit.  
Player loses a life and respawns when hit.

Implementation:
- Multiple bullets supported using a list  
- Collision detected using rectangle overlap (`pygame.Rect`)  
- Player respawns at starting position after losing a life

Testing:  
- Verified bullets hit aliens correctly  
- Verified multiple bullets can fire simultaneously  
- Verified player respawns and loses lives correctly

