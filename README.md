# voidboard
custom esp32 devboard with extensive power management and a built-in IMU

<img width="604" height="539" alt="Screenshot 2026-04-27 at 11 58 10 pm" src="https://github.com/user-attachments/assets/23cf28b8-68fb-480e-a174-623e68217733" />

# why I made this

I needed devboards for some of my projects that would benefit from extensive power management, and rlly wanted to make the starter project but it was too expensive, so I decided to completely overhaul it and make my own from scratch, in the process creating this.

# what it is

it is a devboard based on the esp32-s3 wroom mini 1, a module containing the s3 SoC as well as flash, a clock and an antenna (routing the antenna was the only reason I didnt go with a bare SoC and the rest of the components). I added extensive PD, including a usb c port for PD and data, an in-built battery connector with different ICs to switch between them for power, and also an IC to tell battery charge. it has a white indicator LED in the center (one of the best things on the board) with a sich void portal thingy around it as silkscreen art which I drew in like 20 mins in procreate.

<img width="411" height="711" alt="Screenshot 2026-04-27 at 11 58 39 pm" src="https://github.com/user-attachments/assets/5e38cd81-0a2a-4dbb-b693-e1954f394062" />

JLPCB order is 97 usd, BOM is as a csv (md coming later) and is just the parts on the devboard. I am ordering PCBA with the smaller ICs I cannot hand solder and will likely just solder the pins and some of the larger ICs (the wroom module/0402 caps/resistors/IMU/smaller ICs are too small/complicated to solder by hand)
