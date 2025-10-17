Klipper Architecture:

Klipper is a 3D printer firmware that splits its work between two main parts — a Host system (like a Raspberry Pi) and a Microcontroller Unit (MCU) (like an STM32).
The main idea is to combine the high computing power of the Host with the precise timing control of the MCU.
The Host runs all the heavy logic like G-code interpretation and motion planning, while the MCU focuses only on generating accurate step signals for the motors.
This separation makes the system faster, more flexible, and easier to update without changing the hardware firmware frequently.

Host (Single Board Computer):

The Host side runs on Linux and executes Python scripts that control the printer’s logic.
It takes G-code commands from the user and converts them into small, time-stamped “movement packets.”
These packets describe exactly when and how each stepper motor should move.
The Host then sends these pre-scheduled commands to the MCU over a serial or USB connection.
Important modules on the Host side include:

klippy.py – The main entry point that starts the firmware logic.

motion.py – Handles path planning and acceleration.

kinematics/ – Implements different motion systems (like Cartesian, CoreXY, etc.).

Microcontroller (MCU):

The MCU runs the low-level C firmware that directly controls the hardware pins.
It receives commands from the Host, decodes them, and executes them at precise times using timers and interrupts.
For example, if the Host sends a packet saying “move motor A 200 steps over 2 seconds,” the MCU will ensure those pulses are perfectly timed.
This real-time control ensures smooth motor motion even if the Host briefly slows down.
Important MCU files include:

src/stepper.c – Responsible for generating step pulses.

src/sched.c – Schedules timed events.

src/command.c – Parses and executes incoming commands.

Communication Between Host and MCU:

The Host and MCU communicate using a binary protocol over a serial, USB, or CAN connection.
Commands like config_stepper, queue_step, and get_position are used to synchronize motion and timing.
The Host sends all required motion data ahead of time so the MCU never needs to “think” during printing — it just follows the schedule.
This design makes Klipper deterministic (predictable timing) and highly responsive.