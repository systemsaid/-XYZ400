## What this is:
This is a repo born strictly out of playing with my printers and being tired of remembering the last time I backed up a config, which config was the twitchy one, and finding the threshold for those protection diodes..... Oops.

If you have a trident-style core-xy printer, these docs might be helpful or interesting.

## What this isn't:
A reliable reference for others to build on.  I'm a hardware nerd and automation engineer first, so I am prone to breaking software things in ways I won't notice or care about.

## For the printer nerds:

- Control:
  - Mainboard: BTT M8P v1.0
    - Raspberry Pi CM4
      - Debian Trixie server x64
      - Klipper and Mainsail via KIAUH
    - TMC5160 stepper drivers
    - 24VDC main power
    - 48VDC motor power
    - 120VAC bed heater, via SSR
  - Toolhead control:
    - BTT EBB42 V1.2

A 'Trident style' printer has a bed that moves in Z (up and down), which is supported at the front two corners and the center-back.  Three screw and rail units = trident.  I find them to be eaiser to manage and level because I can set the rear height as the datum and bring the front corners to match.  Pretty simple, with no bed screws to curse at or weird 4-poster deflection oddities.

<img width="309" height="351" alt="image" src="https://github.com/user-attachments/assets/89dd7c04-6023-4192-b07f-ffa67e5763cf" />

Core-XY is a kinematics arrangement that seems to be popular in newer 3d printers, pushing out cartesian printers even at the inexpensive end of the spectrum. The Core-XY system has the advantage of creating high-speed, highly repeatable motion in the x and y axes with two motors working together, instead of working independently.


<img width="384" height="305" alt="image" src="https://github.com/user-attachments/assets/344448d6-ea29-4407-98fc-aa60ea81a779" />

From this longer article on core-XY designs: https://3ddistributed.com/corexy-3d-printer/corexy-kinematics/
