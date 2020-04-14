This page describes the technical implementation details of the communication between the controllers, service and SteamVR driver.

## Server Discovery
The controllers have to discover the server to push their metadata to somehow. This is solved using a UDP broadcast. The controller broadcasts the (arbitrarily chosen) 4-byte discovery sequence `0x79 0x65 0x65 0x74` to everyone on the subnet on port `12743`. The server listens for theses sequences and if one is received, returns its local IP address as a NUL-terminated ASCII string to the controller. The controller then opens a TCP connection to the server on port `12742` to which it streams motion and button data.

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