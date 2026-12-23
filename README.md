<p>
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="hangar-still.jpg">
  <img src="hangar.webp" width="100%" alt="Kevin Russel, painted across a dark hangar wall. A quadcopter snaps together piece by piece, the lights come on, and it lifts off.">
</picture>
</p>

I first learned to code on an iPod. These days I write software that lets me fly a drone by pinching two fingers together.

I’m an Honours Computer Science student at **Western University**, graduating in May 2027. I spent 16 months at **Psycraft** building ROS tools and cloud infrastructure for robotics simulations.

## Flying with a pinch

<p>
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="pinch-still.jpg">
  <img src="pinch.webp" width="100%" alt="Left: a tracked hand drawn in white lines, with the gap between thumb and index finger measured. Middle: a throttle gauge. Right: a drone taking off, climbing, descending and landing to match.">
</picture>
</p>

The hand is mine, redrawn from my tracker’s output. The drone is a render flying the same commands.

A webcam scores the gap between my thumb and index finger from 0 to 100. Fully open takes off, 40 to 60 holds, wider climbs, tighter descends, and a closed pinch lands. The [hand tracker](https://github.com/kevinrussel/MediaPipe_HandTracking) sends those commands over UDP to a [companion service](https://github.com/kevinrussel/dji_tello_drone) that flies a real DJI Tello.

## What I’m researching

If a ground station has only a few seconds to talk to a drone, can it retrieve survey data for a specific patch of land?

My thesis looks at requesting data by location with Named Data Networking and geohashes, and whether nearby relays can help when packets get lost.

## More projects

| Project | What I built |
| --- | --- |
| [Autonomous drone navigation](https://github.com/kevinrussel/uav-visual-navigation) | A simulated PX4 drone that uses OpenCV to hunt down a yellow box, flies into it, then goes looking for the next one. |
| [CribNotes](https://github.com/owenchlee/crib-notes) | A dashboard for an early-childhood program that won 2nd Best Use of Cloudinary at CommuniHacks. I built the partner, training and reporting modules with Express and PostgreSQL. |
| [MarkMyRepo](https://github.com/akarki2005/hack-the-6ix-2025) | Our Hack the 6ix team automated take-home coding tests. I built the GitHub integration that gives each candidate a private repo of their own. |
| [USplat Engine](https://github.com/ejo6/USplat-Engine) | Our Hack Western team turned video into explorable 3D scenes using Gaussian splatting. I built the Chrome extension that opens a scene directly from YouTube. |
| [gitai](https://github.com/kevinrussel/gitai) | A command-line tool that drafts a commit message from staged changes using a local model through Ollama. |

I also co-lead **Project Pinpoint**, a 15-student robotics team at Western’s [Computer Science Undergraduate Society](https://csus.csd.uwo.ca/). I coordinate the embedded software and mechanical work on a modular, 3D-printed motion platform.

## Tools I reach for

**Robotics:** Python, C++, ROS 2, PX4, Gazebo, MAVSDK, OpenCV<br>
**Web:** TypeScript, React, Next.js, Node.js, Express, PostgreSQL<br>
**Infrastructure:** Docker, Azure, Linux

## Let’s connect

I’d love to hear from people working on drones, robotics simulation, computer vision, or the web apps that tie them together. I’m open to full-time robotics and full-stack software roles starting **May 2027**.

[LinkedIn](https://www.linkedin.com/in/kevinrussel/) · [Email](mailto:kevin.russel03@outlook.com)
