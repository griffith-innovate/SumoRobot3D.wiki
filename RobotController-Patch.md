# Robot Controller Patch Notes
This patch is largely about implementing the RobotControllers in a simulated environment. Any ML or agent controllers will be interacting with the RobotController to execute its decisions. 

## Features
### RobotController
RobotController.cs is essentially an emulation of the motor controller. It will be responsible for translating the speed and turning into RPM and torque for each motor. Public functions are: 
- SetSpeed(float speed): Sets a relative speed for the robot. Valid values range between -1 and 1 where a positive float value indicates moving forwards. If a value >1 or <-1 is used, it will be constrained to those limits. This function is responsible for sending this information to the motors and then calculating the overall vehicle speed and force. 
- Turn(float angle): Changes the angle of the trajectory of the robot. This doesn't currently change the motor RPMs but this can be done later. 

### OpticalSensor
OpticalSensor emulates the real optical sensors by using ray casting. Each optical sensor is a prefab with the script attached. This is necessary so that the angles for each sensor can be set. 

- bool Hit(): Checks to see if the sensor has hit an object
- Collider HitObject(): Returns the collider object that the ray cast hit
- float Angle(): Returns the angle of the sensor which can be used to calculate the location of the target.
- float Distance(): Returns the distance of the object from the sensor.

### Wheel
The motor, gear box and wheel has been incorporated into a single prefab and class. This simplifies the system but also provides a way to make sure that it is accurate. Each motor needs the following properties:
- float MotorTorque: The rated torque in N/m. Default is 0.63f.
- float MotorMaxRPM: The maximum RPM of the motor. Default is 7920.
- float GearRatio: Float value between 0 and 1. Default has been set to 0.12.
- float GearEfficiency: Float value between 0 and 1. Default has been set to 0.8.

Public function(s):

- SetSpeed(float speed): This function takes a float value between -1.0 and +1.0. This is then mapped to the motor RPMs. The motor output -> gears -> wheels is calculated to provide a final force (N) and speed (m/s) for the wheel. 

### DumbAgent
This script is an example agent script for using the RobotController and components. 

- void Scout(): Spin on the spot... done while doing Scan()
- void Scan(): Checks each optical sensor for any objects
- void Aim(): When an object is found, it will use the Angle() of the sensor to turn and directly face the target.