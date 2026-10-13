Welcome to the 5DOFAxis wiki!


<img width="800" height="600" alt="f809a61a-e742-427b-98df-21e1177b487b" src="https://github.com/user-attachments/assets/702d965a-8aad-47e8-9967-88cb87950fcf" />

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>5DOF Arduino Robot Arm</h1><h2>Overview</h2><p>This project is a <strong>5-degree-of-freedom robotic arm</strong> controlled by an <strong>Arduino Uno</strong>. The arm uses five servo motors to control its main movements: base rotation, shoulder, elbow, wrist, and gripper. The system can be controlled through the Arduino Serial Monitor using simple text commands.</p><p>The project is suitable for educational robotics, STEM activities, prototyping, and basic automation experiments.</p><hr><h2>Main Features</h2><ul><li><p>Control of a 5DOF robotic arm using Arduino Uno</p></li><li><p>Smooth servo movement</p></li><li><p>Individual axis control</p></li><li><p>Full-arm movement with one command</p></li><li><p>Home position command</p></li><li><p>Demo movement sequence</p></li><li><p>Simple serial command interface</p></li><li><p>Easy calibration through angle limits</p></li></ul><hr><h2>Degrees of Freedom</h2><p>The robot arm has five controlled axes:</p>
Axis | Function
-- | --
Axis 0 | Base rotation
Axis 1 | Shoulder movement
Axis 2 | Elbow movement
Axis 3 | Wrist movement
Axis 4 | Gripper / claw

<p>These values may need to be adjusted depending on the exact robotic arm kit.</p><hr><h2>Troubleshooting</h2><h3>The servos are shaking</h3><p>Possible causes:</p><ul><li><p>Weak power supply</p></li><li><p>Missing common ground</p></li><li><p>Loose wires</p></li><li><p>Servo overloaded mechanically</p></li></ul><p>Solution:</p><ul><li><p>Use an external 5V–6V power supply</p></li><li><p>Connect Arduino GND to external power GND</p></li><li><p>Check all signal and power wires</p></li><li><p>Reduce the movement range in the code</p></li></ul><hr><h3>The Arduino resets when the servos move</h3><p>This usually means the servos are drawing too much current from the Arduino.</p><p>Solution:</p><ul><li><p>Do not power the servos from the Arduino 5V pin</p></li><li><p>Use a separate 5V–6V power supply</p></li><li><p>Make sure the power supply can provide at least 3A–5A</p></li></ul><hr><h3>A servo moves in the wrong direction</h3><p>Some servos may be mounted in the opposite orientation.</p><p>Solution:</p><p>Reverse the angle in the code or manually use the opposite value.</p><p>Example:</p><pre><code class="language-text">Instead of M 1 60, try M 1 120
</code></pre><hr><h3>The gripper does not open or close correctly</h3><p>The gripper usually has a smaller safe range than the other axes.</p><p>Solution:</p><p>Test values slowly:</p><pre><code class="language-text">M 4 20
M 4 40
M 4 60
M 4 80
</code></pre><p>Then set safe minimum and maximum values in the code.</p><hr><h2>Educational Use</h2><p>This project can be used to teach:</p><ul><li><p>Robotics</p></li><li><p>Servo motor control</p></li><li><p>Arduino programming</p></li><li><p>Serial communication</p></li><li><p>Mechanical calibration</p></li><li><p>Automation logic</p></li><li><p>Basic robotic arm kinematics</p></li></ul><p>It is also a good starting point for more advanced projects, such as controlling the arm with sensors, a joystick, Bluetooth, a camera, or artificial intelligence.</p><hr><h2>Future Improvements</h2><p>Possible extensions of the project include:</p><ul><li><p>Joystick control</p></li><li><p>Bluetooth control from a mobile phone</p></li><li><p>Web-based control interface</p></li><li><p>Inverse kinematics</p></li><li><p>Object detection with a camera</p></li><li><p>Pick-and-place automation</p></li><li><p>Integration with a weather station or environmental sensor system</p></li><li><p>Control using Python and serial communication</p></li></ul><hr><h2>Safety Notes</h2><ul><li><p>Keep fingers away from the moving joints.</p></li><li><p>Do not force the arm by hand while the servos are powered.</p></li><li><p>Do not allow the servos to push against mechanical limits.</p></li><li><p>Disconnect power immediately if a servo becomes hot or makes a continuous buzzing sound.</p></li><li><p>Always test movements slowly during calibration.</p></li></ul><hr><h2>Project Summary</h2><p>The 5DOF Arduino Robot Arm is a simple but powerful educational robotics project. It demonstrates how an Arduino Uno can control multiple servo motors and perform coordinated movements. With simple serial commands, the user can move each axis individually, move the whole arm, return to a home position, or run a demo sequence.</p><p>The project can be expanded into a more advanced robotic system with sensors, wireless control, computer vision, or AI-based decision-making.</p></body></html><!--EndFragment-->
</body>
</html>
