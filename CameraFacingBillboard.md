# <img src="images/Global/Icons/Utility Icon.png" alt="drawing" width="28"/> CameraFacingBillboard <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Utility/CameraFacingBillboard.cs)</sub></sub></sup>
The CameraFacingBillboard is a component that causes the attached GameObject to face the currently active Camera. Specifically, the GameObject's forward axis (the blue arrow seen within the Unity Editor's "Scene" view) will be rotated away from the camera.

| Variable | Definition | Type |
| --- | --- | --- |
| `Maintain Size` | Whether or not to maintain the GameObject's size relative to the Camera. If this is set to true, the GameObject will continuously scale up as the Camera gets further away, and vice-versa as it gets closer. | true or false |