Configuration is done in the JSON file `tvrconfig.json`. All units are meters.

## Camera Settings
- `CameraIndex`: Which system camera should be used for tracking. You only need this if you have more than one webcam installed. Corresponds to the OpenCV `VideoCapture` camera index.
- `FrameWidth` and `FrameHeight`: How big the tracking frame should be. Set this to the maximum, so for example for a Full HD webcam, use `FrameWidth: 1920` and `FrameHeight: 1080`, to get the maximum tracking space. If you can't use the maximum resolution because of CPU power, then use a lower resolution but the maximum aspect ratio, e.g. 1280x720
- `FocalLength`: The perceived focal length of the camera (TODO make a tool to determine this)
- `SphereSize`: The size of the tracker sphere in the real world. If you use my models, this is 0.04m (4cm)
- `PixelsPerMeter`: How many pixels it takes for the sphere to travel one meter in the XY plane, after perspective correction. (Same TODO, same tool!)
- `HeightAboveGround`: How high the camera is above the ground
- `Latency`: The size of the low-pass filter. Higher values mean slower response time (higher latency), but smoother movement. Lower values mean fast response but choppy and glitchy movement.

## Tracker Settings
- `LeftInvertPitch`: Whether to invert the pitch for the left controller
- `RightInvertPitch`: Whether to invert the pitch for the right controller
- `PoseResetDelay`: How long you have to hold both A buttons down until the pose reset triggers.
- `ControllerLength`: The length of the controller, measured from the center of the sphere to the charging port. Used to determine the rotational origin, because the camera can only track the sphere at the tip of the controller.
- `ZOffset`: How to translate all controllers in Z direction. Useful for bigger rooms.

## Calibration Settings
- `BrightnessThrehold`: At startup, the camera calibrates by reducing exposure until the mean brightness of all pixels is below this threshold. If the tool never exits calibration mode, you may want to increase this.
- `WarmupFrames`: How many frames to wait for the camera to adjust after initialization
- `CooldownFrames`: How many frames to wait after adjusting exposure until measuring brightness