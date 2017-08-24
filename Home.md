Welcome to the wallclock wiki!

[![Timelapse of wallclock](https://img.youtube.com/vi/IfROh0iV9Y4/0.jpg)](https://www.youtube.com/watch?v=IfROh0iV9Y4 "Timelapse of wallclock")

My wallclock is a clock made of a 120cm wooden hoop with Neopixel LED lights mounted on the back. One LED on each second on the clock. The LEDs illuminate the wall behind the wooden hoop, which is mounted about 10cm out from the wall.

The wooden hoop is cut out of some surplus wood panelling i purchased at my local hardware store, but many different materials would do just as well. For practical reasons I cut the hoop out of two pieces of wood panelling, and later mounted the two pieces together using a couple of metal plates. This is inelegant but not noticeable where I've hung the clock. Cutting the whole clock out of a single board of plywood is possible, but not very practical, since the hoop is prone to cracking or breaking while handled. I used a diameter of 120 cm for the whole clock and around 5 cm for the actual hoop. Alternate sizes are just as easy to make, just make sure that the hoop is big enough that the neopixel pads don't overlap, making connecting them difficult.

An alternate solution could be to 3D print the clock in 12 equal sections with a snapping mechanism to mount each to the other.

![](https://mberntsen.com/pictures/github/Photo-2017-08-24-19-24-18_1904.JPG)

I chose to drill holes at each hour position, and turn the LEDs mounted at those positions around, facing away from the wall. This makes the clock much easier to read, but I feel it is a compromise ecstatically. You may want to try assembling the clock without the holes initially to evaluate how it looks, but the code makes some assumptions about this in regards to LED intensity.

![](https://mberntsen.com/pictures/github/Photo-2017-08-24-19-56-39_1909.JPG)
![](https://mberntsen.com/pictures/github/Photo-2017-08-24-19-56-50_1910.JPG)

Mounting the clock to the wall can be done in several ways, just ensure that you have enough space between the hoop and the wall to spread out the light from the LEDs. About 10 cm worked nicely for me, but results may vary depending on your wall colour. I chose to use a few large screws on the back of the hoop as spacers, and then mounted the hoop in the ceiling using white sowing thread.

All the electronics were purchased from [Adafruit](http://adafruit.com). I used [Adafruit NeoPixel Digital RGB LED Strip - White 30 LED - WHITE](https://www.adafruit.com/product/1376) and [Particle Photon](https://www.adafruit.com/product/2722) to control them. For power I used a regular iPhone charger, but any 5V source would do I think.

I used Particles own online development environment to program the Photon. I used two libraries, "neopixel" and "SparkTime", which help address the neopixels and contact the NTP time servers respectively. The "SparkTime" library is a convenient way to get the time, and the Particle Photons wifi capability makes it easy to program a constantly updating time to set the neopixels with.

![](https://mberntsen.com/pictures/github/Photo-2017-08-24-19-24-25_1905.JPG)
![](https://mberntsen.com/pictures/github/Photo-2017-08-24-19-24-31_1906.JPG)

Mounting and soldering each neopixel is by far the most time consuming part of this project. I used two sided tape to fasten the neopixels, and wires to connect each neopixel to the next. This was cumbersome, so using something like a liquid solder or solder paste could save you a lot of time. Since each hour neopixel is flipped, you'll need to use at least one isolated wire to cross paths on each side of the flipped neopixel. If you do choose to use wires to connect the neopixels, try to use a flexible wire. I used too stiff wire, which made soldering more difficult and caused breaks later due to wire tension.

I chose to have the first neopixel in the neopixel strip to be mounted in the 1 second position, so my code takes this into account, so that LED address 0 is in position 1 of 60. Mounting the first neopixel in the 12 o'clock position might simplify the code a little.