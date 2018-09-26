**DigitalSensor**
	It has protected pin for any digital sensor (**OptoSensor** for example) which sends by constructor with INPUT pin mode. **DigitalSensor** has method _getData()_ for reading digital signals from sensor. It is used like a parent class.

**AnalogSensor**
	It has protected pin for any analog sensor (**Potentiometer** for example) which sends by constructor with INPUT pin mode. **AnalogSensor** has method _getData()_ for reading analog signals from sensor. It is used like a parent class.

**Odometer**
	This class allows us to know distance and speed for every wheel. It has only one variable called distance and some methods.
	- _resetOdometer()_ - zeroes the distance traveled
	- _updateDistance()_ - increase distance value
	- _getDistance()_ - returning current distance
	Also we overloaded equality operator for **Odometer**.

**Motor**
	It is general class of wheel. **Motor** has two protected pins which sends by constructor with OUTPUT pin mode. One is for motor speed and another for reversing it. We can set speed and direction of turning. Also class has some methods:
	- _rollForward()_ - rotate the motor forward (clockwise)
	- _rollBackward()_ - rotate the motor backforward (counterclock-wise)
	- _setRotationSpeed()_ - it is setting rotation speed(for angle motor or speed motor)

**OptoSensor**
	It inherits from **DigitalSensor**. **OptoSensor** has two boolean for speed calculating, two unsigned long variables for time and odometer which supposed to find speed of wheel and returning it by method _getSpeed()_. Also we overloaded equality operator for more comfortable work with **OptoSensor** in other structures.

**Potentiometer**
	It inherits from **AnalogSensor**. **Potentiometer** can calculating current angle and returning it in method _getAngle()_. Also we overloaded equality operator. This class allows us to know at what angle the wheel is turned at every moment.

**AngleMotor**
	One of the most important components of the wheel. **AngleMotor** inherits from **Motor**. It has boolean variable for checking angle reached, two double variables for need and current angles, some coefficients for current robot hardware, potentiometer for getting current angle. We can use some methods: 
	- _standAngle()_ - **AngleMotor** begin moving to angle what we need.
	- _setAngle()_ - that method allow us to chose the angle what we need.
	- _isAngleReached()_ - it checking if we are on right angle.
	- _getAngleNow()_ - returning current angle from **Potentiometer**
	So we can set and stand on angle what we need. Also we can get current angle and check if **Potentiometer** has reached the right angle(in some epsilon location). We overloaded equality operator for **AngleMotor**.

**SpeedMotor**
	Another important component of the wheel. **SpeedMotor** inherits from **Motor**. It has current and required speeds. It calculating speed for pid regulator which we need to send to robot. **SpeedMotor** has **OptoSensor**. Also it has some methods:
	- _standSpeed()_ - accelerates the motor to the required speed
	- _setSpd()_ - we can set speed what we need
	- _stopMove()_ - stop motor moving
	So we can set and stand the required speed. Also we can stop moving **SpeedMotor**. **SpeedMotor** has overloaded equality operator.

**Wheel**
	It has **Odometer**, **Angle and Speed Motors** and variable for required distance. Also we write some methods:
	- _setMove()_ - we can set angle speed and distance for diffrent components of the wheel
	- _moveWheel()_ - go to the selected settings - stand on angle and move
	- _wheelCurrentPosition()_ - also we can know current position of the wheel
	- _isTurnReached()_ - we can check when our wheel stand on the setted angle
	- _isDistReached()_ - we can check like with angle when wheel reached needed distance
	- _deltaDistance()_ - returns the remaining path
	So we can set for wheel angle, speed, distance. **Wheel** can return current position. We can check if wheel reached required position (for angle and speed diffrent methods). Wheel can begin to move to the selected parameters. We can get the remaining path. We overloaded equality operator for **Wheel**.

**Telezshka**
	**Telezshka** is the main class. It contains everything that was described above. Class has array of **Wheels**, boolean variable which inform us about doing some command, array with zeros for stop moving **Telezshka**. There are also several methods:
	- _setGo()_ - we can set parameters for every wheel(angle speed distance)
	- _goTo()_ - this command to execute the selected parameters, begin moving
	- _stopMove()_ - this stops all movements
	- _telezshkaCurrentPosition()_ - also we can know current position
	- _isReachedDistance()_ - return true if **Telezshka** reached needed distance
	So we can set the position for **Telezshka**. **Telezshka** can move to required position and stop moving, also it can return current position. We can check if **Telezshka** reached required position. We overloaded equality operator for **Telezshka**.

