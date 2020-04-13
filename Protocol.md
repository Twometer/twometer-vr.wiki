This page describes the technical implementation details of the communication between the controllers, service and SteamVR driver.

## Protocol Controller <-> Service
The protocol that is used between the Twometer VR Service (`TVRSvc`) and the individual hand controllers. This synchronizes button presses and gyroscope data with the PC.

### ControllerInfoPacket
```
[int16 length][byte controllerId][byte buttonPressCount][byte[] buttonPresses][float yaw][float pitch][float roll]
```


## Protocol Service <-> Driver
For communicating between the service and the driver. The service pushes updates to the driver regularly, which include controller pose data (position & rotation) and button states

### DriverPacket
```
[int16 length][byte controllerStateCount][ControllerState[] controllerStates]
```

### ControllerState
```
[byte ctrlId][float posX][float posY][float posZ][float rotX][float rotY][float rotZ][byte buttonCount][ButtonState[] states]
```

### ButtonState
```
[byte btnId][bool pressed]
```