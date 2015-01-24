The trajectory is controlled with a bang-bang control on acceleration.

To use the trajectory controller , you need to create the controller.

And after you need to set your aim with the method _set_

When you have set the end point, you just need to call the _update_ method

* \_\_init\_\_
  * Parameters: 
    * Speed max
    * Acceleration max
    * Dimension of elements


* set
  * Compute the different parameters for the trajectory
  * Parameters:
    * Init point (with dimension signified in initialisation)
    * End point (with dimension signified in initialisation)
  * Return: no return

* update
  * Parameters: No parameters
  * Return: Boolean (True if movement is ended)



[back to implementation](Implementation)