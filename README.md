<a href="https://yamin-osman.github.io/Portfolio/"><img src="img/banner.svg" width="100%" alt="Hey, I'm Yamin. I write firmware for a solar car, and I'm building a CPU to figure out how computers work."></a>

I'm a first-year engineering student at McMaster, and I'm on the firmware team for our solar car. Working on embedded systems is my dream, so most of what's on here is me learning how stuff works by building it.

**Looking for a Summer 2027 internship (May to August) in firmware, hardware or validation.** If you have something, I'd love to hear about it.

**[Portfolio](https://yamin-osman.github.io/Portfolio/)** &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/yamin-osman)** &nbsp;·&nbsp; **[yaminosman880@gmail.com](mailto:yaminosman880@gmail.com)**

## Stuff I've built

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Yamin-Osman/riscv-cpu"><img src="img/riscv.jpg" alt="Diagram of the CPU"></a>
<h3><a href="https://github.com/Yamin-Osman/riscv-cpu">RISC-V CPU</a></h3>
A processor from scratch in Verilog. It runs all 40 base instructions, and its first C program sorted a list of numbers and got it right. 115 checks, all in simulation so far.
</td>
<td width="50%" valign="top">
<a href="https://yamin-osman.github.io/Portfolio/#p-dib-port"><img src="img/dib.jpg" alt="Diagram of the driver interface board"></a>
<h3><a href="https://yamin-osman.github.io/Portfolio/#p-dib-port">Solar car driver interface board</a></h3>
The board that reads everything the driver touches. I'm moving its firmware from Arduino to ESP-IDF, and it's passing 24 tests before the new boards even show up. The code is the team's, so this goes to my write-up.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Yamin-Osman/Gesture-Glove"><img src="img/glove.jpg" alt="Early prototype of the glove"></a>
<h3><a href="https://github.com/Yamin-Osman/Gesture-Glove">Gesture glove mouse</a></h3>
A glove that's also a USB mouse. You tilt your hand to move the cursor, and yes, I've played chess with it. It runs on <a href="https://github.com/Yamin-Osman/BareMetalI2C">an I2C driver I wrote from the datasheet</a>.
</td>
<td width="50%" valign="top">
<a href="https://yamin-osman.github.io/Portfolio/#p-end-effector"><img src="img/gripper.jpg" alt="The 3D-printed gripper"></a>
<h3><a href="https://yamin-osman.github.io/Portfolio/#p-end-effector">Warehouse robot gripper</a></h3>
Five of us built one gripper that had to pick up everything from a sponge to a bowl and weigh under 100 g. On demo day it packed all six objects.
</td>
</tr>
</table>

There's also [a rig that tests ESP32 firmware with nothing plugged in](https://github.com/Yamin-Osman/esp32-qemu-sil), which is what the solar car testing grew out of.

## Right now

- Getting my CPU through the official RISC-V tests, because so far it's only passed mine
- Fixing what came up in my solar car code review, then testing on the real boards in January
- Building a sensor with Engineers Without Borders that turns things off when a room's empty

**What I use:** C, C++, ESP-IDF, FreeRTOS, CAN, SPI, I2C, Verilog, Python, Git
