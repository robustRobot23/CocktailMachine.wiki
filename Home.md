Welcome to the CocktailMachine wiki!
Creator:
Hayden Evans

This repository contains the code and KiCad files for the cocktail machine:

![Cocktail Machine Early Build. Made of 3D printed parts](https://github.com/robustRobot23/CocktailMachine/assets/118415634/45b26c8d-fa55-4d24-b6b9-0119df35b32b)

Project currently run on an ESP32.

A shot is poured by turning the NEMA17 stepper motor with lead screw, running on an A4988 driver:

![Stepper Motor with inbuilt leadscrew, and leadnut](https://rhinomc.com/wp-content/uploads/2021/10/rmcs_1019_t8_lead_screw.jpg)

This causes a plate to push up on a liquor dispensor like this:

![Image of liqour dispensor](https://barproducts.com/cdn/shop/products/WMLD-4-Main_512x512.jpg?v=1627580864)

4 12V DC diaphram pumps a mixer into the glass:
![Image of diaphram pump](https://ae01.alicdn.com/kf/HTB1rjIcXwvGK1Jjy0Fdq6yxzVXak.jpg?size=230921&height=1000&width=1000&hash=2b36c5533c04dce6602247b3dc6f4d9e)


Controlled by ESP32 on the PCB shown below:

![Cocktail PCB V1](https://github.com/robustRobot23/CocktailMachine/assets/118415634/87fd8f5e-89e6-451b-bf61-8d689a72b75a)

This PCB has a couple minor errors that have been fixed using a knife and a soldering iron including:
* Assuming ESP32 used 5V logic leading to:
    - voltage dividers being used for the OLED display
    - 5V VG MOSFETS used
* Not giving the USB cable adequate space due to 'menu select' pins

Project Also Features: 
* Neopixel Ring
* Load Cell
* OLED Screen
* Rotary encoder pushbutton
* Current Sensor

Want to add in future:
* Sound
* Lights responding to music
* Lemone / lime juice dispensor
* Dedicated storage area for mixers, possibly cooling them
* Change pumps to pump air into the mixer bottles, displacing the liquid
