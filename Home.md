## Intro

***
Voor mijn eerste stappen in Arduino heb ik een binaire teller gemaakt en deze later gemodificeerd om een analoge input te lezen en deze te weergeven op het display. Beide met een stuk code erbij.

## Benodigde onderdelen


***
* Display: Common Anode type (SA52-11EWA compatible)
* IC: 7447 of 74LS47
* Weerstanden: 11x 220Ω
* Leds: 4x
* Potentiometer (regelbare weerstand) : 5kΩ
* Arduino Uno of compatible
![](https://github.com/anothermod/arduino/blob/main/images/IC_Display.jpeg|alt=IC/Display)
[[https://github.com/anothermod/arduino/blob/main/images/IC_Display.jpeg|alt=IC/Display]]
## Binaire teller


***
Deze constructie telt 0 t/m 9 met bijpassende led-lichtjes in binaire formatie.

## Analoge input


***
Deze constructie gebruikt de vorige setup en voegt hier een analoge potentiometer aan toe. In plaats van tellen word de weerstand van de potentiometer omgezet in een nummer van 0 t/m 9 en weergeeft dit op het display.