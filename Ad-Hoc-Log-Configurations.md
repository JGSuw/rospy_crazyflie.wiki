# Introduction
This section concerns how to create special configurations of telemetry (such as sensor data, controller outputs, etc.) that are not covered by defined ROS messages. The Crazyflie logs many variables, and the logging system allows any subset of those variables (limited to 24 bytes) to be transmitted via the radio at a period specified by the user. 

# Creating Ad hoc Log Configurations
To create an ad hoc log configuration, you must provide a name for the configuration, specify the log variables that the crazyflie will transmit, and provide the transmission period. Log configurations can be created by using either the CrazyflieClient object, or by using the AddLogConfig action server. Both ways require building a list of LogVariables.

## Log Variables
LogVariable is a class in the crazyflie_client submodle. Its constructor takes two arguments:
- variable_name (type string)
- variable_type (type string)


The variable name must match the name of a variable in the Crazyflie log table of contents. Variable names have two parts; the log group, and the log variable. For example, the variable name of the roll variable in the stabilizer group is 'stabilizer.roll'. The variable type must be equal to one of the following values:
- 'float'
- 'int16_t'
- 'int32_t'
- 'uint16_t'
- 'uint32_t'


TODO finish the list

Here is an example of how to create a log variable:

`var = LogVariable('stabilizer.roll', 'float')`

## Using the CrazyflieClient
TODO write this section

## Using the AddLogConfig Action Server
