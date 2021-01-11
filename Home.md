# echʘlab Chuck

<p align="center"><img src="/echopen-foundation/echolab_chuck/blob/main/look@me.jpg" alt="Project picture" width="30%" /></p>

For most experiments we need to accurately maintain the transducers in a water-filled tank. So we started our experiments with water-resistant double-sided adhesive or Blu Tack (a reusable putty-like pressure-sensitive adhesive).
It is now time to design a more accurate and reusable clamp system. The idea is to create a clamp with 3D resin printing on which we can screw a metal sphere that we can hold on the wall of the container thanks to a magnet. The sphere will allow the transducer to be oriented in all directions.
And of course the system will have to be as simple and economical as possible ... which will prove to be quite complicated!
<p align="center"><img src="/echopen-foundation/echolab_chuck/blob/main/docs/schematic.drawio.png" alt="Project picture" width="50%" /></p>

# To Start, some failures...

|   |   |   |
|---|---|---|
| ![thingiverse_chuck](/echopen-foundation/echolab_chuck/blob/main/mechanics/thingiverse_chuck/look@me.jpg)  | ![thingiverse_chuck](/echopen-foundation/echolab_chuck/blob/main/docs/img/20201206_131354.jpg)  | A very well designed model from https://www.thingiverse.com/thing:2670620 but a little too oversized for our needs, too heavy and complicated to realize.  Sources : [Github](https://github.com/echopen-foundation/echolab_chuck/tree/main/mechanics/thingiverse_chuck)|
| ![clamp_threaded](/echopen-foundation/echolab_chuck/blob/main/mechanics/clamp_threaded/look@me.jpg)  | ![clamp_threaded](/echopen-foundation/echolab_chuck/blob/main/docs/img/20201208_103710.jpg)  | This clamp is simple but the pinch does not work very well because the thread is cylindrical and should have been conical. We observe a pivoting of the jaws in contact with the transducer that tends to eject it when clamping. Moreover this model is light but rather bulky. Sources : [Github](https://github.com/echopen-foundation/echolab_chuck/tree/main/mechanics/clamp_threaded)|
| ![clamp](/echopen-foundation/echolab_chuck/blob/main/mechanics/clamp/look@me.jpg)  | ![clamp](/echopen-foundation/echolab_chuck/blob/main/docs/img/IMG_20210109_193054.jpg)  | This clamp adds a helical ring which ensures the clamping in 1/3 of turn. We also have a system of double blades that form a parallelogram avoiding the rotation of the jaws but unfortunately the constraints are very important on these spring blades which tend to break quickly.  Sources : [Github](https://github.com/echopen-foundation/echolab_chuck/tree/main/mechanics/clamp)|
| ![flat_clamp](/echopen-foundation/echolab_chuck/blob/main/mechanics/flat_clamp/look@me.jpg)  | ![clamp](/echopen-foundation/echolab_chuck/blob/main/docs/img/20201214_153558.jpg)  | With this system we replace with radial spring blades to have something more compact and lighter. Still having problems with the clamping ring that deforms the jaws irregularly when it is turned to clamp the transducer. On the other hand, the ball and magnet system is interesting (the clamp remains so light)..  Sources : [Github](https://github.com/echopen-foundation/echolab_chuck/tree/main/mechanics/flat_clamp)|

# And the winner is ...
For the moment ...

<p align="center"><img src="/echopen-foundation/echolab_chuck/blob/main/mechanics/clamp_simple/look@me.jpg" alt="Simple clamp" width="30%" /></p>

We have reinforced the spring blades to avoid deformation and replaced the clamping ring with a simple elastic band.

# Tools

For these models we used :
* Freecad for modeling
* Chitubox for slicing
* The 3D resin printer ([MSLA Resin 3D Printer](/echopen-foundation/echolab_home/wiki/Msla3dPrinter))
* A tough engineering resin with standard settings ([MSLA Resin 3D Printer](/echopen-foundation/echolab_home/wiki/Msla3dPrinter#SirayaBlu))
* Magnetic spherical plain bearings ([Round Screw Ball + Round Magnetic Bracket](https://www.aliexpress.com/item/32590165059.html?spm=a2g0s.9042311.0.0.1a304c4dF6IWDk))

https://github.com/echopen-foundation/echolab_chuck/wiki/Home/_edit#tools