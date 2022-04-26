This documentation is aimed at modders and has been automatically generated for version `release-20210321` of OpenRA. Please do not edit it directly, but instead add new `[Desc("String")]` tags to the source code.

Listed below are all traits with their properties and their default values plus developer commentary:

## OpenRA.Mods.Cnc.Traits

### AttackLeap

#### Move onto the target then execute the attack.

Inherits from: [`AttackFrontalInfo`](#attackfrontalinfo), [`AttackBaseInfo`](#attackbaseinfo), [`PausableConditionalTraitInfo`](#pausableconditionaltraitinfo), [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

Requires trait(s): [`MobileInfo`](#mobileinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Speed | 0c426 | 1D World Distance |  | Leap speed (in WDist units/tick). |
| LeapCondition | attacking | String | GrantedConditionReference | Conditions that last from start of the leap until the attack. |
| Armaments | primary, secondary | Collection of String |  | Armament names |
| Cursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target. |
| OutsideRangeCursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target that is outside of range. |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| AttackRequiresEnteringCell | False | Boolean |  | Does the attack type require the attacker to enter the target's cell? |
| TargetFrozenActors | False | Boolean |  | Allow firing into the fog to target frozen actors without requiring force-fire. |
| ForceFireIgnoresActors | False | Boolean |  | Force-fire mode ignores actors and targets the ground instead. |
| OutsideRangeRequiresForceFire | False | Boolean |  | Force-fire mode is required to enable targeting against targets outside of range. |
| Voice | Action | String | VoiceReference |  |
| FacingTolerance | 512 | 1D World Angle |  | Tolerance for attack angle. Range [0, 512], 512 covers 360 degrees. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### AttackPopupTurreted

#### Actor's turret rises from the ground before attacking.

Inherits from: [`AttackTurretedInfo`](#attackturretedinfo), [`AttackFollowInfo`](#attackfollowinfo), [`AttackBaseInfo`](#attackbaseinfo), [`PausableConditionalTraitInfo`](#pausableconditionaltraitinfo), [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

Requires trait(s): [`BuildingInfo`](#buildinginfo), [`TurretedInfo`](#turretedinfo), [`WithEmbeddedTurretSpriteBodyInfo`](#withembeddedturretspritebodyinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| CloseDelay | 125 | Integer |  | How many game ticks should pass before closing the actor's turret. |
| DefaultFacing | 0 | 1D World Angle |  |  |
| ClosedDamageMultiplier | 50 | Integer |  | The percentage of damage that is received while this actor is closed. |
| OpeningSequence | opening | String | SequenceReference(None) | Sequence to play when opening. |
| ClosingSequence | closing | String | SequenceReference(None) | Sequence to play when closing. |
| ClosedIdleSequence | closed-idle | String | SequenceReference(None) | Idle sequence to play when closed. |
| Body | body | String |  | Which sprite body to play the animation on. |
| Turrets | primary | Collection of String |  | Turret names |
| OpportunityFire | True | Boolean |  | Automatically acquire and fire on targets of opportunity when not actively attacking. |
| PersistentTargeting | True | Boolean |  | Keep firing on targets even after attack order is cancelled |
| RangeMargin | 1c0 | 1D World Distance |  | Range to stay away from min and max ranges to give some leeway if the target starts moving. |
| Armaments | primary, secondary | Collection of String |  | Armament names |
| Cursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target. |
| OutsideRangeCursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target that is outside of range. |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| AttackRequiresEnteringCell | False | Boolean |  | Does the attack type require the attacker to enter the target's cell? |
| TargetFrozenActors | False | Boolean |  | Allow firing into the fog to target frozen actors without requiring force-fire. |
| ForceFireIgnoresActors | False | Boolean |  | Force-fire mode ignores actors and targets the ground instead. |
| OutsideRangeRequiresForceFire | False | Boolean |  | Force-fire mode is required to enable targeting against targets outside of range. |
| Voice | Action | String | VoiceReference |  |
| FacingTolerance | 512 | 1D World Angle |  | Tolerance for attack angle. Range [0, 512], 512 covers 360 degrees. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### AttackTDGunboatTurreted

#### Actor has a visual turret used to attack.

Inherits from: [`AttackTurretedInfo`](#attackturretedinfo), [`AttackFollowInfo`](#attackfollowinfo), [`AttackBaseInfo`](#attackbaseinfo), [`PausableConditionalTraitInfo`](#pausableconditionaltraitinfo), [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

Requires trait(s): [`TDGunboatInfo`](#tdgunboatinfo), [`TurretedInfo`](#turretedinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Turrets | primary | Collection of String |  | Turret names |
| OpportunityFire | True | Boolean |  | Automatically acquire and fire on targets of opportunity when not actively attacking. |
| PersistentTargeting | True | Boolean |  | Keep firing on targets even after attack order is cancelled |
| RangeMargin | 1c0 | 1D World Distance |  | Range to stay away from min and max ranges to give some leeway if the target starts moving. |
| Armaments | primary, secondary | Collection of String |  | Armament names |
| Cursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target. |
| OutsideRangeCursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target that is outside of range. |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| AttackRequiresEnteringCell | False | Boolean |  | Does the attack type require the attacker to enter the target's cell? |
| TargetFrozenActors | False | Boolean |  | Allow firing into the fog to target frozen actors without requiring force-fire. |
| ForceFireIgnoresActors | False | Boolean |  | Force-fire mode ignores actors and targets the ground instead. |
| OutsideRangeRequiresForceFire | False | Boolean |  | Force-fire mode is required to enable targeting against targets outside of range. |
| Voice | Action | String | VoiceReference |  |
| FacingTolerance | 512 | 1D World Angle |  | Tolerance for attack angle. Range [0, 512], 512 covers 360 degrees. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### AttackTesla

#### Implements the charge-then-burst attack logic specific to the RA tesla coil.

Inherits from: [`AttackBaseInfo`](#attackbaseinfo), [`PausableConditionalTraitInfo`](#pausableconditionaltraitinfo), [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| MaxCharges | 1 | Integer |  | How many charges this actor has to attack with, once charged. |
| ReloadDelay | 120 | Integer |  | Reload time for all charges (in ticks). |
| InitialChargeDelay | 22 | Integer |  | Delay for initial charge attack (in ticks). |
| ChargeDelay | 3 | Integer |  | Delay between charge attacks (in ticks). |
| ChargeAudio |  | String |  | Sound to play when actor charges. |
| Armaments | primary, secondary | Collection of String |  | Armament names |
| Cursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target. |
| OutsideRangeCursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target that is outside of range. |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| AttackRequiresEnteringCell | False | Boolean |  | Does the attack type require the attacker to enter the target's cell? |
| TargetFrozenActors | False | Boolean |  | Allow firing into the fog to target frozen actors without requiring force-fire. |
| ForceFireIgnoresActors | False | Boolean |  | Force-fire mode ignores actors and targets the ground instead. |
| OutsideRangeRequiresForceFire | False | Boolean |  | Force-fire mode is required to enable targeting against targets outside of range. |
| Voice | Action | String | VoiceReference |  |
| FacingTolerance | 512 | 1D World Angle |  | Tolerance for attack angle. Range [0, 512], 512 covers 360 degrees. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### ClonesProducedUnits

#### Creates a free duplicate of produced units.

Inherits from: [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

Requires trait(s): [`ExitInfo`](#exitinfo), [`ProductionInfo`](#productioninfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| CloneableTypes |  | Collection of CloneableType | Require | Uses the "Cloneable" trait to determine whether or not we should clone a produced unit. |
| ProductionType |  | String | Require | e.g. Infantry, Vehicles, Aircraft, Buildings |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### TiberianSunRefinery

Inherits from: [`RefineryInfo`](#refineryinfo), [`TraitInfo`](#traitinfo).

Requires trait(s): [`WithSpriteBodyInfo`](#withspritebodyinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| DockAngle | 0 | 1D World Angle |  | Actual harvester facing when docking. |
| DockOffset | 0,0 | 2D Cell Vector |  | Docking cell relative to top-left cell. |
| IsDragRequired | False | Boolean |  | Does the refinery require the harvester to be dragged in? |
| DragOffset | 0,0,0 | 3D World Vector |  | Vector by which the harvester will be dragged when docking. |
| DragLength | 0 | Integer |  | In how many steps to perform the dragging? |
| UseStorage | True | Boolean |  | Store resources in silos. Adds cash directly without storing if set to false. |
| DiscardExcessResources | False | Boolean |  | Discard resources once silo capacity has been reached. |
| ShowTicks | True | Boolean |  |  |
| TickLifetime | 30 | Integer |  |  |
| TickVelocity | 2 | Integer |  |  |
| TickRate | 10 | Integer |  |  |

#

### Chronoshiftable

#### Can be teleported via Chronoshift power.

Inherits from: [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ExplodeInstead | False | Boolean |  | Should the actor die instead of being teleported? |
| DamageTypes |  | Collection of DamageType |  | Types of damage that this trait causes to self when 'ExplodeInstead' is true or the return-to-origin is blocked. Leave empty for no damage types. |
| ChronoshiftSound | chrono2.aud | String |  |  |
| ReturnToOrigin | True | Boolean |  | Should the actor return to its previous location after the chronoshift wore out? |
| TimeBarColor | FFFFFF | Color (RRGGBB[AA] notation) |  | The color the bar of the 'return-to-origin' logic has. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### ClassicFacingBodyOrientation

#### Fudge the coordinate system angles like the early games (for sprite sequences that use classic facing fudge).

Inherits from: [`BodyOrientationInfo`](#bodyorientationinfo), [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| QuantizedFacings | -1 | Integer |  | Number of facings for gameplay calculations. -1 indicates auto-detection from another trait. |
| CameraPitch | 113 | 1D World Angle |  | Camera pitch for rotation calculations. |
| UseClassicPerspectiveFudge | True | Boolean |  | Fudge the coordinate system angles to simulate non-top-down perspective in mods with square cells. |

#

### Cloneable

#### Actors with the "ClonesProducedUnits" trait will produce a free duplicate of me.

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types |  | Collection of CloneableType | Require | This unit's cloneable type is: |

#

### ConyardChronoReturn

#### Implements the special case handling for the Chronoshiftable return on a construction yard. If ReturnOriginalActorOnCondition evaluates true and the actor is not being sold then OriginalActor will be returned to the origin. Otherwise, a vortex animation is played and damage is dealt each tick, ignoring modifiers.

Inherits from: [`TraitInfo`](#traitinfo).

Requires trait(s): [`HealthInfo`](#healthinfo), [`WithSpriteBodyInfo`](#withspritebodyinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Sequence | pdox | String | SequenceReference(None) | Sequence name with the baked-in vortex animation |
| Body | body | String |  | Sprite body to play the vortex animation on. |
| Condition |  | String | GrantedConditionReference | Condition to grant while the vortex animation plays. |
| Damage | 1000 | Integer |  | Amount of damage to apply each tick while the vortex animation plays. |
| DamageTypes |  | Collection of DamageType |  | Apply the damage using these damagetypes. |
| ReturnOriginalActorOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition under which to teleport a replacement actor instead of triggering the vortex. |
| OriginalActor | mcv | String | ActorReference(OpenRA.Mods.Common.Traits.MobileInfo, OpenRA.Mods.Common, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null) | Replacement actor to create when ReturnOriginalActorOnCondition evaluates true. |
| Facing | 384 | 1D World Angle |  | Facing of the returned actor. |
| ChronoshiftSound | chrono2.aud | String |  |  |
| TimeBarColor | FFFFFF | Color (RRGGBB[AA] notation) |  | The color the bar of the 'return-to-origin' logic has. |

#

### DisguiseTooltip

#### Overrides the default Tooltip when this actor is disguised (aids in deceiving enemy players).

Inherits from: [`TooltipInfo`](#tooltipinfo), [`TooltipInfoBase`](#tooltipinfobase), [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

Requires trait(s): [`DisguiseInfo`](#disguiseinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| GenericName |  | String |  | An optional generic name (i.e. "Soldier" or "Structure")to be shown to chosen players. |
| GenericStancePrefix | True | Boolean |  | Prefix generic tooltip name with 'Ally/Neutral/EnemyPrefix'. |
| AllyPrefix | Allied | String |  | Prefix to display in the tooltip for allied units. |
| NeutralPrefix |  | String |  | Prefix to display in the tooltip for neutral units. |
| EnemyPrefix | Enemy | String |  | Prefix to display in the tooltip for enemy units. |
| GenericVisibility | None | PlayerRelationship |  | Player stances that the generic name should be shown to. |
| ShowOwnerRow | True | Boolean |  | Show the actor's owner and their faction flag |
| Name |  | String |  |  |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### Disguise

#### Provides access to the disguise command, which makes the actor appear to be another player's actor.

Inherits from: [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Voice | Action | String | VoiceReference |  |
| DisguisedCondition |  | String | GrantedConditionReference | The condition to grant to self while disguised. |
| ValidRelationships | Enemy, Neutral, Ally | PlayerRelationship |  | Player relationships the owner of the disguise target needs. |
| TargetTypes | Disguise | Collection of TargetableType |  | Target types of actors that this actor disguise as. |
| RevealDisguiseOn | Attack | RevealDisguiseType |  | Triggers which cause the actor to drop it's disguise. Possible values: None, Attack, Damaged, Unload, Infiltrate, Demolish, Move. |
| DisguisedAsConditions |  | Dictionary with Key: String, Value: String | ActorReference(None) | Conditions to grant when disguised as specified actor. A dictionary of [actor id]: [condition]. |
| Cursor | ability | String | CursorReference(0) | Cursor to display when hovering over a valid actor to disguise as. |

#

### DrainPrerequisitePowerOnDamage

#### Converts damage to a charge level of a GrantPrerequisiteChargeDrainPower.

Inherits from: [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| OrderName | GrantPrerequisiteChargeDrainPowerInfoOrder | String |  | The OrderName of the GrantPrerequisiteChargeDrainPower to drain. |
| DamageMultiplier | 1 | Integer |  | Damage is multiplied by this number when converting damage to drain ticks. |
| DamageDivisor | 600 | Integer |  | Damage is divided by this number when converting damage to drain ticks. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### EdibleByLeap

#### Allows this actor to be the target of an attack leap.

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`TraitInfo`](#traitinfo).


#

### EnergyWall

#### Will open and be passable for actors that appear friendly when there are no enemies in range.

Inherits from: [`BuildingInfo`](#buildinginfo), [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Weapon |  | String | Require, WeaponReference | The weapon to attack units on top of the wall with when activated. |
| ActiveCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to activate this trait. |
| TerrainTypes |  | Set of String |  | Where you are allowed to place the building (Water, Clear, ...) |
| Footprint |  | Dictionary with Key: 2D Cell Vector, Value: FootprintCellType |  | x means cell is blocked, capital X means blocked but not counting as targetable,  = means part of the footprint but passable, _ means completely empty. |
| Dimensions | 1,1 | 2D Cell Vector |  |  |
| LocalCenterOffset | 0,0,0 | 3D World Vector |  | Shift center of the actor by this offset. |
| RequiresBaseProvider | False | Boolean |  |  |
| AllowInvalidPlacement | False | Boolean |  |  |
| AllowPlacementOnResources | False | Boolean |  |  |
| RemoveSmudgesOnBuild | True | Boolean |  | Clear smudges from underneath the building footprint. |
| RemoveSmudgesOnSell | True | Boolean |  | Clear smudges from underneath the building footprint on sell. |
| RemoveSmudgesOnTransform | True | Boolean |  | Clear smudges from underneath the building footprint on transform. |
| BuildSounds |  | Collection of String |  |  |
| UndeploySounds |  | Collection of String |  |  |

#

### FrozenUnderFogUpdatedByGps

#### Updates frozen actors of actors that change owners, are sold or die whilst having an active GPS power.

Inherits from: [`TraitInfo`](#traitinfo).

Requires trait(s): [`FrozenUnderFogInfo`](#frozenunderfoginfo).


#

### GpsDot

#### Show an indicator revealing the actor underneath the fog when a GPSWatcher is activated.

Inherits from: [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Image | gpsdot | String |  | Sprite collection for symbols. |
| String | Infantry | String | SequenceReference(Image) | Sprite used for this actor. |
| IndicatorPalettePrefix | player | String | PaletteReference(True) |  |

#

### GpsWatcher

#### Required for `GpsPower`. Attach this to the player actor.

Inherits from: [`TraitInfo`](#traitinfo).


#

### HarvesterHuskModifier

Inherits from: [`TraitInfo`](#traitinfo).

Requires trait(s): [`HarvesterInfo`](#harvesterinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| FullHuskActor |  | String | ActorReference(None) |  |
| FullnessThreshold | 50 | Integer |  |  |

#

### InfiltrateForCash

#### Funds are transferred from the owner to the infiltrator.

Inherits from: [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types |  | Collection of TargetableType |  | The `TargetTypes` from `Targetable` that are allowed to enter. |
| Percentage | 100 | Integer |  | Percentage of the victim's resources that will be stolen. |
| Minimum | -1 | Integer |  | Amount of guaranteed funds to claim when the victim does not have enough resources. When negative, the production price of the infiltrating actor will be used instead. |
| Maximum | 2147483647 | Integer |  | Maximum amount of funds which will be stolen. |
| InfiltratedNotification |  | String | NotificationReference(Speech) | Sound the victim will hear when they get robbed. |
| InfiltrationNotification |  | String | NotificationReference(Speech) | Sound the perpetrator will hear after successful infiltration. |
| ShowTicks | True | Boolean |  | Whether to show the cash tick indicators rising from the actor. |

#

### InfiltrateForDecoration

#### Reveals a decoration sprite to the indicated players when infiltrated.

Inherits from: [`WithDecorationInfo`](#withdecorationinfo), [`WithDecorationBaseInfo`](#withdecorationbaseinfo), [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types |  | Collection of TargetableType |  | The `TargetTypes` from `Targetable` that are allowed to enter. |
| Image |  | String |  | Image used for this decoration. Defaults to the actor's type. |
| Sequence |  | String | Require, SequenceReference(Image) | Sequence used for this decoration (can be animated). |
| Palette | chrome | String | PaletteReference(IsPlayerPalette) | Palette to render the sprite in. Reference the world actor's PaletteFrom* traits. |
| IsPlayerPalette | False | Boolean |  | Custom palette is a player palette BaseName |
| Position | TopLeft | String |  | Position in the actor's selection box to draw the decoration. |
| ValidRelationships | Ally | PlayerRelationship |  | Player relationships who can view the decoration. |
| RequiresSelection | False | Boolean |  | Should this be visible only when selected? |
| Margin | 0,0 | 2D Integer |  | Offset sprite center position from the selection box edge. |
| Offsets |  | Dictionary with Key: BooleanExpression, Value: 2D Integer |  | Screen-space offsets to apply when defined conditions are enabled. A dictionary of [condition string]: [x, y offset]. |
| BlinkInterval | 5 | Integer |  | The number of ticks that each step in the blink pattern in active. |
| BlinkPattern |  | Collection of BlinkState |  | A pattern of ticks (BlinkInterval long) where the decoration is visible or hidden. |
| BlinkPatterns |  | Dictionary with Key: BooleanExpression, Value: Collection of BlinkState |  | Override blink conditions to use when defined conditions are enabled. A dictionary of [condition string]: [pattern]. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### InfiltrateForExploration

#### Steal and reset the owner's exploration.

Inherits from: [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types |  | Collection of TargetableType |  | The `TargetTypes` from `Targetable` that are allowed to enter. |
| InfiltratedNotification |  | String | NotificationReference(Speech) | Sound the victim will hear when they get sabotaged. |
| InfiltrationNotification |  | String | NotificationReference(Speech) | Sound the perpetrator will hear after successful infiltration. |

#

### InfiltrateForPowerOutage

Inherits from: [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types |  | Collection of TargetableType |  | The `TargetTypes` from `Targetable` that are allowed to enter. |
| Duration | 500 | Integer |  | Measured in ticks. |
| InfiltratedNotification |  | String | NotificationReference(Speech) | Sound the victim will hear when they get sabotaged. |
| InfiltrationNotification |  | String | NotificationReference(Speech) | Sound the perpetrator will hear after successful infiltration. |

#

### InfiltrateForSupportPower

Inherits from: [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Proxy |  | String | ActorReference(None), Require |  |
| Types |  | Collection of TargetableType |  | The `TargetTypes` from `Targetable` that are allowed to enter. |
| InfiltratedNotification |  | String | NotificationReference(Speech) | Sound the victim will hear when technology gets stolen. |
| InfiltrationNotification |  | String | NotificationReference(Speech) | Sound the perpetrator will hear after successful infiltration. |

#

### InfiltrateForSupportPowerReset

Inherits from: [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types |  | Collection of TargetableType |  | The `TargetTypes` from `Targetable` that are allowed to enter. |
| InfiltratedNotification |  | String | NotificationReference(Speech) | Sound the victim will hear when technology gets stolen. |
| InfiltrationNotification |  | String | NotificationReference(Speech) | Sound the perpetrator will hear after successful infiltration. |

#

### InfiltrateForTransform

#### Transform into a different actor type.

Inherits from: [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| IntoActor |  | String | ActorReference(None), Require |  |
| ForceHealthPercentage | 0 | Integer |  |  |
| SkipMakeAnims | True | Boolean |  |  |
| Types |  | Collection of TargetableType |  | The `TargetTypes` from `Targetable` that are allowed to enter. |

#

### Infiltrates

Inherits from: [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types |  | Collection of TargetableType |  | The `TargetTypes` from `Targetable` that are allowed to enter. |
| Voice | Action | String | VoiceReference |  |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| ValidRelationships | Enemy, Neutral | PlayerRelationship |  | Player relationships the owner of the infiltration target needs. |
| EnterBehaviour | Dispose | EnterBehaviour |  | Behaviour when entering the target. Possible values are Exit, Suicide, Dispose. |
| Notification |  | String | NotificationReference(Speech) | Notification to play when a target is infiltrated. |
| PlayerExperience | 0 | Integer |  | Experience to grant to the infiltrating player. |
| EnterCursor | enter | String | CursorReference(0) | Cursor to display when able to infiltrate the target actor. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### MadTank

Inherits from: [`TraitInfo`](#traitinfo).

Requires trait(s): [`ExplodesInfo`](#explodesinfo), [`WithFacingSpriteBodyInfo`](#withfacingspritebodyinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ThumpSequence | piston | String | SequenceReference(None) |  |
| ThumpInterval | 8 | Integer |  |  |
| ThumpDamageWeapon | MADTankThump | String | WeaponReference |  |
| ChargeDelay | 96 | Integer |  | Measured in ticks. |
| ChargeSound | madchrg2.aud | String |  |  |
| DetonationDelay | 42 | Integer |  | Measured in ticks. |
| DetonationSound | madexplo.aud | String |  |  |
| DetonationWeapon | MADTankDetonate | String | WeaponReference |  |
| DriverActor | e1 | String | ActorReference(None) |  |
| Voice | Action | String | VoiceReference |  |
| DeployedCondition |  | String | GrantedConditionReference | The condition to grant to self while deployed. |
| DamageTypes |  | Collection of DamageType |  | Types of damage that this trait causes to self while self-destructing. Leave empty for no damage types. |
| AttackCursor | attack | String | CursorReference(0) | Cursor to display when targeting. |
| DeployCursor | deploy | String | CursorReference(0) | Cursor to display when able to set up the detonation sequence. |

#

### Mine

Inherits from: [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| CrushClasses |  | Collection of CrushClass |  |  |
| AvoidFriendly | True | Boolean |  |  |
| BlockFriendly | True | Boolean |  |  |
| DetonateClasses |  | Collection of CrushClass |  |  |

#

### MineImmune

#### Tag trait for stuff that should not trigger mines.

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`TraitInfo`](#traitinfo).


#

### Minelayer

Inherits from: [`TraitInfo`](#traitinfo).

Requires trait(s): [`RearmableInfo`](#rearmableinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Mine | minv | String | ActorReference(None) |  |
| AmmoPoolName | primary | String |  |  |
| MinefieldDepth | 1c512 | 1D World Distance |  |  |
| Voice | Action | String | VoiceReference | Voice to use when ordered to lay a minefield. |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line when laying mines. |
| TileValidName | build-valid | String |  | Sprite overlay to use for valid minefield cells. |
| TileInvalidName | build-invalid | String |  | Sprite overlay to use for invalid minefield cells. |
| TileUnknownName | build-unknown | String |  | Sprite overlay to use for minefield cells hidden behind fog or shroud. |
| TerrainTypes |  | Set of String |  | Only allow laying mines on listed terrain types. Leave empty to allow all terrain types. |
| DeployCursor | deploy | String | CursorReference(0) | Cursor to display when able to lay a mine. |
| DeployBlockedCursor | deploy-blocked | String | CursorReference(0) | Cursor to display when unable to lay a mine. |
| AbilityCursor | ability | String | CursorReference(0) | Cursor to display when able to lay a mine. |
| AmmoUsage | 1 | Integer |  | Ammo the minelayer consumes per mine. |

#

### ChronoshiftPaletteEffect

#### Apply palette full screen rotations during chronoshifts. Add this to the world actor.

Inherits from: [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ChronoEffectLength | 60 | Integer |  | Measured in ticks. |

#

### LightPaletteRotator

#### Palette effect used for blinking "animations" on actors.

Inherits from: [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ExcludePalettes |  | Set of String |  | Palettes this effect should not apply to. |
| TimeStep | 0.5 | Real Number |  | 'Speed' at which the effect cycles through palette indices. |
| ModifyIndex | 103 | Integer |  | Palette index to map to rotating color indices. |
| RotationIndices | 230, 231, 232, 233, 234, 235, 236, 237, 238, 239, 238, 237, 236, 235, 234, 233, 232, 231 | Collection of Integer |  | Palette indices to rotate through. |

#

### PortableChrono

Inherits from: [`PausableConditionalTraitInfo`](#pausableconditionaltraitinfo), [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ChargeDelay | 500 | Integer |  | Cooldown in ticks until the unit can teleport. |
| HasDistanceLimit | True | Boolean |  | Can the unit teleport only a certain distance? |
| MaxDistance | 12 | Integer |  | The maximum distance in cells this unit can teleport (only used if HasDistanceLimit = true). |
| ChronoshiftSound | chrotnk1.aud | String |  | Sound to play when teleporting. |
| DeployCursor | deploy | String | CursorReference(0) | Cursor to display when able to deploy the actor. |
| DeployBlockedCursor | deploy-blocked | String | CursorReference(0) | Cursor to display when unable to deploy the actor. |
| TargetCursor | chrono-target | String | CursorReference(0) | Cursor to display when targeting a teleport location. |
| TargetBlockedCursor | move-blocked | String | CursorReference(0) | Cursor to display when the targeted location is blocked. |
| KillCargo | True | Boolean |  | Kill cargo on teleporting. |
| FlashScreen | False | Boolean |  | Flash the screen on teleporting. |
| Voice | Action | String | VoiceReference |  |
| CircleColor | 7CFC0080 | Color (RRGGBB[AA] notation) |  | Range circle color. |
| CircleWidth | 1 | Real Number |  | Range circle line width. |
| CircleBorderColor | 00000060 | Color (RRGGBB[AA] notation) |  | Range circle border color. |
| CircleBorderWidth | 3 | Real Number |  | Range circle border width. |
| TargetLineColor | 7CFC00 | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### WithBuildingBib

Inherits from: [`TraitInfo`](#traitinfo).

Requires trait(s): [`BuildingInfo`](#buildinginfo), [`RenderSpritesInfo`](#renderspritesinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Sequence | bib | String | SequenceReference(None) |  |
| Palette | terrain | String | PaletteReference(False) |  |
| HasMinibib | False | Boolean |  |  |

#

### ResourcePurifier

#### Gives additional cash when resources are delivered to refineries.

Inherits from: [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Modifier | 0 | Integer | Require | Percentage value of the resource to grant as cash. |
| ShowTicks | True | Boolean |  | Whether to show the cash tick indicators rising from the actor. |
| TickLifetime | 30 | Integer |  | How long the cash ticks stay on the screen. |
| TickRate | 10 | Integer |  | How often the cash ticks can appear. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### AttackOrderPower

Inherits from: [`SupportPowerInfo`](#supportpowerinfo), [`PausableConditionalTraitInfo`](#pausableconditionaltraitinfo), [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

Requires trait(s): [`AttackBaseInfo`](#attackbaseinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| CircleColor | FF0000 | Color (RRGGBB[AA] notation) |  | Range circle color. |
| CircleWidth | 1 | Real Number |  | Range circle line width. |
| CircleBorderColor | 00000060 | Color (RRGGBB[AA] notation) |  | Range circle border color. |
| CircleBorderWidth | 3 | Real Number |  | Range circle border width. |
| ChargeInterval | 0 | Integer |  | Measured in ticks. |
| IconImage | icon | String |  |  |
| Icon |  | String | SequenceReference(IconImage) | Icon sprite displayed in the support power palette. |
| IconPalette | chrome | String | PaletteReference(False) | Palette used for the icon. |
| Name |  | String |  |  |
| Description |  | String |  |  |
| AllowMultiple | False | Boolean |  | Allow multiple instances of the same support power. |
| OneShot | False | Boolean |  | Allow this to be used only once. |
| Cursor | ability | String | CursorReference(0) | Cursor to display for using this support power. |
| StartFullyCharged | False | Boolean |  | If set to true, the support power will be fully charged when it becomes available. Normal rules apply for subsequent charges. |
| Prerequisites |  | Collection of String |  |  |
| DetectedSound |  | String |  |  |
| DetectedSpeechNotification |  | String | NotificationReference(Speech) |  |
| BeginChargeSound |  | String |  |  |
| BeginChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| EndChargeSound |  | String |  |  |
| EndChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| SelectTargetSound |  | String |  |  |
| SelectTargetSpeechNotification |  | String | NotificationReference(Speech) |  |
| InsufficientPowerSound |  | String |  |  |
| InsufficientPowerSpeechNotification |  | String | NotificationReference(Speech) |  |
| LaunchSound |  | String |  |  |
| LaunchSpeechNotification |  | String | NotificationReference(Speech) |  |
| IncomingSound |  | String |  |  |
| IncomingSpeechNotification |  | String | NotificationReference(Speech) |  |
| DisplayTimerRelationships | None | PlayerRelationship |  | Defines to which players the timer is shown. |
| DisplayBeacon | False | Boolean |  | Beacons are only supported on the Airstrike, Paratroopers, and Nuke powers |
| BeaconPaletteIsPlayerPalette | True | Boolean |  |  |
| BeaconPalette | player | String | PaletteReference(BeaconPaletteIsPlayerPalette) |  |
| BeaconImage | beacon | String |  |  |
| BeaconPoster |  | String | SequenceReference(BeaconImage) |  |
| BeaconPosterPalette | chrome | String | PaletteReference(False) |  |
| ClockSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconSequence |  | String | SequenceReference(BeaconImage) |  |
| ArrowSequence |  | String | SequenceReference(BeaconImage) |  |
| CircleSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconDelay | 0 | Integer |  | Delay after launch, measured in ticks. |
| DisplayRadarPing | False | Boolean |  |  |
| RadarPingDuration | 125 | Integer |  | Measured in ticks. |
| OrderName | AttackOrderPowerInfoOrder | String |  |  |
| SupportPowerPaletteOrder | 9999 | Integer |  | Sort order for the support power palette. Smaller numbers are presented earlier. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### ChronoshiftPower

Inherits from: [`SupportPowerInfo`](#supportpowerinfo), [`PausableConditionalTraitInfo`](#pausableconditionaltraitinfo), [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Dimensions | 0,0 | 2D Cell Vector | Require | Size of the footprint of the affected area. |
| Footprint |  | String | Require | Actual footprint. Cells marked as x will be affected. |
| Duration | 750 | Integer |  | Ticks until returning after teleportation. |
| TargetOverlayPalette | terrain | String | PaletteReference(False) |  |
| FootprintImage | overlay | String |  |  |
| ValidFootprintSequence | target-valid | String | SequenceReference(FootprintImage) |  |
| InvalidFootprintSequence | target-invalid | String | SequenceReference(FootprintImage) |  |
| SourceFootprintSequence | target-select | String | SequenceReference(FootprintImage) |  |
| KillCargo | True | Boolean |  |  |
| SelectionCursor | chrono-select | String | CursorReference(0) | Cursor to display when selecting targets for the chronoshift. |
| TargetCursor | chrono-target | String | CursorReference(0) | Cursor to display when targeting an area for the chronoshift. |
| TargetBlockedCursor | move-blocked | String | CursorReference(0) | Cursor to display when the targeted area is blocked. |
| ChargeInterval | 0 | Integer |  | Measured in ticks. |
| IconImage | icon | String |  |  |
| Icon |  | String | SequenceReference(IconImage) | Icon sprite displayed in the support power palette. |
| IconPalette | chrome | String | PaletteReference(False) | Palette used for the icon. |
| Name |  | String |  |  |
| Description |  | String |  |  |
| AllowMultiple | False | Boolean |  | Allow multiple instances of the same support power. |
| OneShot | False | Boolean |  | Allow this to be used only once. |
| Cursor | ability | String | CursorReference(0) | Cursor to display for using this support power. |
| StartFullyCharged | False | Boolean |  | If set to true, the support power will be fully charged when it becomes available. Normal rules apply for subsequent charges. |
| Prerequisites |  | Collection of String |  |  |
| DetectedSound |  | String |  |  |
| DetectedSpeechNotification |  | String | NotificationReference(Speech) |  |
| BeginChargeSound |  | String |  |  |
| BeginChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| EndChargeSound |  | String |  |  |
| EndChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| SelectTargetSound |  | String |  |  |
| SelectTargetSpeechNotification |  | String | NotificationReference(Speech) |  |
| InsufficientPowerSound |  | String |  |  |
| InsufficientPowerSpeechNotification |  | String | NotificationReference(Speech) |  |
| LaunchSound |  | String |  |  |
| LaunchSpeechNotification |  | String | NotificationReference(Speech) |  |
| IncomingSound |  | String |  |  |
| IncomingSpeechNotification |  | String | NotificationReference(Speech) |  |
| DisplayTimerRelationships | None | PlayerRelationship |  | Defines to which players the timer is shown. |
| DisplayBeacon | False | Boolean |  | Beacons are only supported on the Airstrike, Paratroopers, and Nuke powers |
| BeaconPaletteIsPlayerPalette | True | Boolean |  |  |
| BeaconPalette | player | String | PaletteReference(BeaconPaletteIsPlayerPalette) |  |
| BeaconImage | beacon | String |  |  |
| BeaconPoster |  | String | SequenceReference(BeaconImage) |  |
| BeaconPosterPalette | chrome | String | PaletteReference(False) |  |
| ClockSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconSequence |  | String | SequenceReference(BeaconImage) |  |
| ArrowSequence |  | String | SequenceReference(BeaconImage) |  |
| CircleSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconDelay | 0 | Integer |  | Delay after launch, measured in ticks. |
| DisplayRadarPing | False | Boolean |  |  |
| RadarPingDuration | 125 | Integer |  | Measured in ticks. |
| OrderName | ChronoshiftPowerInfoOrder | String |  |  |
| SupportPowerPaletteOrder | 9999 | Integer |  | Sort order for the support power palette. Smaller numbers are presented earlier. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### DropPodsPower

Inherits from: [`SupportPowerInfo`](#supportpowerinfo), [`PausableConditionalTraitInfo`](#pausableconditionaltraitinfo), [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| UnitTypes |  | Collection of String | Require, ActorReference([{'ArgumentType': 'System.Type, System.Private.CoreLib, Version=6.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e', 'Value': 'OpenRA.Mods.Common.Traits.AircraftInfo, OpenRA.Mods.Common, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null'}, {'ArgumentType': 'System.Type, System.Private.CoreLib, Version=6.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e', 'Value': 'OpenRA.Mods.Common.Traits.FallsToEarthInfo, OpenRA.Mods.Common, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null'}]) | Drop pod unit |
| Drops | 5,8 | 2D Integer |  | Number of drop pods spawned. |
| PodFacing | 128 | 1D World Angle |  | Sets the approach direction. |
| PodScatter | 3 | Integer |  | Maximum offset from targetLocation |
| EntryEffect | podring | String |  | Effect sequence sprite image |
| EntryEffectSequence | idle | String | SequenceReference(EntryEffect) | Effect sequence to display in the air. |
| EntryEffectPalette | effect | String | PaletteReference(False) |  |
| CameraActor |  | String | ActorReference(None) | Actor to spawn when the attack starts |
| CameraRemoveDelay | 25 | Integer |  | Number of ticks to keep the camera alive |
| Weapon | Vulcan2 | String | WeaponReference | Which weapon to fire |
| WeaponDelay | 0 | Integer |  | Apply the weapon impact this many ticks into the effect |
| ChargeInterval | 0 | Integer |  | Measured in ticks. |
| IconImage | icon | String |  |  |
| Icon |  | String | SequenceReference(IconImage) | Icon sprite displayed in the support power palette. |
| IconPalette | chrome | String | PaletteReference(False) | Palette used for the icon. |
| Name |  | String |  |  |
| Description |  | String |  |  |
| AllowMultiple | False | Boolean |  | Allow multiple instances of the same support power. |
| OneShot | False | Boolean |  | Allow this to be used only once. |
| Cursor | ability | String | CursorReference(0) | Cursor to display for using this support power. |
| StartFullyCharged | False | Boolean |  | If set to true, the support power will be fully charged when it becomes available. Normal rules apply for subsequent charges. |
| Prerequisites |  | Collection of String |  |  |
| DetectedSound |  | String |  |  |
| DetectedSpeechNotification |  | String | NotificationReference(Speech) |  |
| BeginChargeSound |  | String |  |  |
| BeginChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| EndChargeSound |  | String |  |  |
| EndChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| SelectTargetSound |  | String |  |  |
| SelectTargetSpeechNotification |  | String | NotificationReference(Speech) |  |
| InsufficientPowerSound |  | String |  |  |
| InsufficientPowerSpeechNotification |  | String | NotificationReference(Speech) |  |
| LaunchSound |  | String |  |  |
| LaunchSpeechNotification |  | String | NotificationReference(Speech) |  |
| IncomingSound |  | String |  |  |
| IncomingSpeechNotification |  | String | NotificationReference(Speech) |  |
| DisplayTimerRelationships | None | PlayerRelationship |  | Defines to which players the timer is shown. |
| DisplayBeacon | False | Boolean |  | Beacons are only supported on the Airstrike, Paratroopers, and Nuke powers |
| BeaconPaletteIsPlayerPalette | True | Boolean |  |  |
| BeaconPalette | player | String | PaletteReference(BeaconPaletteIsPlayerPalette) |  |
| BeaconImage | beacon | String |  |  |
| BeaconPoster |  | String | SequenceReference(BeaconImage) |  |
| BeaconPosterPalette | chrome | String | PaletteReference(False) |  |
| ClockSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconSequence |  | String | SequenceReference(BeaconImage) |  |
| ArrowSequence |  | String | SequenceReference(BeaconImage) |  |
| CircleSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconDelay | 0 | Integer |  | Delay after launch, measured in ticks. |
| DisplayRadarPing | False | Boolean |  |  |
| RadarPingDuration | 125 | Integer |  | Measured in ticks. |
| OrderName | DropPodsPowerInfoOrder | String |  |  |
| SupportPowerPaletteOrder | 9999 | Integer |  | Sort order for the support power palette. Smaller numbers are presented earlier. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### GpsPower

#### Requires `GpsWatcher` on the player actor.

Inherits from: [`SupportPowerInfo`](#supportpowerinfo), [`PausableConditionalTraitInfo`](#pausableconditionaltraitinfo), [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| RevealDelay | 0 | Integer |  | Delay in ticks between launching and revealing the map. |
| DoorImage | atek | String |  |  |
| DoorSequence | active | String | SequenceReference(DoorImage) |  |
| DoorPalette | player | String | PaletteReference(DoorPaletteIsPlayerPalette) | Palette to use for rendering the launch animation |
| DoorPaletteIsPlayerPalette | True | Boolean |  | Custom palette is a player palette BaseName |
| SatelliteImage | sputnik | String |  |  |
| SatelliteSequence | idle | String | SequenceReference(SatelliteImage) |  |
| SatellitePalette | player | String | PaletteReference(SatellitePaletteIsPlayerPalette) | Palette to use for rendering the satellite projectile |
| SatellitePaletteIsPlayerPalette | True | Boolean |  | Custom palette is a player palette BaseName |
| RequiresActiveRadar | True | Boolean |  | Requires an actor with an online `ProvidesRadar` to show GPS dots. |
| ChargeInterval | 0 | Integer |  | Measured in ticks. |
| IconImage | icon | String |  |  |
| Icon |  | String | SequenceReference(IconImage) | Icon sprite displayed in the support power palette. |
| IconPalette | chrome | String | PaletteReference(False) | Palette used for the icon. |
| Name |  | String |  |  |
| Description |  | String |  |  |
| AllowMultiple | False | Boolean |  | Allow multiple instances of the same support power. |
| OneShot | False | Boolean |  | Allow this to be used only once. |
| Cursor | ability | String | CursorReference(0) | Cursor to display for using this support power. |
| StartFullyCharged | False | Boolean |  | If set to true, the support power will be fully charged when it becomes available. Normal rules apply for subsequent charges. |
| Prerequisites |  | Collection of String |  |  |
| DetectedSound |  | String |  |  |
| DetectedSpeechNotification |  | String | NotificationReference(Speech) |  |
| BeginChargeSound |  | String |  |  |
| BeginChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| EndChargeSound |  | String |  |  |
| EndChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| SelectTargetSound |  | String |  |  |
| SelectTargetSpeechNotification |  | String | NotificationReference(Speech) |  |
| InsufficientPowerSound |  | String |  |  |
| InsufficientPowerSpeechNotification |  | String | NotificationReference(Speech) |  |
| LaunchSound |  | String |  |  |
| LaunchSpeechNotification |  | String | NotificationReference(Speech) |  |
| IncomingSound |  | String |  |  |
| IncomingSpeechNotification |  | String | NotificationReference(Speech) |  |
| DisplayTimerRelationships | None | PlayerRelationship |  | Defines to which players the timer is shown. |
| DisplayBeacon | False | Boolean |  | Beacons are only supported on the Airstrike, Paratroopers, and Nuke powers |
| BeaconPaletteIsPlayerPalette | True | Boolean |  |  |
| BeaconPalette | player | String | PaletteReference(BeaconPaletteIsPlayerPalette) |  |
| BeaconImage | beacon | String |  |  |
| BeaconPoster |  | String | SequenceReference(BeaconImage) |  |
| BeaconPosterPalette | chrome | String | PaletteReference(False) |  |
| ClockSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconSequence |  | String | SequenceReference(BeaconImage) |  |
| ArrowSequence |  | String | SequenceReference(BeaconImage) |  |
| CircleSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconDelay | 0 | Integer |  | Delay after launch, measured in ticks. |
| DisplayRadarPing | False | Boolean |  |  |
| RadarPingDuration | 125 | Integer |  | Measured in ticks. |
| OrderName | GpsPowerInfoOrder | String |  |  |
| SupportPowerPaletteOrder | 9999 | Integer |  | Sort order for the support power palette. Smaller numbers are presented earlier. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### GrantPrerequisiteChargeDrainPower

#### Grants a prerequisite while discharging at a configurable rate.

Inherits from: [`SupportPowerInfo`](#supportpowerinfo), [`PausableConditionalTraitInfo`](#pausableconditionaltraitinfo), [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| DischargeModifier | 300 | Integer |  | Rate at which the power discharges compared to charging |
| Prerequisite |  | String | Require | The prerequisite type that this provides. |
| ActiveText | ACTIVE | String |  | Label to display over the support power icon and in its tooltip while the power is active. |
| AvailableText | READY | String |  | Label to display over the support power icon and in its tooltip while the power is available but not active. |
| ChargeInterval | 0 | Integer |  | Measured in ticks. |
| IconImage | icon | String |  |  |
| Icon |  | String | SequenceReference(IconImage) | Icon sprite displayed in the support power palette. |
| IconPalette | chrome | String | PaletteReference(False) | Palette used for the icon. |
| Name |  | String |  |  |
| Description |  | String |  |  |
| AllowMultiple | False | Boolean |  | Allow multiple instances of the same support power. |
| OneShot | False | Boolean |  | Allow this to be used only once. |
| Cursor | ability | String | CursorReference(0) | Cursor to display for using this support power. |
| StartFullyCharged | False | Boolean |  | If set to true, the support power will be fully charged when it becomes available. Normal rules apply for subsequent charges. |
| Prerequisites |  | Collection of String |  |  |
| DetectedSound |  | String |  |  |
| DetectedSpeechNotification |  | String | NotificationReference(Speech) |  |
| BeginChargeSound |  | String |  |  |
| BeginChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| EndChargeSound |  | String |  |  |
| EndChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| SelectTargetSound |  | String |  |  |
| SelectTargetSpeechNotification |  | String | NotificationReference(Speech) |  |
| InsufficientPowerSound |  | String |  |  |
| InsufficientPowerSpeechNotification |  | String | NotificationReference(Speech) |  |
| LaunchSound |  | String |  |  |
| LaunchSpeechNotification |  | String | NotificationReference(Speech) |  |
| IncomingSound |  | String |  |  |
| IncomingSpeechNotification |  | String | NotificationReference(Speech) |  |
| DisplayTimerRelationships | None | PlayerRelationship |  | Defines to which players the timer is shown. |
| DisplayBeacon | False | Boolean |  | Beacons are only supported on the Airstrike, Paratroopers, and Nuke powers |
| BeaconPaletteIsPlayerPalette | True | Boolean |  |  |
| BeaconPalette | player | String | PaletteReference(BeaconPaletteIsPlayerPalette) |  |
| BeaconImage | beacon | String |  |  |
| BeaconPoster |  | String | SequenceReference(BeaconImage) |  |
| BeaconPosterPalette | chrome | String | PaletteReference(False) |  |
| ClockSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconSequence |  | String | SequenceReference(BeaconImage) |  |
| ArrowSequence |  | String | SequenceReference(BeaconImage) |  |
| CircleSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconDelay | 0 | Integer |  | Delay after launch, measured in ticks. |
| DisplayRadarPing | False | Boolean |  |  |
| RadarPingDuration | 125 | Integer |  | Measured in ticks. |
| OrderName | GrantPrerequisiteChargeDrainPowerInfoOrder | String |  |  |
| SupportPowerPaletteOrder | 9999 | Integer |  | Sort order for the support power palette. Smaller numbers are presented earlier. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### IonCannonPower

Inherits from: [`SupportPowerInfo`](#supportpowerinfo), [`PausableConditionalTraitInfo`](#pausableconditionaltraitinfo), [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| CameraActor |  | String | ActorReference(None) | Actor to spawn when the attack starts |
| CameraRemoveDelay | 25 | Integer |  | Number of ticks to keep the camera alive |
| Effect | ionsfx | String |  | Effect sequence sprite image |
| EffectSequence | idle | String | SequenceReference(Effect) | Effect sequence to display |
| EffectPalette | effect | String | PaletteReference(False) |  |
| Weapon | IonCannon | String | WeaponReference | Which weapon to fire |
| WeaponDelay | 7 | Integer |  | Apply the weapon impact this many ticks into the effect |
| OnFireSound |  | String |  | Sound to instantly play at the targeted area. |
| ChargeInterval | 0 | Integer |  | Measured in ticks. |
| IconImage | icon | String |  |  |
| Icon |  | String | SequenceReference(IconImage) | Icon sprite displayed in the support power palette. |
| IconPalette | chrome | String | PaletteReference(False) | Palette used for the icon. |
| Name |  | String |  |  |
| Description |  | String |  |  |
| AllowMultiple | False | Boolean |  | Allow multiple instances of the same support power. |
| OneShot | False | Boolean |  | Allow this to be used only once. |
| Cursor | ability | String | CursorReference(0) | Cursor to display for using this support power. |
| StartFullyCharged | False | Boolean |  | If set to true, the support power will be fully charged when it becomes available. Normal rules apply for subsequent charges. |
| Prerequisites |  | Collection of String |  |  |
| DetectedSound |  | String |  |  |
| DetectedSpeechNotification |  | String | NotificationReference(Speech) |  |
| BeginChargeSound |  | String |  |  |
| BeginChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| EndChargeSound |  | String |  |  |
| EndChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| SelectTargetSound |  | String |  |  |
| SelectTargetSpeechNotification |  | String | NotificationReference(Speech) |  |
| InsufficientPowerSound |  | String |  |  |
| InsufficientPowerSpeechNotification |  | String | NotificationReference(Speech) |  |
| LaunchSound |  | String |  |  |
| LaunchSpeechNotification |  | String | NotificationReference(Speech) |  |
| IncomingSound |  | String |  |  |
| IncomingSpeechNotification |  | String | NotificationReference(Speech) |  |
| DisplayTimerRelationships | None | PlayerRelationship |  | Defines to which players the timer is shown. |
| DisplayBeacon | False | Boolean |  | Beacons are only supported on the Airstrike, Paratroopers, and Nuke powers |
| BeaconPaletteIsPlayerPalette | True | Boolean |  |  |
| BeaconPalette | player | String | PaletteReference(BeaconPaletteIsPlayerPalette) |  |
| BeaconImage | beacon | String |  |  |
| BeaconPoster |  | String | SequenceReference(BeaconImage) |  |
| BeaconPosterPalette | chrome | String | PaletteReference(False) |  |
| ClockSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconSequence |  | String | SequenceReference(BeaconImage) |  |
| ArrowSequence |  | String | SequenceReference(BeaconImage) |  |
| CircleSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconDelay | 0 | Integer |  | Delay after launch, measured in ticks. |
| DisplayRadarPing | False | Boolean |  |  |
| RadarPingDuration | 125 | Integer |  | Measured in ticks. |
| OrderName | IonCannonPowerInfoOrder | String |  |  |
| SupportPowerPaletteOrder | 9999 | Integer |  | Sort order for the support power palette. Smaller numbers are presented earlier. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### TDGunboat

Inherits from: [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Speed | 28 | Integer |  |  |
| InitialFacing | 256 | 1D World Angle |  | Facing to use when actor spawns. Only 256 and 768 supported. |
| PreviewFacing | 256 | 1D World Angle |  | Facing to use for actor previews (map editor, color picker, etc). Only 256 and 768 supported. |

#

### TransferTimedExternalConditionOnTransform

#### A special case trait that re-grants a timed external condition when this actor transforms. This trait does not work with permanently granted external conditions. This trait changes the external condition source, so cannot be used for conditions that may later be revoked

Inherits from: [`TraitInfo`](#traitinfo).

Requires trait(s): [`TransformsInfo`](#transformsinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require | External condition to transfer |

#

### TransformsNearResources

#### Replace with another actor when a resource spawns adjacent.

Inherits from: [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| IntoActor |  | String | Require, ActorReference(None) |  |
| Offset | 0,0 | 2D Cell Vector |  |  |
| SkipMakeAnims | False | Boolean |  | Don't render the make animation. |
| Type |  | String | Require | Resource type which triggers the transformation. |
| Density | 1 | Integer |  | Resource density threshold which is required. |
| Adjacency | 1 | Integer |  | This many adjacent resource tiles are required. |
| Delay | 1000, 3000 | Collection of Integer |  | The range of time (in ticks) until the transformation starts. |

#

### ShroudPalette

#### Adds the hard-coded shroud palette to the game

Inherits from: [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Name | shroud | String | PaletteDefinition(False), Require | Internal palette name |
| Fog | False | Boolean |  | Palette type |

#

### TSEditorResourceLayer

Inherits from: [`EditorResourceLayerInfo`](#editorresourcelayerinfo), [`TraitInfo`](#traitinfo).

Requires trait(s): [`EditorActorLayerInfo`](#editoractorlayerinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| VeinType | Veins | String |  |  |
| VeinholeActors |  | Set of String | ActorReference(None) | Actor types that should be treated as veins for adjacency. |
| ResourceTypes |  | Dictionary with Key: String, Value: ResourceTypeInfo |  |  |
| RecalculateResourceDensity | False | Boolean |  | Override the density saved in maps with values calculated based on the number of neighbouring resource cells. |

#

### TSResourceLayer

Inherits from: [`ResourceLayerInfo`](#resourcelayerinfo), [`TraitInfo`](#traitinfo).

Requires trait(s): [`BuildingInfluenceInfo`](#buildinginfluenceinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| VeinType | Veins | String |  |  |
| VeinholeActors |  | Set of String | ActorReference(None) | Actor types that should be treated as veins for adjacency. |
| ResourceTypes |  | Dictionary with Key: String, Value: ResourceTypeInfo |  |  |
| RecalculateResourceDensity | False | Boolean |  | Override the density saved in maps with values calculated based on the number of neighbouring resource cells. |

#

### TSShroudPalette

#### Adds the hard-coded shroud palette to the game

Inherits from: [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Name | shroud | String | PaletteDefinition(False), Require | Internal palette name |

#

### TSTiberiumRenderer

#### Renders the Tiberian Sun Tiberium resources. Attach this to the world actor

Inherits from: [`ResourceRendererInfo`](#resourcerendererinfo), [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Ramp1Sequences |  | Dictionary with Key: String, Value: Collection of String |  | Sequences to use for ramp type 1. Dictionary of [resource type]: [list of sequences]. |
| Ramp2Sequences |  | Dictionary with Key: String, Value: Collection of String |  | Sequences to use for ramp type 2. Dictionary of [resource type]: [list of sequences]. |
| Ramp3Sequences |  | Dictionary with Key: String, Value: Collection of String |  | Sequences to use for ramp type 3. Dictionary of [resource type]: [list of sequences]. |
| Ramp4Sequences |  | Dictionary with Key: String, Value: Collection of String |  | Sequences to use for ramp type 4. Dictionary of [resource type]: [list of sequences]. |
| ResourceTypes |  | Dictionary with Key: String, Value: ResourceTypeInfo |  |  |

#

### TSVeinsRenderer

#### Renders the Tiberian Sun Vein resources. Attach this to the world actor

Inherits from: [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ResourceType |  | String | Require | Resource type used for veins. |
| Image | resources | String |  | Sequence image that holds the different variants. |
| Sequence | veins | String | SequenceReference(Image) | Vein sequence name. |
| Palette | terrain | String | PaletteReference(False) | Palette used for rendering the resource sprites. |
| Name |  | String | Require | Resource name used by tooltips. |
| VeinholeActors |  | Set of String | ActorReference(None) | Actor types that should be treated as veins for adjacency. |

#

### VoxelNormalsPalette

Inherits from: [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Name | normals | String | PaletteDefinition(False) |  |
| Type | TiberianSun | NormalType |  | Can be TiberianSun or RedAlert2 |

#

### WithResourceAnimation

#### Allows to play animations on resources. Attach this to the world actor.

Inherits from: [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types |  | Set of String | Require | Resource types to animate. |
| Ratio | 1, 10 | Collection of Integer |  | The percentage of resource cells to play the animation on. Use two values to randomize between them. |
| Interval | 200, 500 | Collection of Integer |  | Tick interval between two animation spawning. Use two values to randomize between them. |
| Image |  | String | Require | Animation image. |
| Sequences | idle | Collection of String | SequenceReference(Image) | Randomly select one of these sequences to render. |
| Palette |  | String | PaletteReference(False) | Animation palette. |

#

## OpenRA.Mods.Cnc.Traits.Render

### WithCargo

#### Renders the cargo loaded into the unit.

Inherits from: [`TraitInfo`](#traitinfo).

Requires trait(s): [`BodyOrientationInfo`](#bodyorientationinfo), [`CargoInfo`](#cargoinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| LocalOffset | 0,0,0 | Collection of 3D World Vector |  | Cargo position relative to turret or body in (forward, right, up) triples. The default offset should be in the middle of the list. |
| DisplayTypes |  | Set of String |  | Passenger CargoType to display. |

#

### WithDisguisingInfantryBody

Inherits from: [`WithInfantryBodyInfo`](#withinfantrybodyinfo), [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

Requires trait(s): [`DisguiseInfo`](#disguiseinfo), [`RenderSpritesInfo`](#renderspritesinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| MinIdleDelay | 30 | Integer |  |  |
| MaxIdleDelay | 110 | Integer |  |  |
| MoveSequence | run | String | SequenceReference(None) |  |
| DefaultAttackSequence |  | String | SequenceReference(None) |  |
| AttackSequences |  | Dictionary with Key: String, Value: Collection of String | SequenceReference(None) | Attack sequence to use for each armament. A dictionary of [armament name]: [sequence name(s)]. Multiple sequence names can be defined to specify per-burst animations. |
| IdleSequences |  | Collection of String | SequenceReference(None) |  |
| StandSequences | stand | Collection of String | SequenceReference(None) |  |
| Palette |  | String | PaletteReference(IsPlayerPalette) | Custom palette name |
| IsPlayerPalette | False | Boolean |  | Palette is a player palette BaseName |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### WithDockingOverlay

#### Rendered on the refinery when a voxel harvester is docking and undocking.

Inherits from: [`PausableConditionalTraitInfo`](#pausableconditionaltraitinfo), [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

Requires trait(s): [`BodyOrientationInfo`](#bodyorientationinfo), [`RenderSpritesInfo`](#renderspritesinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Sequence | unload-overlay | String | SequenceReference(None) | Sequence name to use |
| Offset | 0,0,0 | 3D World Vector |  | Position relative to body |
| Palette |  | String | PaletteReference(IsPlayerPalette) | Custom palette name |
| IsPlayerPalette | False | Boolean |  | Custom palette is a player palette BaseName |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### WithEmbeddedTurretSpriteBody

#### This actor has turret art with facings baked into the sprite.

Inherits from: [`WithSpriteBodyInfo`](#withspritebodyinfo), [`PausableConditionalTraitInfo`](#pausableconditionaltraitinfo), [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

Requires trait(s): [`BodyOrientationInfo`](#bodyorientationinfo), [`RenderSpritesInfo`](#renderspritesinfo), [`TurretedInfo`](#turretedinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| QuantizedFacings | -1 | Integer |  | Number of facings for gameplay calculations. -1 indicates auto-detection from the sequence. |
| StartSequence |  | String | SequenceReference(None) | Animation to play when the actor is created. |
| Sequence | idle | String | SequenceReference(None) | Animation to play when the actor is idle. |
| Name | body | String |  | Identifier used to assign modifying traits to this sprite body. |
| ForceToGround | False | Boolean |  | Forces sprite body to be rendered on ground regardless of actor altitude (for example for custom shadow sprites). |
| Palette |  | String | PaletteReference(IsPlayerPalette) | Custom palette name. |
| IsPlayerPalette | False | Boolean |  | Palette is a player palette BaseName. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### WithGunboatBody

Inherits from: [`WithSpriteBodyInfo`](#withspritebodyinfo), [`PausableConditionalTraitInfo`](#pausableconditionaltraitinfo), [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

Requires trait(s): [`BodyOrientationInfo`](#bodyorientationinfo), [`RenderSpritesInfo`](#renderspritesinfo), [`TurretedInfo`](#turretedinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Turret | primary | String |  | Turreted 'Turret' key to display |
| LeftSequence | left | String | SequenceReference(None) |  |
| RightSequence | right | String | SequenceReference(None) |  |
| WakeLeftSequence | wake-left | String | SequenceReference(None) |  |
| WakeRightSequence | wake-right | String | SequenceReference(None) |  |
| StartSequence |  | String | SequenceReference(None) | Animation to play when the actor is created. |
| Sequence | idle | String | SequenceReference(None) | Animation to play when the actor is idle. |
| Name | body | String |  | Identifier used to assign modifying traits to this sprite body. |
| ForceToGround | False | Boolean |  | Forces sprite body to be rendered on ground regardless of actor altitude (for example for custom shadow sprites). |
| Palette |  | String | PaletteReference(IsPlayerPalette) | Custom palette name. |
| IsPlayerPalette | False | Boolean |  | Palette is a player palette BaseName. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### WithHarvesterSpriteBody

Inherits from: [`WithFacingSpriteBodyInfo`](#withfacingspritebodyinfo), [`WithSpriteBodyInfo`](#withspritebodyinfo), [`PausableConditionalTraitInfo`](#pausableconditionaltraitinfo), [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

Requires trait(s): [`BodyOrientationInfo`](#bodyorientationinfo), [`HarvesterInfo`](#harvesterinfo), [`RenderSpritesInfo`](#renderspritesinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ImageByFullness |  | Collection of String |  | Images switched between depending on fullness of harvester. Overrides RenderSprites.Image. |
| StartSequence |  | String | SequenceReference(None) | Animation to play when the actor is created. |
| Sequence | idle | String | SequenceReference(None) | Animation to play when the actor is idle. |
| Name | body | String |  | Identifier used to assign modifying traits to this sprite body. |
| ForceToGround | False | Boolean |  | Forces sprite body to be rendered on ground regardless of actor altitude (for example for custom shadow sprites). |
| Palette |  | String | PaletteReference(IsPlayerPalette) | Custom palette name. |
| IsPlayerPalette | False | Boolean |  | Palette is a player palette BaseName. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### WithLandingCraftAnimation

Inherits from: [`TraitInfo`](#traitinfo).

Requires trait(s): [`CargoInfo`](#cargoinfo), [`WithSpriteBodyInfo`](#withspritebodyinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| OpenTerrainTypes | Clear | Set of String |  |  |
| OpenSequence | open | String | SequenceReference(None) |  |
| CloseSequence | close | String | SequenceReference(None) |  |
| UnloadSequence | unload | String | SequenceReference(None) |  |
| Body | body | String |  | Which sprite body to play the animation on. |

#

### WithSplitAttackPaletteInfantryBody

Inherits from: [`WithInfantryBodyInfo`](#withinfantrybodyinfo), [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

Requires trait(s): [`RenderSpritesInfo`](#renderspritesinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| SplitAttackPalette |  | String | PaletteReference(False) | Palette to use for the split attack rendering. |
| SplitAttackSuffix | muzzle | String |  | Sequence suffix to use. |
| MinIdleDelay | 30 | Integer |  |  |
| MaxIdleDelay | 110 | Integer |  |  |
| MoveSequence | run | String | SequenceReference(None) |  |
| DefaultAttackSequence |  | String | SequenceReference(None) |  |
| AttackSequences |  | Dictionary with Key: String, Value: Collection of String | SequenceReference(None) | Attack sequence to use for each armament. A dictionary of [armament name]: [sequence name(s)]. Multiple sequence names can be defined to specify per-burst animations. |
| IdleSequences |  | Collection of String | SequenceReference(None) |  |
| StandSequences | stand | Collection of String | SequenceReference(None) |  |
| Palette |  | String | PaletteReference(IsPlayerPalette) | Custom palette name |
| IsPlayerPalette | False | Boolean |  | Palette is a player palette BaseName |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### WithTeslaChargeAnimation

#### This actor displays a charge-up animation before firing.

Inherits from: [`TraitInfo`](#traitinfo).

Requires trait(s): [`RenderSpritesInfo`](#renderspritesinfo), [`WithSpriteBodyInfo`](#withspritebodyinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ChargeSequence | active | String | SequenceReference(None) | Sequence to use for charge animation. |
| Body | body | String |  | Which sprite body to play the animation on. |

#

### WithTeslaChargeOverlay

#### Rendered together with AttackCharge.

Inherits from: [`TraitInfo`](#traitinfo).

Requires trait(s): [`RenderSpritesInfo`](#renderspritesinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Sequence | active | String | SequenceReference(None) | Sequence name to use |
| Palette |  | String | PaletteReference(IsPlayerPalette) | Custom palette name |
| IsPlayerPalette | False | Boolean |  | Custom palette is a player palette BaseName |

#

### WithVoxelUnloadBody

Inherits from: [`TraitInfo`](#traitinfo).

Requires trait(s): [`RenderVoxelsInfo`](#rendervoxelsinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| UnloadSequence | unload | String |  | Voxel sequence name to use when docked to a refinery. |
| IdleSequence | idle | String |  | Voxel sequence name to use when undocked from a refinery. |
| ShowShadow | True | Boolean |  | Defines if the Voxel should have a shadow. |

#

### WithVoxelWalkerBody

Inherits from: [`PausableConditionalTraitInfo`](#pausableconditionaltraitinfo), [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

Requires trait(s): [`RenderVoxelsInfo`](#rendervoxelsinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Sequence | idle | String |  |  |
| TickRate | 5 | Integer |  | The speed of the walker's legs. |
| ShowShadow | True | Boolean |  | Defines if the Voxel should have a shadow. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

## OpenRA.Mods.Common.Commands

### ChatCommands

#### Enables commands triggered by typing them into the chatbox. Attach this to the world actor.

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`TraitInfo`](#traitinfo).


#

### DebugVisualizationCommands

#### Enables visualization commands via the chatbox. Attach this to the world actor.

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`TraitInfo`](#traitinfo).


#

### DevCommands

#### Enables developer cheats via the chatbox. Attach this to the world actor.

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`TraitInfo`](#traitinfo).


#

### HelpCommand

#### Shows a list of available commands in the chatbox. Attach this to the world actor.

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`TraitInfo`](#traitinfo).


#

### PlayerCommands

#### Allows the player to pause or surrender the game via the chatbox. Attach this to the world actor.

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`TraitInfo`](#traitinfo).


#

## OpenRA.Mods.Common.Scripting

### LuaScript

#### Part of the new Lua API.

Inherits from: [`TraitInfo`](#traitinfo).

Requires trait(s): [`SpawnMapActorsInfo`](#spawnmapactorsinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Scripts |  | Set of String |  |  |

#

### ScriptTriggers

#### Allows map scripts to attach triggers to this actor via the Triggers global.

Inherits from: [`TraitInfo`](#traitinfo).


#

## OpenRA.Mods.Common.Traits

### AcceptsDeliveredCash

#### Tag trait for actors with `DeliversCash`.

Inherits from: [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ValidTypes |  | Set of String |  | Accepted `DeliversCash` types. Leave empty to accept all types. |
| ValidRelationships | Ally | PlayerRelationship |  | Player relationships the owner of the delivering actor needs. |
| Sounds |  | Collection of String |  | Play a randomly selected sound from this list when accepting cash. |

#

### AcceptsDeliveredExperience

#### Tag trait for actors with `DeliversExperience`.

Inherits from: [`TraitInfo`](#traitinfo).

Requires trait(s): [`GainsExperienceInfo`](#gainsexperienceinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ValidTypes |  | Set of String |  | Accepted `DeliversExperience` types. Leave empty to accept all types. |
| ValidRelationships | Ally | PlayerRelationship |  | Player relationships the owner of the delivering actor needs. |

#

### ActorSpawner

#### An actor with this trait indicates a valid spawn point for actors of ActorSpawnManager.

Inherits from: [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types |  | Set of String |  | Type of ActorSpawner with which it connects. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### Aircraft

Inherits from: [`PausableConditionalTraitInfo`](#pausableconditionaltraitinfo), [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| IdleBehavior | None | IdleBehaviorType |  | Behavior when aircraft becomes idle. Options are Land, ReturnToBase, LeaveMap, and None. 'Land' will behave like 'None' (hover or circle) if a suitable landing site is not available. |
| CruiseAltitude | 1c256 | 1D World Distance |  |  |
| Repulsable | True | Boolean |  | Whether the aircraft can be repulsed. |
| IdealSeparation | 1c682 | 1D World Distance |  | The distance it tries to maintain from other aircraft if repulsable. |
| RepulsionSpeed | -1 | Integer |  | The speed at which the aircraft is repulsed from other aircraft. Specify -1 for normal movement speed. |
| InitialFacing | 0 | 1D World Angle |  |  |
| TurnSpeed | 512 | 1D World Angle |  | Speed at which the actor turns. |
| IdleTurnSpeed |  | 1D World Angle (optional) |  | Turn speed to apply when aircraft flies in circles while idle. Defaults to TurnSpeed if undefined. |
| Speed | 1 | Integer |  | Maximum flight speed when cruising. |
| IdleSpeed | -1 | Integer |  | If non-negative, force the aircraft to move in circles at this speed when idle (a speed of 0 means don't move), ignoring CanHover. |
| Pitch | 0 | 1D World Angle |  | Body pitch when flying forwards. Only relevant for voxel aircraft. |
| PitchSpeed | 0 | 1D World Angle |  | Pitch steps to apply each tick when starting/stopping. |
| Roll | 0 | 1D World Angle |  | Body roll when turning. Only relevant for voxel aircraft. |
| IdleRoll |  | 1D World Angle (optional) |  | Body roll to apply when aircraft flies in circles while idle. Defaults to Roll if undefined. Only relevant for voxel aircraft. |
| RollSpeed | 0 | 1D World Angle |  | Roll steps to apply each tick when turning. |
| MinAirborneAltitude | 1 | Integer |  | Minimum altitude where this aircraft is considered airborne. |
| LandableTerrainTypes |  | Set of String |  |  |
| MoveIntoShroud | True | Boolean |  | Can the actor be ordered to move in to shroud? |
| Crushes |  | Collection of CrushClass |  | e.g. crate, wall, infantry |
| CrushDamageTypes |  | Collection of DamageType |  | Types of damage that are caused while crushing. Leave empty for no damage types. |
| Voice | Action | String | VoiceReference |  |
| TargetLineColor | 008000 | Color (RRGGBB[AA] notation) |  | Color to use for the target line for regular move orders. |
| AirborneCondition |  | String | GrantedConditionReference | The condition to grant to self while airborne. |
| CruisingCondition |  | String | GrantedConditionReference | The condition to grant to self while at cruise altitude. |
| CanHover | False | Boolean |  | Can the actor hover in place mid-air? If not, then the actor will have to remain in motion (circle around). |
| CanSlide | False | Boolean |  | Can the actor immediately change direction without turning first (doesn't need to fly in a curve)? |
| VTOL | False | Boolean |  | Does the actor land and take off vertically? |
| TurnToLand | False | Boolean |  | Does this VTOL actor need to turn before landing (on terrain)? |
| TakeOffOnResupply | False | Boolean |  | Does this actor automatically take off after resupplying? |
| TakeOffOnCreation | True | Boolean |  | Does this actor automatically take off after creation? |
| CanForceLand | True | Boolean |  | Can this actor be given an explicit land order using the force-move modifier? |
| LandAltitude | 0c0 | 1D World Distance |  | Altitude at which the aircraft considers itself landed. |
| LandRange | 5c0 | 1D World Distance |  | Range to search for an alternative landing location if the ordered cell is blocked. |
| MaximumPitch | 28 | 1D World Angle |  | How fast this actor ascends or descends during horizontal movement. |
| AltitudeVelocity | 0c43 | 1D World Distance |  | How fast this actor ascends or descends when moving vertically only (vertical take off/landing or hovering towards CruiseAltitude). |
| TakeoffSounds |  | Collection of String |  | Sounds to play when the actor is taking off. |
| LandingSounds |  | Collection of String |  | Sounds to play when the actor is landing. |
| WaitDistanceFromResupplyBase | 3c0 | 1D World Distance |  | The distance of the resupply base that the aircraft will wait for its turn. |
| NumberOfTicksToVerifyAvailableAirport | 150 | Integer |  | The number of ticks that a airplane will wait to make a new search for an available airport. |
| PreviewFacing | 384 | 1D World Angle |  | Facing to use for actor previews (map editor, color picker, etc) |
| EditorFacingDisplayOrder | 3 | Integer |  | Display order for the facing slider in the map editor |
| RequireForceMoveCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition under which the regular (non-force) move cursor is disabled. |
| Cursor | move | String | CursorReference(0) | Cursor to display when a move order can be issued at target location. |
| BlockedCursor | move-blocked | String | CursorReference(0) | Cursor to display when a move order cannot be issued at target location. |
| EnterCursor | enter | String | CursorReference(0) | Cursor to display when able to land at target building. |
| EnterBlockedCursor | enter-blocked | String | CursorReference(0) | Cursor to display when unable to land at target building. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### AttackAircraft

Inherits from: [`AttackFollowInfo`](#attackfollowinfo), [`AttackBaseInfo`](#attackbaseinfo), [`PausableConditionalTraitInfo`](#pausableconditionaltraitinfo), [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

Requires trait(s): [`AircraftInfo`](#aircraftinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| AttackType | Default | AirAttackType |  | Attack behavior. Currently supported types are: Default: Attack while following the default movement rules. Hover: Hover, even if the Aircraft can't hover while idle. Strafe: Perform a fixed-length attack run on the target. |
| StrafeRunLength | 0c0 | 1D World Distance |  | Distance the strafing aircraft makes to a target before turning for another pass. When set to WDist.Zero this defaults to the maximum armament range. |
| AbortOnResupply | True | Boolean |  | Does this actor cancel its attack activity when it needs to resupply? Setting this to 'false' will make the actor resume attack after reloading. |
| OpportunityFire | True | Boolean |  | Automatically acquire and fire on targets of opportunity when not actively attacking. |
| PersistentTargeting | True | Boolean |  | Keep firing on targets even after attack order is cancelled |
| RangeMargin | 1c0 | 1D World Distance |  | Range to stay away from min and max ranges to give some leeway if the target starts moving. |
| Armaments | primary, secondary | Collection of String |  | Armament names |
| Cursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target. |
| OutsideRangeCursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target that is outside of range. |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| AttackRequiresEnteringCell | False | Boolean |  | Does the attack type require the attacker to enter the target's cell? |
| TargetFrozenActors | False | Boolean |  | Allow firing into the fog to target frozen actors without requiring force-fire. |
| ForceFireIgnoresActors | False | Boolean |  | Force-fire mode ignores actors and targets the ground instead. |
| OutsideRangeRequiresForceFire | False | Boolean |  | Force-fire mode is required to enable targeting against targets outside of range. |
| Voice | Action | String | VoiceReference |  |
| FacingTolerance | 512 | 1D World Angle |  | Tolerance for attack angle. Range [0, 512], 512 covers 360 degrees. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### AttackBomber

Inherits from: [`AttackBaseInfo`](#attackbaseinfo), [`PausableConditionalTraitInfo`](#pausableconditionaltraitinfo), [`ConditionalTraitInfo`](#conditionaltraitinfo), [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Armaments | primary, secondary | Collection of String |  | Armament names |
| Cursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target. |
| OutsideRangeCursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target that is outside of range. |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| AttackRequiresEnteringCell | False | Boolean |  | Does the attack type require the attacker to enter the target's cell? |
| TargetFrozenActors | False | Boolean |  | Allow firing into the fog to target frozen actors without requiring force-fire. |
| ForceFireIgnoresActors | False | Boolean |  | Force-fire mode ignores actors and targets the ground instead. |
| OutsideRangeRequiresForceFire | False | Boolean |  | Force-fire mode is required to enable targeting against targets outside of range. |
| Voice | Action | String | VoiceReference |  |
| FacingTolerance | 512 | 1D World Angle |  | Tolerance for attack angle. Range [0, 512], 512 covers 360 degrees. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

#

### FallsToEarth

#### Causes aircraft husks that are spawned in the air to crash to the ground.

Inherits from: [`TraitInfo`](#traitinfo).

Requires trait(s): [`AircraftInfo`](#aircraftinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Explosion | UnitExplode | String | WeaponReference | Explosion weapon that triggers when hitting ground. |
| MaximumSpinSpeed |  | 1D World Angle (optional) |  | Limit the maximum spin (in angle units per tick) that can be achieved while crashing. 0 disables spinning. Leave undefined for no limit. |
| Moves | False | Boolean |  | Does the aircraft (husk) move forward at aircraft speed? |
| Velocity | 0c43 | 1D World Distance |  | Velocity (per tick) at which aircraft falls to ground. |

#

### AmmoPool

#### Actor has a limited amount of ammo, after using it all the actor must reload in some way.

Inherits from: [`TraitInfo`](#traitinfo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Name | primary | String |  | Name of this ammo pool, used to link reload traits to this pool. |
| Armaments | primary, secondary | Collection of String |  | Name(s) of armament(s) that use this pool. |
| Ammo | 1 | Integer |  | How much ammo does this pool contain when fully loaded. |
| InitialAmmo | -1 | Integer |  | Initial ammo the actor is created with. Defaults to Ammo. |
| ReloadCount | 1 | Integer |  | How much ammo is reloaded after a certain period. |
| RearmSound |  | String |  | Sound to play for each reloaded ammo magazine. |
| ReloadDelay | 50 | Integer |  | Time to reload per ReloadCount on airfield etc. |
| AmmoCondition |  | String | GrantedConditionReference | The condition to grant to self for each ammo point in this pool. |

#