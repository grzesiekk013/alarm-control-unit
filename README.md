# alarm-control-unit

A DIY alarm and entrance light controller built around an ESP32-C3 Super Mini, running Tasmota with Matter and controlled from Samsung SmartThings. This repo works as a small blog, where I share what I built and what I learned along the way.

## Why I built it

I needed an alarm in my apartment, and I also wanted the light in the entrance hall to turn on automatically. A simple dusk sensor wasn't enough, because it won't turn the light on when I open the door or when there is motion.

Off-the-shelf parts would add up quickly, battery powered door sensors need regular battery changes, and I'm not a fan of Chinese cloud solutions. So I decided to make my own control unit with:

- a built-in buzzer
- a PIR motion sensor
- a door contact sensor (I considered a Hall effect sensor, but went with a cheaper cabinet style contact sensor, the kind you find in older fridges)
- a DHT11 temperature and humidity sensor
- a button
- a MOSFET output for switching the entrance light

## The journey

**Attempt 1: custom firmware in Arduino IDE.** I started writing my own code, but I quickly realized I would need to run something like ESPHome on my server and open a tunnel to the outside world. I didn't like that idea.

**Attempt 2: Matter on Arduino IDE.** I'm a big fan of Samsung and its ecosystem, and I found out that my Samsung TV has a built-in Matter hub. That changed the plan. Unfortunately, Arduino IDE pulls in a lot of default libraries and Matter did not fit in the flash of the ESP32-C3.

**Attempt 3: Matter on ESP-IDF.** I checked whether Matter fits on this chip at all, and it does, but only with the ESP-IDF SDK. I got it compiled, paired it and controlled an LED. Then I realized that adding all the endpoints by hand is not very flexible, and convenience was the most important thing for me.

**Final solution: Tasmota.** After some research I found that Tasmota ships with Matter support built in. It was a perfect fit, so I dropped my earlier work, with a bit of regret.

## Tasmota quirks

Tasmota had some strange behavior with the pins. For example, GPIO 0 would affect the signal on GPIO 1, and it was not intuitive at all. I fixed it by turning off the linked behavior with these commands:

```
SetOption68 1
SetOption73 1
SetOption114 1
```

After that, the inputs and outputs behaved independently and the device was easy to control.

## Hardware

Inputs:

- Button
- DHT11 sensor
- Door contact sensor
- PIR motion sensor signal

Outputs:

- Alarm status LED
- Buzzer
- Power LED
- 10A NMOS transistor for the entrance light

Power:

- Step down regulator on the board, 12V to 5V and 3.3V

I designed the PCB, printed the enclosure, assembled everything and it is ready to be mounted on the wall.


## Assembled device

<img src="images/f9a4a35e-a471-44f1-a7fe-8bcd05a2a25e.jpg" alt="Assembled device">

## PCB

Front:

<img src="images/c49b8ad8-dbca-4faf-b9d3-61866a71cd88.jpg" alt="PCB front">

Back:

<img src="images/db67edc4-53f9-4e51-b340-b31ec7115699.jpg" alt="PCB back">


## SmartThings

Arming the alarm from SmartThings:

<img src="images/1dad92bd-3cb4-4430-b59e-278c2b897a09.jpg" alt="Arming the alarm in SmartThings">

Automatic arming with SmartThings automation:

<img src="images/fd0d0f18-dfdb-4f5f-a7f6-48bef10b86bd.jpg" alt="SmartThings automatic arming">

## Enclosure

<img src="images/1a4226aa-3c16-4bb7-ba99-e09b95e8407d.jpg" alt="Printed enclosure">
<img src="images/3ffe0762-7ed0-453d-8ca0-904ed143c502.jpg" alt="Printed enclosure, second view">

## Known limitations

This is a prototype, and I know it has its weak spots:

- The board is mostly hand made on a perfboard, so it may not be very reliable.
- There is no fuse.
- The terminal block for the LED strip will most likely not handle 10A.
- I used whatever wires I had at hand.
- There are no protection diodes.

If I ever build a second version, I would definitely:

- use a different temperature sensor and place it far away from the voltage regulators
- order an etched PCB, for example from JLCPCB
- add a fuse and protection diodes

It works fine in my home, but treat it as a proof of concept and not as a finished product.

## Future plans

I want to build a better control unit with:

- a keypad for entering a code
- a display
- my own firmware handling the Matter protocol, probably on an STM32, with the ESP32 used for networking over AT commands
- battery backup, so the logic keeps working entirely locally when the network goes down
- schematic needs to be added

The last point matters because when my local network is down, the TV cannot reach the device, and right now the alarm depends on that connection.
