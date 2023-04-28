# About the Gyroscope
<pictures>
<img alt="Not available image of the gyroscope" src="https://www.chiefdelphi.com/uploads/default/optimized/3X/f/2/f2b6eb11c96e8d22aea9c03a1abea5c271aab151_2_999x750.jpeg"> <br>
</pictures>
The gyroscope the 2022-2023 version of this code uses is the navX2 provided by kauailabs. <br>
Here is the vendor library link to install the gyroscope class <br>
[[https://dev.studica.com/releases/2023/NavX.json]] <br>
Here is the java documentation for the navx <br>
[[https://www.kauailabs.com/public_files/navx-mxp/apidocs/java/com/kauailabs/navx/frc/AHRS.html]] <br>

## Things to note
1. When reading the values of the gyroscope, it goes from -180 to 180 for all three axis
2. The gyro will calibrate every time it is powered and by command. Powered usually takes around 30 seconds to fully boot up so its been told, but command goes by fast.
3. The subsystem for gryoscope we created has an error where the pitch, roll, and yaw do not correspond to the correct axis. Currently X is Pitch, Y is Roll, and Z is Yaw. In reality it is supposed to be X is pitch, Y is Yaw, and Z is Axis.
4. This is an IMU devices, which is a device that uses multiple sensors such as gyro, accelerometers, ect. 

## Ideas On How to Use
* Velocity can tell which direction the gyro is facing (via gravity). This may or may not be useful if you just need a general direction and the gyro angle may not always start at the same value and there is no way to correct this
 
* 