Syncers are components that allow certain parts of custom logic to be reliably and easily synced across the network, so that a map's functionality will work for all connected players. They differ vastly in functionality and can be manipulated by Activators, or even directly by Players (in the case of RigidbodySyncers).

Unlike the Trigger-Activator system (where any Trigger can activate any Activator), different types of Syncers have specific circumstances when they can be modified. Regardless, they are still core to making complex custom maps with proper functionality.

There are 5 types of Syncers: AnimatorSyncer, GameObjectSyncer, HealthSyncer, IntSyncer, and RigidbodySyncer.

# Shared Variables and Logic
| Variable | Definition | Type |
| --- | --- | --- |
| `sync` | Whether or not this Syncer's state should be synced across the network. Set to false to not sync, and only use local values. | bool (true or false) |
| `serverOnly` ('Host Only') | Whether or not this Syncer's state should only be controllable & modifiable by the host Player. If false, all players can change the Syncer's state - excluding the RigidbodySyncer, which has different behaviour noted in its section. | bool (true or false) |

# AnimatorSyncer <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Sync/AnimatorSyncer.cs)</sub></sub></sup>
Syncs the state of an Animator component that is attached to the same object. The syncing applies for variables, as well as the overall state of the Animator.

| Variable | Definition | Type |
| --- | --- | --- |
| `desyncProtection` | Defaults to true. Whether or not to enable desync protection. Desync protection will occasionally update all players with the current state of the Animator, to ensure there will be no accidental desynchronisation. This has an extremely small impact on network usage, so it's generally recommended to keep it on. | bool (true or false) |

# GameObjectSyncer <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Sync/GameObjectSyncer.cs)</sub></sub></sup>
Syncs the active state of the object the Syncer is attached to, i.e. when the object is enabled / disabled. Not recommended for use if an Animator is already controlling the object's active state.

# HealthSyncer <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Sync/HealthSyncer.cs)</sub></sub></sup>
Syncs an integer value that is intended to represent a health value. Can reference ValueDisplays to show the health, or reference Activators in order to activate them when certain events happen.

| Variable | Definition | Type |
| --- | --- | --- |
| `maxHealth` | The maximum value `health` can reach. | integer (-2,147,483,648 to 2,147,483,647) |
| `health` | The current health value, and also the value that the Syncer is designed to sync. Actual minimum value is 0, and actual maximum value is `maxHealth`. | integer (-2,147,483,648 to 2,147,483,647) |
| `healthDisplays` | The list of ValueDisplays that will be updated whenever the value of `health` changes. | ValueDisplay[] (multiple values allowed) |
| `OnDamaged` | The list of Activators that will be activated whenever the value of `health` decreases. Activators will be given a target (the object this Syncer is attached to), but no source. | Activator[] (multiple values allowed) |
| `OnHealed` | The list of Activators that will be activated whenever the value of `health` increases. Activators will be given a target (the object this Syncer is attached to), but no source. | Activator[] (multiple values allowed) |
| `OnDied` | The list of Activators that will be activated whenever the value of `health` is set to a value of 0 or lower. Activators will be given a target (the object this Syncer is attached to), but no source. Note that, while this is named `OnDied`, the HealthSyncer does not permanently die or get destroyed in any way. | Activator[] (multiple values allowed) |

# IntSyncer <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Sync/IntSyncer.cs)</sub></sub></sup>
Syncs an integer value that has no maximum or minimum value (besides the technical limit of -2,147,483,648 to 2,147,483,647). Can reference ValueDisplays to show the value, or reference Activators in order to activate them when certain events happen.

| Variable | Definition | Type |
| --- | --- | --- |
| `startingValue` | What number the value is set to by default. | integer (-2,147,483,648 to 2,147,483,647) |
| `valueDisplays` | The list of ValueDisplays that will be updated whenever the Syncer's value changes. | ValueDisplay[] (multiple values allowed) |
| `OnSet` | The list of Activators that will be activated whenever the Syncer's value is set in any way. Activators will be given a target (the object this Syncer is attached to), but no source. | Activator[] (multiple values allowed) |
| `OnChanged` | The list of Activators that will be activated whenever the Syncer's value is changed by a GenericActivator (a SetValue operation will not cause any activations). Activators will be given a target (the object this Syncer is attached to), but no source. | Activator[] (multiple values allowed) |

# RigidbodySyncer <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Sync/RigidbodySyncer.cs)</sub></sub></sup>
Syncs the position and/or rotation of the object the Syncer is attached to. The host Player always has control over a RigidbodySyncer if `sync` is enabled. Has a special interact with the shared `serverOnly` value: If `sync` is true and `serverOnly` is false, this Syncer will still be handled by the host Player, but TargetActivator teleports from non-host players will be functional. Note that this feature is highly affected by ping - only use it if you know what you are doing!

| Variable | Definition | Type |
| --- | --- | --- |
| `syncPosition` | Whether or not to sync the attached object's position. | bool (true or false) |
| `syncRotation` | Whether or not to sync the attached object's rotation. | bool (true or false) |
| `syncRate` | How many times per second the position and/or rotation should be synced (minimum value of 1, maximum of 12). Lower values will result in less frequent syncing and more choppy motion, but will significantly reduce the network load per Syncer. This is desirable if there will be a large amount RigidbodySyncers in the map. | bool (true or false) |
