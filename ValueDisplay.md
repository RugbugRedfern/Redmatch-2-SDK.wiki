# <img src="images/Global/Icons/Visual Icon.png" alt="drawing" width="28"/> ValueDisplay <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Internal/Scripts/ValueDisplay.cs)</sub></sub></sup>
ValueDisplays are components used for displaying one or more values in different formats. They are used in conjunction with an [IntSyncer](https://github.com/RugbugRedfern/Redmatch-2-SDK/wiki/Syncers#intsyncer-c-source) or [HealthSyncer](https://github.com/RugbugRedfern/Redmatch-2-SDK/wiki/Syncers#healthsyncer-c-source) to display that Syncer's value.

IntSyncers will give the ValueDisplay a single value to display (the `value`), and HealthSyncers will give two values to display (the `Health` and `Max Health`).

There are 2 types of ValueDisplays: TextValueDisplay, and FilledImageValueDisplay

# Shared Variables and Logic
All types of ValueDisplay can display one or more values, but the way they display it varies wildly. Some may also have a limit or certain amount of expected values they can display (do not worry, this is all handled for you internally, but it can cause some unexpected behaviour in certain cases).

ValueDisplays have no shared variables.

# TextValueDisplay <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Display/TextValueDisplay.cs)</sub></sub></sup>
This ValueDisplay uses Text components to display values. Use the `Format` value to customise how values are formatted. More info on formatting can be found at the [Microsoft Docs](https://learn.microsoft.com/en-us/dotnet/standard/base-types/standard-numeric-format-strings), but don't worry, you can just leave it as "0" to display the value normally.

Using multiple values is also supported as such: For each value to be displayed, a corresponding Text value from the `Text` list will be used. So, the first value will be displayed by the first Text in the list, and the second value will be displayed by the second Text in the list.

| Variable | Definition | Type |
| --- | --- | --- |
| `Text` | The list of Text components to be used to display given values. | Text list |
| `Format` | How the displayed value should be formatted. Leave as "0" to display the value as-is. | text value |

# FilledImageValueDisplay <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Display/FilledImageValueDisplay.cs)</sub></sub></sup>
This ValueDisplay uses a single Image component to display values.

A single value will be represented by the fill of the image as follows: A value of 0 is 0% filled, a value of 0.5 is 50% filled, a value of 1 is 100% filled, etc. for other values.
Multiple values will be represented by the fill of the image as follows: The image fill is equal to the first value divided by the second value. e.g. for a first value of 5 and a second value of 20, 5 / 20 = 0.25, so the image will be 25% filled.

| Variable | Definition | Type |
| --- | --- | --- |
| `Fill Image` | The Image component to be used to display given values. | Image |