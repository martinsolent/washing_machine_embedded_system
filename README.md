# Washing Machine Embedded System

An interactive teaching resource that shows how an everyday washing machine works as an embedded system. Students can explore the parts of the machine, see how its sensors and actuators connect to a microcontroller, and run a wash cycle to watch the system make decisions as it goes.

**Try it:** [martinsolent.github.io/washing_machine_embedded_system](https://martinsolent.github.io/washing_machine_embedded_system/)

![The resource mid-cycle: the washing machine drawing on the left and the control system on the right, with the active sensors and actuators lit up](assets/screenshot.png)

**Watch it first:** the [about page](https://martinsolent.github.io/washing_machine_embedded_system/about.html) has a short trailer and a one-minute captioned walkthrough. You can also open the videos directly: [trailer](assets/promo.mp4) and [walkthrough](assets/walkthrough.mp4).

## Why it's here

Embedded systems can feel abstract when they're taught as block diagrams on a slide. Nearly everyone has used a washing machine, though, and most people have a rough idea of what it does: fill, heat, wash, drain, spin. That makes it a good way in. The resource takes something students already know and shows them the inputs, decisions and outputs behind it.

It was made for undergraduate computing students, particularly for systems analysis and design, but it works for anyone getting started with embedded systems, sensors and control.

## What students can do

- **Explore the machine.** Tap a numbered part on the drawing to find out what it does and which parts of the control system it's linked to. Tapping a block in the control diagram works the other way round.
- **Run a wash cycle.** Step through a 40°C wash and watch signals travel from the sensors to the microcontroller and out to the motor, heater, pump and valves.
- **Break a sensor.** Switch a sensor off and run the cycle again. The page shows what the controller thinks is happening next to what is really happening, and how the machine reacts, whether it stops with an error code or carries on regardless.

## Ways to use it in teaching

- **Lecture demo.** Run the cycle on screen and pause at each step to ask what the machine is waiting for before it can move on.
- **Prediction task.** Before failing a sensor, ask students to predict what will go wrong. Then run it and compare.
- **Seminar discussion.** Use the prompts at the bottom of the page, such as the difference between closed-loop and open-loop control, or why the heavy parts run on mains power while the microcontroller doesn't.
- **Independent study.** Share the link so students can explore in their own time, on a laptop or a phone.
- **Lead-in to modelling.** Use the cycle as a starting point for drawing a UML state machine diagram or a context diagram of the system.

## Using it

Open the link in any modern browser. Nothing needs installing and there's no sign-in. It works on desktop, tablet and phone, and it can be linked from Moodle or embedded in another web page.
