Two different user interfaces has been implemented. The first one is a command line interface. The second one is a graphical interface.

## Command Line Interface
The command line interface allows to read, move the actuator position and speed.

* "setById" or "sbi" \<actuatorId\>=\<Value\> \<actuatorId\>=\<Value\> ... 

    * Set the position of actuators
    * `setById 4=150 17=50` Set the actuator number 4 to 150 degree angle and the number 17 to 50 degree.

* "setByName" or "sbn" \<actuatorName\>=\<Value\> \<actuatorName\>=\<Value\> ...
    * Set the position of actuators
    * `setById bottom=170 top=80` Set the bottom actuator to 170 degree angle and the top actuator to 80 degree.

* "setVelocity" or "sv" \<velocityValue\>
    * Set the velocity of actuators
    * `setVelocity 100` Set the actuator velocity to 100.

* "read" or "r"
    * Read and display the current actuator positions
    * `read` read and display all current actuator positions

## Graphical Interface
The graphical user interface allows to control actuators position and led colors.

![gui](https://raw.github.com/Fdepraetre/PinokioProject/master/img/gui.jpg)

* "go to" button set the lamp to the position define by the cursor
* "save to list" add the cursor value on the list
* "delete from list" delete the selected item on the list
* "play" play the move sequence define by the list
* "stop" stop the lamp move sequence

[back to implementation](Implementation)