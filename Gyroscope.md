# About the Gyroscope
<pictures>
<img alt="Not available image of the gyroscope" src="https://www.chiefdelphi.com/uploads/default/optimized/3X/f/2/f2b6eb11c96e8d22aea9c03a1abea5c271aab151_2_999x750.jpeg"> <br>
</pictures>
The gyroscope the 2022-2023 version of this code uses is the navX2 provided by kauailabs. <br>
Here is the vendor library link to install the gyroscope class <br>
[https://dev.studica.com/releases/2023/NavX.json](https://dev.studica.com/releases/2023/NavX.json) <br>
Here is the java documentation for the navx <br>
[https://www.kauailabs.com/public_files/navx-mxp/apidocs/java/com/kauailabs/navx/frc/AHRS.html](https://www.kauailabs.com/public_files/navx-mxp/apidocs/java/com/kauailabs/navx/frc/AHRS.html) <br>
[Google] (https://www.google.com/?safe=active&ssui=on) 

## Things to note
1. When reading the values of the gyroscope, it goes from -180 to 180 for all three axis
2. The gyro will calibrate every time it is powered or code is pushed onto the roboRio
3. The subsystem for gryoscope we created has an error where the pitch, roll, and yaw do not correspond to the correct axis Currently X is Pitch, Y is Roll, and Z is Yaw