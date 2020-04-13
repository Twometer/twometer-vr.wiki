# Twometer VR Protocol

## Protocol Controller <-> Service
### ControllerInfoPacket
```
[int16 length][byte controllerId][byte buttonPressCount][byte[] buttonPresses][float yaw][float pitch][float roll]
```

## Protocol Service<->Driver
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