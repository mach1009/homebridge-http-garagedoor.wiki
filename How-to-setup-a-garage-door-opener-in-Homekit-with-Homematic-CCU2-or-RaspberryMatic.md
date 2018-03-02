### Requirements:
* XML-API is running on CCU2 or RaspberryMatic
* Homebridge is installed
* Homebridge-http-garagedoor plugin is installed

### Steps:
1. Create a Homematic system variable for the current state of the garage door.
This has to be a value list. E.g. "GarageDoor_State".
Values = `Open;Closed;Opening;Closing;Stopped`
[[images/HM_sys_var_state.png|State variable]]

2. Create a Homematic system variable for the target state of the garage door.
This should be a boolean value (logic value). E.g. "GarageDoor_Target".
True = `Closed`
False = `Open`
[[images/HM_sys_var_target.png|Target variable]]

3. Create a Homematic program which simulates opening and closing the garagedoor by changing the target variable.
[[images/HM_program.png|Program]]
This is the best way to test the function, before acting with real devices.

4. Find out the id´s of the system variables by `http://[CCU_IP]/config/xmlapi/sysvarlist.cgi`
Result see page source text. Search for the name of the variables. The values in the ise_id fields are needed.

5. Update the homebridge config.json in this way:
```
    "accessories": [
        {
            "accessory": "Http-GarageDoor",
            "name": "Garagentor",
            "debug": false,
            "username": "",
            "password": "",
            "immediately": false,
            "polling": true,
            "pollInterval": 25000,
            "http_method": "POST",
            "urls": {
                "readCurrentState": {"url": "http://[CCU_IP]/config/xmlapi/state.cgi?datapoint_id=[state_variable_id]","": ""},
                "readTargetState": {"url": "http://[CCU_IP]/config/xmlapi/state.cgi?datapoint_id=[target_variable_id]","": ""},
                "open": {"url": "http://[CCU_IP]/config/xmlapi/statechange.cgi?ise_id=[target_variable_id]&new_value=1","": ""},
                "close": {"url": "http://[CCU_IP]/config/xmlapi/statechange.cgi?ise_id=[target_variable_id]&new_value=0","": ""}
            },
            "mappers": [
                {
                    "type": "xpath",
                    "parameters": {
                        "xpath": "string(/state/datapoint/@value)"
                    }
                },
                {
                    "type": "static",
                    "parameters": {
                        "mapping": {
                            "true": "1",
                            "false": "0"
                        }
                    }
                }
            ]
        }
    ]
```

6. Restart Homebridge and try it out. The CCU variables will be changed by the Home App. By changing the target variable in the CCU, the state in the Home App will follow.

7. If it works correctly, customize the CCU program so that your devices interact with it.