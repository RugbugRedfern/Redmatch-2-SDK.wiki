Activators are the main functional components in the SDK. When one is activated by a Trigger or Activator, it will first run several logic checks. 
If these checks pass, the Activator moves on to performing actions specific to the Activator.

Activators have **targets** and **sources**. The target is the GameObject that caused the original trigger event (e.g. any object entering a StayTrigger). The source is the MyceliumPlayer that the trigger event comes from (e.g. the Player that triggered an InputTrigger).

There are 4 types of Activators: GenericActivator, TargetActivator, MathActivator, and HostActivator. They share some basic functionality (namely the logic checks), but perform vastly different actions.

# Shared variables and logic

| Variable | Definition | Type |
| --- | --- | --- |
| `conditionalLogicType` | The type of conditional logic check to be run before executing any actions. If the logic check does not pass, the rest of the Activator's logic will not run. | ConditionalLogicType: NoRequirement, LessThan, LessThanOrEqualTo, EqualTo, MoreThanOrEqualTo, MoreThan, NotEqualTo |
| `firstValue` | The first value to be used, if conditional logic is running. | [ValueSource](value-source.html) |
| `secondValue` | The second value to be used, if conditional logic is running. | [ValueSource](value-source.html) |
| `playerFilter` | The type of player filter to be used. Use NonPlayerOnly to only allow objects to activate this Activator; otherwise, use the corresponding type of player filter you want.<br><br>If the object / player does not match the filter, the rest of the Activator's logic will not run. | PlayerFilterMode: NoFilter, NonPlayerOnly, PlayerOnly, LocalPlayerOnly, HostPlayerOnly |
| `playerTeamRequirementType` | The type of team requirement check to be used. Note that if the activator source is not given, the team requirement check will be ignored, and the rest of the Activator's logic will run as normal. | PlayerTeamRequirementType: NoRequirement, SpecificTeam, AnyTeamExcept |
| `playerStatRequirementType` | The type of stat requirement check to be used. Note that if the activator source is not given, the stat requirement check will be ignored, and the rest of the Activator's logic will run as normal. | PlayerStatRequirementType: NoRequirement, MoreThan, EqualTo, LessThan |
| `actionDelay` | The delay before the Activator's logic will be run. Note that all logic checks are performed only once when the Activator is activated, and will not be re-checked after the delay. | float (decimal value) |
| `cooldown` | The minimum time before the activator can run again. Note that this is the cooldown between **any** activation, including ones where the Activator's logic did not run due to failing a logic check. | float (decimal value) |

# Generic Activator
The general purpose Activator, which has a variety of actions that interact with Syncers and other Activators in simple ways. Use it to enable/disable objects, trigger other Activators, modify HealthSyncers/IntSyncers, or set Animator parameters.

| Variable | Definition | Type |
| --- | --- | --- |
| `authorityRequirement` | The required authority of the player running the logic. Acts as a logic check that is performed after all other logic checks. | AuthorityRequirement: OnlyHost, OnlyLocalPlayer, Everyone |
| `objectsToEnable` | The list of objects to be enabled. | GameObjectSyncer[] (multiple values allowed) |
| `objectsToDisable` | The list of objects to be disabled. | GameObjectSyncer[] (multiple values allowed) |
| `randomObjectToEnable` | The list of objects that may be enabled. When logic is running, a random object from this list will be enabled. | GameObjectSyncer[] (multiple values allowed) |
| `randomObjectToDisable` | The list of objects that may be disabled. When logic is running, a random object from this list will be disabled. | GameObjectSyncer[] (multiple values allowed) |
| `randomActivatorToTrigger` | The list of Activators that may be activated. When logic is running, a random Activator from this list will be activated. | Activator[] (multiple values allowed) |
| `animatorActions` | The list of Animator actions to be performed. | [AnimatorActionData](#animator-action-data)[] (multiple values allowed) |
| `activatorActions` | The list of Activators to be activated. | Activator[] (multiple values allowed) |
| `healthSyncerActions` | The list of HealthSyncer actions to be performed. | [HealthSyncerActionData](#health-syncer-action-data)[] (multiple values allowed) |
| `intSyncerActions` | The list of IntSyncer actions to be performed. | [IntSyncerActionData](#int-syncer-action-data)[] (multiple values allowed) |

# Target Activator
This Activator specifically acts on a given target. It can be set to Dynamic mode to use the Activator target, or Preset mode to use a specific object.

| Variable | Definition | Type |
| --- | --- | --- |
| `targetMode` | The type of target to be used. Set to Dynamic for the Activator target, or Preset to use a specific object. | TargetActivatorTargetMode: Dynamic, Preset |
| `presetTarget` | The target object to be used, if targetMode is set to Preset. | GameObject |
| `affectPlayers` | Whether or not to run special player-specific logic. | bool (true or false) |
| `playerDamage` | Damage to be dealt to the local player. Only applied when affectPlayers is true, and the target is the local player. | short (whole number, -32,768 to 32,767) |
| `applyForce` | Whether or not to run logic to apply forces to a Rigidbody. | bool (true or false) |
| `force` | The amount and direction of force to be applied. | Vector3 (3D coordinate value, may be directional) |
| `relativeForceMode` | The type of orientation the force is applied in. **World** applies the force as-is, **Self** applies the force relative to the TargetActivator's direction, **Target** applies the force relative to the target's direction, and **Orbital** applies the force facing from the target to the TargetActivator. | RelativeForceMode: World, Self, Target, Orbital |
| `forceMode` | The way the force is applied. **Force** applies the force over time and is affected by mass, **Acceleration** applies the force over time and is not affected by mass, **Impulse** applies the force instantly and is affected by mass, **VelocityChange** applies the force instantly and is not affected by mass, and **VelocityOverwrite** directly sets the Rigidbody's velocity to the force being applied. | TargetActivatorForceMode: Force, Acceleration, Impulse, VelocityChange, VelocityOverwrite |
| `teleportToOriginalTarget` | If true, use the Activator target as a teleport destination, and use the presetTarget as the object to teleport. targetMode must be set to "Preset" for this to function. | bool (true or false) |
| `teleportToPlayerCamera` | If true, teleportToOriginalTarget is true, and the Activator target is a Player, use the Player's camera as a teleport destination. | bool (true or false) |
| `teleport` | The teleport destination to use (if teleportToOriginalTarget is false). | Transform |
| `useTeleportLocationRotation` | If true, the teleportee's rotation will be set to the rotation of the teleport destination. | bool (true or false) |
| `keepOffsetWhenTeleporting` | If true, the teleport destination will be offset by the relative positional offset between the teleportee and this TargetActivator. | bool (true or false) |

# Value sources

Conditional logic and MathActivator calculations can read values from constants, IntSyncer, HealthSyncer, room info, or trigger source data.

# Action Data

ActionData is a type of data used in GenericActivators, which tells the logic what to do for certain actions.

There are 3 types of ActionData: AnimatorActionData, HealthSyncerActionData, and IntSyncerActionData.

## AnimatorActionData

Contains data relating to modifying the state of AnimatorSyncers.

| Variable | Definition | Type |
| --- | --- | --- |
| `animatorSyncer` | The AnimatorSyncer that will be affected by the action. | AnimatorSyncer |
| `actionType` | The type of action to be performed. | AnimatorActionType: SetFloat, SetRandomFloatFrom0To1, SetInteger, SetBool, SetTrigger, ResetTrigger |
| `parameter` | The parameter to be modified on the AnimatorSyncer. | string (plain text value) |
| `floatValue` | The value to be used (if modifying a float value). | float (decimal number) |
| `intValue` | The value to be used (if modifying an int value). | integer (whole number) |
| `boolValue` | The value to be used (if modifying a bool value). | bool (true or false) |

## HealthSyncerActionData

Contains data relating to modifying the state of HealthSyncers.

| Variable | Definition | Type |
| --- | --- | --- |
| `healthSyncer` | The HealthSyncer that will be affected by the action. | HealthSyncer |
| `actionType` | The type of action to be performed. | HealthSyncerActionType: ChangeValue, SetValue, DynamicFromDamageableTrigger |
| `amount` | The value to be used. | integer (whole number) |

## IntSyncerActionData

Contains data relating to modifying the state of IntSyncers.

| Variable | Definition | Type |
| --- | --- | --- |
| `hintSyncer` | The IntSyncer that will be affected by the action. | IntSyncer |
| `actionType` | The type of action to be performed. | HealthSyncerActionType: ChangeValue, SetValue, DynamicFromDamageableTrigger |
| `amount` | The value to be used. | integer (whole number) |

