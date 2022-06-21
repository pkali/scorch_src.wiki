First, what we know:
- Tanks have energy (and Ogres have layers - like onions) - at the start of 99 units
- Tanks lose energy in 3 ways:
	1. 1 unit after each shot is fired
	2. when falling (one pixel down, 1 unit, and 1 pixel to the side), 1 unit (falling diagonally eats up more energy)
	3. when a shell hits a tank or next to it - and here the amount of energy depends on the distance from the center of explosion and the type/impact force of the shell.

And now defensive weapons:
- Battery - immediately after activation increases the energy of the tank to the maximum (99 units)
- Parachute - does not protect against energy loss due to a neighboring explosion, causes no energy loss during ONE fall. After such a fall it deactivates and a new parachute must be activated.
- Strong Parachute - a parachute with its own energy  (99 units at the start), works the same way as Parachute (does not protect against neighboring explosion) except that it has its own energy resource. When tanks fall, the parachute energy is reduced first and if it reaches 0, the parachute is deactivated and the tank's energy is reduced.
- Shield - the simplest shield works exactly opposite to the Parachute, it does not protect against energy loss during the fall, but protects against the energy loss caused by the adjacent explosion. It protects only once, no matter how strong the explosion is (even if it is only a "scratch") and immediately deactivates afterwards.
- Heavy Shield - a shield with its own energy (99 units at the start), works the same way as Shield (does not protect against falling) except that it has its own energy resource. When it explodes, the shield energy is reduced first and if it reaches 0, the shield is deactivated and the tank's energy is reduced. Because of this, a tank with this type of shield can be "killed" by undermining it, because falling reduces energy of the tank, not the shield.
- Force Shield - the strongest shield - works the same way as Heavy Shield but combined with Parachute. What is important in this case is that falling does not take energy away from the shield or the tank. Only hits take energy from it.
- Auto Defense - aggressive weapon :) . It works as follows. In case of a direct hit on a tank (and shield) it causes the projectile to "bounce" in the opposite direction with the same force with which it was fired. In case of lack of wind and difference of levels, the weapon hits the tank which fired it. After such a bounce it deactivates. Due to the fact that this weapon reacts in this way only to precise hits, it is also a shield equivalent to Heavy Shield and has 99 units at the start (you will probably have to rethink this value and give a smaller one here).
- Mag Deflector - the second aggro weapon :) . In case of a direct hit on a tank (and shield), it moves the hit point randomly to the left or right side of the protected tank, but not very far, so you can get "shrapnel" with stronger weapons. Like Auto Defence, it is also a shield equivalent to Heavy Shield and has a starting value of 99 units (you will probably have to rethink this value and give it a smaller one).

Due to the different effect of MIRV weapons, Auto Defense and Mag Deflector only use the shield function when hit by this weapon.

You may have to adjust the names more to the way these weapons work, because now ... you know :)
