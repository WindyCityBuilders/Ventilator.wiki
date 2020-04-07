Next Steps:

Determine if fuel injectors can generate flow curves for a ventilator
Determine if Mass AirFlow sensors can be adapted in a predictable way to read lower volumes of air (we need -2 to 2 g/s instead of 2 g/s and up of a typical one)
Determine if O2 sensors can be made to read O2 mix for air going to patient and exhale
Determine if Megasquirt can provide real time operation of fuel injector valves and take inputs from O2 and Airflow sensors
Determine way to calibrate system for different injector sizes, mass airflow sensors, and o2 sensors
Write low level API to control Megasquirt at low level (Read Sensors, Pulse Injectors)
Write high level code for ventilator functions that will use API to execute airflow setting changes

Updates:
I was able to control airflow with an air injector, need a way to cycle this rapidly to see if injector overheats
[https://youtu.be/T5rMNT7DSPc](https://youtu.be/T5rMNT7DSPc)