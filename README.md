<h1 align="center">Skyhaven Airport</h1>

<p align="center">Follow a flight from gate A7 to runway 09, then see what happens to the suitcase you checked in.</p>

<p align="center"><a href="https://djordje3002.github.io/Skyhaven-Demo/"><strong>Explore the airport ↗</strong></a> &nbsp; · &nbsp; React · Three.js · WebGL 2</p>

[![Skyhaven jet at gate A7 with the terminal and ground crew in view](./sky-Apron.png)](https://djordje3002.github.io/Skyhaven-Demo/)

## Two ways through the terminal

**From the cockpit** — Open **Flight board** and choose SH 218 to watch the departure for Lisbon. Then replay SA 219 on final approach. Switch to dusk to see the runway lights come on.

**From the conveyor belt** — Open **Track bag** and follow the striped red suitcase through check-in, sorting and reclaim. Pick a scan to jump to the corresponding view.

| Baggage sorting | Gate A7 at dusk |
| :--- | :--- |
| ![A striped red suitcase moves through the sorting belts](./sky-Baggage.png) | ![Apron lights at dusk](./sky-dusk.png) |

## Building the miniature

React runs the tour controls while Three.js loads separately. Repeated parts share geometry through instancing. Canvas textures give the aircraft their liveries. As the camera follows a plane or moves indoors, the renderer projects inspection markers onto the screen and cuts away obstructing walls.

Flight tests sample both legs every 10 milliseconds to check the order of takeoff and landing events.

**Controls** · Select **Start tour** for all six stops, or use the arrow keys. Drag to orbit, pinch or scroll to zoom, and select a **+** to inspect a detail. Press **F** to hide the interface. Reduced motion pauses the default animation.

This repository hosts the static WebGL 2 build. Flights and bag scans are fictional, with compressed travel times and no live feeds. Built with Vite, React, Three.js, Lucide and Manrope.

[Open the live demo ↗](https://djordje3002.github.io/Skyhaven-Demo/) · [More interactive projects](https://github.com/Djordje3002#03--creative-development--3d)
