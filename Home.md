Can Common Automotive Parts Make a Ventilator?

This post is an idea for building ventilator out of common fuel injected automobile parts. It is believed there are over a billion cars in the world. If ventilators could be made out of common car parts it could enable the rapid construction of ventilators especially in countries not able to manufacture specialty parts in time to ramp production.

Please note this is just an idea, it should not be used for any medical purpose at this time. The idea is free to use for non-profit purpose and I hope others will join in so we can make a working ventilator one day.

Components:
1. Air control Valves – 4 Fuel Injectors
2. Air Supply – Air Compressor
3. O2 Supply – Compressed O2 from tank
4. O2 Mixing Manifold – Fuel Injection Rail
5. O2/Air mixture measurement – Heated O2 Sensors? (Not sure this will work)
6. O2/Air mixture buffer tank – Car tire modified with extra valve
7. Air Flow measurement – Mass airflow sensor with modified diameter to read smaller volumes of air
8. Control System – Raspberry Pi unless a cars ECU can be modified to support instead (Megasquirt?)

Block Diagram: https://drive.google.com/file/d/1TYcSGk0NwTKdTyavIxzeJmOAy5RGopXv/view?usp=sharing
![](http://www.windycitybuilders.com/wp-content/uploads/2020/04/CarPartVentilatorDiagram.jpeg)

Next Steps:

1. Determine if fuel injectors can generate flow curves for a ventilator
2. Determine if Mass AirFlow sensors can be adapted in a predictable way to read lower volumes of air (we need -2 to 2 g/s instead of 2 g/s and up of a typical one)
3. Determine if O2 sensors can be made to read O2 mix for air going to patient and exhale
4. Determine if Megasquirt can provide real time operation of fuel injector valves and take inputs from O2 and Airflow sensors
5. Determine way to calibrate system for different injector sizes, mass airflow sensors, and o2 sensors
6. Write low level API to control Megasquirt at low level (Read Sensors, Pulse Injectors)
7. Write high level code for ventilator functions that will use API to execute airflow setting changes

Updates:
I was able to control airflow with an air injector, need a way to cycle this rapidly to see if injector overheats
[https://youtu.be/T5rMNT7DSPc](https://youtu.be/T5rMNT7DSPc)