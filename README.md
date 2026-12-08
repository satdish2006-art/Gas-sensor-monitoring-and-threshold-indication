# Gas-sensor-monitoring-and-threshold-indication
Aim 
To acquire the analog output of an MQ-series gas sensor and create a thresholdbased alarm. 
Learning Objectives 
•	Read an analog sensor voltage. 
•	Understand that MQ modules require warm-up and calibration considerations. 
•	Implement threshold logic. 
Required Components / Software 
•	Arduino Uno/ESP32 
•	MQ-2 or MQ-135 module 
•	LED 
•	Buzzer 
Theory 
MQ-series modules are useful for relative gas/smoke demonstrations. They should not be presented as calibrated laboratory gas analyzers without suitable calibration and controlled test conditions. In the lab, use the analog output to learn thresholding, trend monitoring and alarm handling. 
 
 
 
Connection / Tag Table 
Point 	Connection / Tag 	Purpose 
AO 	Sensor AO -> Arduino A0 or ESP32 ADC-
capable GPIO 	Analog input 
VCC 	Sensor module supply per its specification 	Power 
GND 	Sensor GND -> controller GND 	Reference 
Alarm 	D8 / GPIO 2 -> LED resistor 	Output 
Buzzer 	D9 / GPIO 4 -> buzzer module 	Output 
Procedure 
1)	Power the module and allow its required warm-up. 
2)	Read the analog value repeatedly. 
3)	Select a threshold from observed baseline data; do not assume a universal PPM calibration. 
4)	Trigger LED/buzzer when the measured value exceeds the threshold. 
5)	Record clean-air baseline and test values. 
Program / Logic




Result 
The sensor analog signal is acquired and a threshold alarm is implemented. 
