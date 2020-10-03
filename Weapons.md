Weapons are what the player will be controlling in the game. 

## Blueprint
An abstract blueprint of a weapon.<br />
![Abstraction](https://github.com/covector/piVot/blob/master/abstract.png)<br />
A - Pivot 1<br />
B - Pivot 2<br />
C - Vulnerable Hitbox<br />
D - Invulnerable Hitbox<br />

## Hitbox
There are 2 hitbox for each weapon: Vulnerable and Invulnerable hitbox.<br />
Hitbox sizes vary across different weapon skins.<br />
The player dies if an enemy enters the vulnerable hitbox.<br />
The invulnerable hitbox kills enemies and also collects coins.<br />
Both hitbox is responsible for wall collision detection.
 
## Wall Collision
Weapons will rotate about one of its pivots at a constant angular speed.<br />
Weapons will not change its direction of rotation unless it collides with the wall.<br />
When a weapon collides with the wall, it will bounce and start rotating in the opposite direction.

## Player Control
The player basically has 2 things to control: The pivot change and the ability activation.<br />
### Pivot Change
Default hotkey: X<br />
Use: Toggles between the two pivot for the weapon to rotate about.
### Ability Activation
Default hotkey: Z<br />
Use: Activate ability of the weapon. Depending on the weapon, you either hold the hotkey or just press once.<br />
Ability Activation Method: [Tap](https://github.com/covector/piVot/wiki/Ability-Activation-Method#:~:text=tap,gun) (press the hotkey once) or [Hold](https://github.com/covector/piVot/wiki/Ability-Activation-Method#:~:text=hold,rocket) (hold the hotkey)

## Skin
Weapon Skins can be bought and selected in the shop.
### Skin List
|Name|Preview|
|:-:|:-:|
|[Default](https://github.com/covector/piVot/wiki/Default-Skin)|<img src="https://github.com/covector/piVot/blob/master/Assets/Sprites/Default.png" width="70px" />|
|[Double](https://github.com/covector/piVot/wiki/Double-Skin)|<img src="https://github.com/covector/piVot/blob/master/Assets/Sprites/Double.png" width="70px" />|
|[Gun](https://github.com/covector/piVot/wiki/Gun-Skin)|<img src="https://github.com/covector/piVot/blob/master/Assets/Sprites/Gun.png" width="70px" />|
|[Rocket](https://github.com/covector/piVot/wiki/Rocket-Skin)|<img src="https://github.com/covector/piVot/blob/master/Assets/Sprites/Rocket.png" width="70px" />|