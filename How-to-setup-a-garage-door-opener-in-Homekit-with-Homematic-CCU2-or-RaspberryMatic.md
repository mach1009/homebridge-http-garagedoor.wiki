### Requirements:
* XML-API is running on CCU2 or RaspberryMatic
* Homebridge is installed
* Homebridge-http-garagedoor plugin is installed

### Steps:
1. Create a Homematic system variable for the current state of the garage door.
This has to be a value list. E.g. "GarageDoor_State".
Values = `Open;Closed;Opening;Closing;Stopped`
2. Create a Homematic system variable for the target state of the garage door.
This should be a boolean value (logic value). E.g. "GarageDoor_Target".
True = `Closed`
False = `Open`
[[pictures/HM_sys_variables.png|System variables]]
3. Create a Homematic program which simulates opening and closing the garagedoor by changing the target variable.
[[pictures/HM_program.png|Program]]


