# Roblox API

Source: official Roblox Studio API dump

- Generated: 2026-03-17 17:13:13 +09:00
- Studio version: `version-d0e8cfcd943d4ae2`
- API dump: <https://setup.rbxcdn.com/version-d0e8cfcd943d4ae2-API-Dump.json>
- Scope: classes, properties, functions, events, callbacks, enums
- Classes: 682
- Members: 4798
- Enums: 351
- Enum items: 2225

## Classes

### Accessory

- Superclass: `Accoutrement`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AccessoryType` | `AccessoryType: AccessoryType` | Data | Read=None; Write=NotAccessibleSecurity | ReadSafe | - |

### Accoutrement

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AttachmentForward` | `AttachmentForward: Vector3` | Transform | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `AttachmentPoint` | `AttachmentPoint: CFrame` | Transform | Read=None; Write=None | ReadSafe | - |
| Property | `AttachmentPos` | `AttachmentPos: Vector3` | Transform | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `AttachmentRight` | `AttachmentRight: Vector3` | Transform | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `AttachmentUp` | `AttachmentUp: Vector3` | Transform | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |

### Actor

- Superclass: `Model`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `BindToMessage` | `BindToMessage(topic: string, function: Function): RBXScriptConnection` | - | None | Safe | - |
| Function | `BindToMessageParallel` | `BindToMessageParallel(topic: string, function: Function): RBXScriptConnection` | - | None | Safe | - |
| Function | `SendMessage` | `SendMessage(topic: string, message: Tuple): null` | - | None | Safe | - |

### AdGui

- Superclass: `SurfaceGuiBase`
- MemoryCategory: `Internal`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AdShape` | `AdShape: AdShape` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `FallbackImage` | `FallbackImage: Content` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Status` | `Status: AdUnitStatus` | Behavior | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |

### AdPortal

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `PortalInvalidReason` | `PortalInvalidReason: string` | State | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated, NotScriptable |
| Property | `PortalVersion` | `PortalVersion: int64` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Status` | `Status: AdUnitStatus` | Behavior | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `TeleportConfirmed` | `TeleportConfirmed(placeId: int64, player: Player): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `TeleportRejected` | `TeleportRejected(shouldCooldown: bool, rejectedByDistance: bool): null` | - | RobloxScriptSecurity | Unsafe | - |

### AdService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetAdTeleportInfo` | `GetAdTeleportInfo(): Tuple` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetReportAdInfo` | `GetReportAdInfo(): Array` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ReturnToPublisherExperience` | `ReturnToPublisherExperience(adTeleportMethod: AdTeleportMethod): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ShowVideoAd` | `ShowVideoAd(): null` | - | None | Unsafe | Deprecated |
| Event | `AdTeleportEnded` | `AdTeleportEnded()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `AdTeleportInitiated` | `AdTeleportInitiated()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `PortalPrompt` | `PortalPrompt(destinationId: int64, portal: Instance, requiresNoButton: bool)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `VideoAdClosed` | `VideoAdClosed(adShown: bool)` | - | None | Unsafe | Deprecated |

### AdvancedDragger

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### AirController

- Superclass: `ControllerBase`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `BalanceMaxTorque` | `BalanceMaxTorque: float` | Balance | Read=None; Write=None | ReadSafe | - |
| Property | `BalanceSpeed` | `BalanceSpeed: float` | Balance | Read=None; Write=None | ReadSafe | - |
| Property | `LinearImpulse` | `LinearImpulse: Vector3` | Movement | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `MaintainAngularMomentum` | `MaintainAngularMomentum: bool` | Turn | Read=None; Write=None | ReadSafe | - |
| Property | `MaintainLinearMomentum` | `MaintainLinearMomentum: bool` | Movement | Read=None; Write=None | ReadSafe | - |
| Property | `MoveMaxForce` | `MoveMaxForce: float` | Movement | Read=None; Write=None | ReadSafe | - |
| Property | `TurnMaxTorque` | `TurnMaxTorque: float` | Turn | Read=None; Write=None | ReadSafe | - |
| Property | `TurnSpeedFactor` | `TurnSpeedFactor: float` | Turn | Read=None; Write=None | ReadSafe | - |

### AlignOrientation

- Superclass: `Constraint`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 12

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AlignType` | `AlignType: AlignType` | AlignOrientation | Read=None; Write=None | ReadSafe | - |
| Property | `CFrame` | `CFrame: CFrame` | TargetOrientation | Read=None; Write=None | ReadSafe | - |
| Property | `LookAtPosition` | `LookAtPosition: Vector3` | TargetOrientation | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `MaxAngularVelocity` | `MaxAngularVelocity: float` | Compliance | Read=None; Write=None | ReadSafe | - |
| Property | `MaxTorque` | `MaxTorque: float` | Compliance | Read=None; Write=None | ReadSafe | - |
| Property | `Mode` | `Mode: OrientationAlignmentMode` | AlignmentMode | Read=None; Write=None | ReadSafe | - |
| Property | `PrimaryAxis` | `PrimaryAxis: Vector3` | TargetOrientation | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `PrimaryAxisOnly` | `PrimaryAxisOnly: bool` | AlignOrientation | Read=None; Write=None | ReadSafe | - |
| Property | `ReactionTorqueEnabled` | `ReactionTorqueEnabled: bool` | AlignOrientation | Read=None; Write=None | ReadSafe | - |
| Property | `Responsiveness` | `Responsiveness: float` | Compliance | Read=None; Write=None | ReadSafe | - |
| Property | `RigidityEnabled` | `RigidityEnabled: bool` | AlignOrientation | Read=None; Write=None | ReadSafe | - |
| Property | `SecondaryAxis` | `SecondaryAxis: Vector3` | TargetOrientation | Read=None; Write=None | ReadSafe | NotReplicated |

### AlignPosition

- Superclass: `Constraint`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 11

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ApplyAtCenterOfMass` | `ApplyAtCenterOfMass: bool` | AlignPosition | Read=None; Write=None | ReadSafe | - |
| Property | `ForceLimitMode` | `ForceLimitMode: ForceLimitMode` | Compliance | Read=None; Write=None | ReadSafe | NotBrowsable |
| Property | `ForceRelativeTo` | `ForceRelativeTo: ActuatorRelativeTo` | Compliance | Read=None; Write=None | ReadSafe | - |
| Property | `MaxAxesForce` | `MaxAxesForce: Vector3` | Compliance | Read=None; Write=None | ReadSafe | - |
| Property | `MaxForce` | `MaxForce: float` | Compliance | Read=None; Write=None | ReadSafe | - |
| Property | `MaxVelocity` | `MaxVelocity: float` | Compliance | Read=None; Write=None | ReadSafe | - |
| Property | `Mode` | `Mode: PositionAlignmentMode` | AlignmentMode | Read=None; Write=None | ReadSafe | - |
| Property | `Position` | `Position: Vector3` | AlignPosition | Read=None; Write=None | ReadSafe | - |
| Property | `ReactionForceEnabled` | `ReactionForceEnabled: bool` | AlignPosition | Read=None; Write=None | ReadSafe | - |
| Property | `Responsiveness` | `Responsiveness: float` | Compliance | Read=None; Write=None | ReadSafe | - |
| Property | `RigidityEnabled` | `RigidityEnabled: bool` | AlignPosition | Read=None; Write=None | ReadSafe | - |

### AnalysticsSettings

- Superclass: `GenericSettings`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 0


### AnalyticsService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `Service, Deprecated`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ApiKey` | `ApiKey: string` | Data | Read=LocalUserSecurity; Write=LocalUserSecurity | ReadSafe | Deprecated |
| Function | `FireCustomEvent` | `FireCustomEvent(player: Instance, eventCategory: string, customData: Variant): null` | - | None | Unsafe | - |
| Function | `FireEvent` | `FireEvent(category: string, value: Variant): null` | - | None | Unsafe | Deprecated |
| Function | `FireInGameEconomyEvent` | `FireInGameEconomyEvent(player: Instance, itemName: string, economyAction: AnalyticsEconomyAction, itemCategory: string, amount: int, currency: string, location: Variant, customData: Variant): null` | - | None | Unsafe | - |
| Function | `FireLogEvent` | `FireLogEvent(player: Instance, logLevel: AnalyticsLogLevel, message: string, debugInfo: Variant, customData: Variant): null` | - | None | Unsafe | - |
| Function | `FirePlayerProgressionEvent` | `FirePlayerProgressionEvent(player: Instance, category: string, progressionStatus: AnalyticsProgressionStatus, location: Variant, statistics: Variant, customData: Variant): null` | - | None | Unsafe | - |

### AngularVelocity

- Superclass: `Constraint`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AngularVelocity` | `AngularVelocity: Vector3` | Torque | Read=None; Write=None | ReadSafe | - |
| Property | `MaxTorque` | `MaxTorque: float` | Torque | Read=None; Write=None | ReadSafe | - |
| Property | `ReactionTorqueEnabled` | `ReactionTorqueEnabled: bool` | Torque | Read=None; Write=None | ReadSafe | - |
| Property | `RelativeTo` | `RelativeTo: ActuatorRelativeTo` | Torque | Read=None; Write=None | ReadSafe | - |

### Animation

- Superclass: `Instance`
- MemoryCategory: `Animation`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AnimationId` | `AnimationId: Content` | Data | Read=None; Write=None | ReadSafe | - |

### AnimationClip

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Guid` | `Guid: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `Loop` | `Loop: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Priority` | `Priority: AnimationPriority` | Data | Read=None; Write=None | ReadSafe | - |

### AnimationClipProvider

- Superclass: `Instance`
- MemoryCategory: `Animation`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetAnimationClip` | `GetAnimationClip(assetId: Content): AnimationClip` | - | PluginSecurity | Unsafe | Deprecated |
| Function | `GetAnimationClipById` | `GetAnimationClipById(assetId: int64, useCache: bool): AnimationClip` | - | PluginSecurity | Unsafe | Deprecated |
| Function | `GetMemStats` | `GetMemStats(): Dictionary` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RegisterActiveAnimationClip` | `RegisterActiveAnimationClip(animationClip: AnimationClip): Content` | - | None | Unsafe | - |
| Function | `RegisterAnimationClip` | `RegisterAnimationClip(animationClip: AnimationClip): Content` | - | None | Unsafe | - |
| Function | `GetAnimationClipAsync` | `GetAnimationClipAsync(assetId: Content): AnimationClip` | - | None | Unsafe | Yields |
| Function | `GetAnimations` | `GetAnimations(userId: int64): Instance` | - | None | Unsafe | Yields |

### AnimationConstraint

- Superclass: `Constraint`
- MemoryCategory: `PhysicsParts`
- Tags: `NotBrowsable`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `IsKinematic` | `IsKinematic: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `MaxForce` | `MaxForce: float` | Compliance | Read=None; Write=None | ReadSafe | - |
| Property | `MaxTorque` | `MaxTorque: float` | Compliance | Read=None; Write=None | ReadSafe | - |
| Property | `Transform` | `Transform: CFrame` | Data | Read=None; Write=None | ReadSafe | - |

### AnimationController

- Superclass: `Instance`
- MemoryCategory: `Animation`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetPlayingAnimationTracks` | `GetPlayingAnimationTracks(): Array` | - | None | Unsafe | Deprecated |
| Function | `LoadAnimation` | `LoadAnimation(animation: Animation): AnimationTrack` | - | None | Unsafe | Deprecated |
| Event | `AnimationPlayed` | `AnimationPlayed(animationTrack: AnimationTrack)` | - | None | Unsafe | Deprecated |

### AnimationFromVideoCreatorService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `CreateJob` | `CreateJob(filePath: string): string` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `DownloadJobResult` | `DownloadJobResult(jobId: string, outputFilePath: string): string` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `FullProcess` | `FullProcess(videoFilePath: string, progressCallback: Function): string` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `GetJobStatus` | `GetJobStatus(jobId: string): string` | - | RobloxScriptSecurity | Unsafe | Yields |

### AnimationFromVideoCreatorStudioService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `IsAgeRestricted` | `IsAgeRestricted(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `CreateAnimationByUploadingVideo` | `CreateAnimationByUploadingVideo(progressCallback: Function): string` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `ImportVideoWithPrompt` | `ImportVideoWithPrompt(): string` | - | RobloxScriptSecurity | Unsafe | Yields |

### AnimationImportData

- Superclass: `BaseImportData`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 0


### AnimationRigData

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `LoadFromHumanoid` | `LoadFromHumanoid(humanoid: Instance): bool` | - | RobloxScriptSecurity | Unsafe | - |

### AnimationStreamTrack

- Superclass: `Instance`
- MemoryCategory: `Animation`
- Tags: `NotCreatable, NotReplicated`
- Member count: 11

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Animation` | `Animation: TrackerStreamAnimation` | Data | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `IsPlaying` | `IsPlaying: bool` | Data | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Priority` | `Priority: AnimationPriority` | Data | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `WeightCurrent` | `WeightCurrent: float` | Data | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `WeightTarget` | `WeightTarget: float` | Data | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Function | `AdjustWeight` | `AdjustWeight(weight: float = 1, fadeTime: float = 0.100000001): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetTrackerData` | `GetTrackerData(): Tuple` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Play` | `Play(fadeTime: float = 0.100000001, weight: float = 1): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Stop` | `Stop(fadeTime: float = 0.100000001): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `TogglePause` | `TogglePause(paused: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `Stopped` | `Stopped()` | - | RobloxScriptSecurity | Unsafe | - |

### AnimationTrack

- Superclass: `Instance`
- MemoryCategory: `Animation`
- Tags: `NotCreatable`
- Member count: 19

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Animation` | `Animation: Animation` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `IsPlaying` | `IsPlaying: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Length` | `Length: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Looped` | `Looped: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Priority` | `Priority: AnimationPriority` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Speed` | `Speed: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `TimePosition` | `TimePosition: float` | Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `WeightCurrent` | `WeightCurrent: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `WeightTarget` | `WeightTarget: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `AdjustSpeed` | `AdjustSpeed(speed: float = 1): null` | - | None | Unsafe | CustomLuaState |
| Function | `AdjustWeight` | `AdjustWeight(weight: float = 1, fadeTime: float = 0.100000001): null` | - | None | Unsafe | CustomLuaState |
| Function | `GetMarkerReachedSignal` | `GetMarkerReachedSignal(name: string): RBXScriptSignal` | - | None | Unsafe | - |
| Function | `GetTimeOfKeyframe` | `GetTimeOfKeyframe(keyframeName: string): double` | - | None | Unsafe | - |
| Function | `Play` | `Play(fadeTime: float = 0.100000001, weight: float = 1, speed: float = 1): null` | - | None | Unsafe | CustomLuaState |
| Function | `Stop` | `Stop(fadeTime: float = 0.100000001): null` | - | None | Unsafe | CustomLuaState |
| Event | `DidLoop` | `DidLoop()` | - | None | Unsafe | - |
| Event | `Ended` | `Ended()` | - | None | Unsafe | - |
| Event | `KeyframeReached` | `KeyframeReached(keyframeName: string)` | - | None | Unsafe | - |
| Event | `Stopped` | `Stopped()` | - | None | Unsafe | - |

### Animator

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 13

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `EvaluationThrottled` | `EvaluationThrottled: bool` | Behavior | Read=None; Write=None | Safe | ReadOnly, NotReplicated, NotBrowsable |
| Property | `PreferLodEnabled` | `PreferLodEnabled: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Function | `ApplyJointVelocities` | `ApplyJointVelocities(motors: Variant): null` | - | None | Unsafe | - |
| Function | `GetPlayingAnimationTracks` | `GetPlayingAnimationTracks(): Array` | - | None | Unsafe | - |
| Function | `GetPlayingAnimationTracksCoreScript` | `GetPlayingAnimationTracksCoreScript(): Array` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `LoadAnimation` | `LoadAnimation(animation: Animation): AnimationTrack` | - | None | Unsafe | - |
| Function | `LoadAnimationCoreScript` | `LoadAnimationCoreScript(animation: Animation): AnimationTrack` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `LoadStreamAnimation` | `LoadStreamAnimation(animation: TrackerStreamAnimation): AnimationStreamTrack` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `LoadStreamAnimationForSelfieView_deprecated` | `LoadStreamAnimationForSelfieView_deprecated(animation: TrackerStreamAnimation, player: Player): AnimationStreamTrack` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `StepAnimations` | `StepAnimations(deltaTime: float): null` | - | PluginSecurity | Unsafe | - |
| Event | `AnimationPlayed` | `AnimationPlayed(animationTrack: AnimationTrack)` | - | None | Unsafe | - |
| Event | `AnimationPlayedCoreScript` | `AnimationPlayedCoreScript(animationTrack: AnimationTrack)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `AnimationStreamTrackPlayed` | `AnimationStreamTrackPlayed(animationTrack: AnimationStreamTrack)` | - | RobloxScriptSecurity | Unsafe | - |

### AppStorageService

- Superclass: `LocalStorageService`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### AppUpdateService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `CheckForUpdate` | `CheckForUpdate(handler: Function = nil): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `DisableDUAR` | `DisableDUAR(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `DisableDUARAndOpenSurvey` | `DisableDUARAndOpenSurvey(surveyUrl: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PerformManagedUpdate` | `PerformManagedUpdate(): bool` | - | RobloxScriptSecurity | Unsafe | - |

### ArcHandles

- Superclass: `HandlesBase`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Axes` | `Axes: Axes` | Data | Read=None; Write=None | ReadSafe | - |
| Event | `MouseButton1Down` | `MouseButton1Down(axis: Axis)` | - | None | Unsafe | - |
| Event | `MouseButton1Up` | `MouseButton1Up(axis: Axis)` | - | None | Unsafe | - |
| Event | `MouseDrag` | `MouseDrag(axis: Axis, relativeAngle: float, deltaRadius: float)` | - | None | Unsafe | - |
| Event | `MouseEnter` | `MouseEnter(axis: Axis)` | - | None | Unsafe | - |
| Event | `MouseLeave` | `MouseLeave(axis: Axis)` | - | None | Unsafe | - |

### AssetCounterService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### AssetDeliveryProxy

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Interface` | `Interface: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Port` | `Port: int` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `StartServer` | `StartServer: bool` | Data | Read=None; Write=None | ReadSafe | - |

### AssetImportService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetAllTemplates` | `GetAllTemplates(): Map` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetTemplate` | `GetTemplate(name: string): Map` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RemoveTemplate` | `RemoveTemplate(name: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SaveTemplate` | `SaveTemplate(name: string, importTemplate: Dictionary): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `StartSessionWithPath` | `StartSessionWithPath(filePath: string): AssetImportSession` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PickFileWithPrompt` | `PickFileWithPrompt(): string` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `PickMultipleFilesWithPrompt` | `PickMultipleFilesWithPrompt(): Array` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `StartSessionWithPrompt` | `StartSessionWithPrompt(): AssetImportSession` | - | RobloxScriptSecurity | Unsafe | Yields |

### AssetImportSession

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 17

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `ApplySettings` | `ApplySettings(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ApplyTemplate` | `ApplyTemplate(template: Dictionary): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Cancel` | `Cancel(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetCurrentStatusTable` | `GetCurrentStatusTable(): Dictionary` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetFilename` | `GetFilename(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetImportTree` | `GetImportTree(): Instance` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetInstance` | `GetInstance(nodeId: int): Instance` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `HasAnimation` | `HasAnimation(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsAvatar` | `IsAvatar(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsGltf` | `IsGltf(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsR15` | `IsR15(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Reset` | `Reset(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Upload` | `Upload(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `usesCustomRestPoseLua` | `usesCustomRestPoseLua(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `UploadComplete` | `UploadComplete(results: Dictionary)` | - | None | Unsafe | - |
| Event | `UploadCompleteDeprecated` | `UploadCompleteDeprecated(succeeded: bool, errorMap: Dictionary)` | - | None | Unsafe | - |
| Event | `UploadProgress` | `UploadProgress(progressRatio: float)` | - | None | Unsafe | - |

### AssetManagerService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 34

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetMeshIdFromAliasName` | `GetMeshIdFromAliasName(aliasName: string): int64` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetMeshIdFromAssetId` | `GetMeshIdFromAssetId(assetId: int64): int64` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetTextureIdFromAliasName` | `GetTextureIdFromAliasName(aliasName: string): int64` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetTextureIdFromAssetId` | `GetTextureIdFromAssetId(assetId: int64): int64` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `HasUnpublishedChangesForLinkedSource` | `HasUnpublishedChangesForLinkedSource(aliasName: string): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `InsertAudio` | `InsertAudio(assetId: int64, assetName: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `InsertImage` | `InsertImage(assetId: int64): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `InsertLinkedSourceAsLocalScript` | `InsertLinkedSourceAsLocalScript(aliasName: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `InsertLinkedSourceAsModuleScript` | `InsertLinkedSourceAsModuleScript(aliasName: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `InsertLinkedSourceAsScript` | `InsertLinkedSourceAsScript(aliasName: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `InsertMesh` | `InsertMesh(aliasName: string, insertWithLocation: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `InsertMeshesWithLocation` | `InsertMeshesWithLocation(aliasNames: Array): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `InsertModel` | `InsertModel(modelId: int64): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `InsertPackage` | `InsertPackage(packageId: int64): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `InsertVideo` | `InsertVideo(assetId: int64, assetName: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `OpenLinkedSource` | `OpenLinkedSource(aliasName: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `OpenPlace` | `OpenPlace(placeId: int64): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RefreshLinkedSource` | `RefreshLinkedSource(aliasName: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RevertLinkedSourceToLastPublishedVersion` | `RevertLinkedSourceToLastPublishedVersion(aliasName: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ShowPackageDetails` | `ShowPackageDetails(packageId: int64): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `UpdateAllPackages` | `UpdateAllPackages(packageId: int64): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ViewPackageOnWebsite` | `ViewPackageOnWebsite(packageId: int64): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `AddNewPlace` | `AddNewPlace(): int64` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `CreateAlias` | `CreateAlias(assetType: int, assetId: int64, aliasName: string): null` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `DeleteAlias` | `DeleteAlias(aliasName: string): null` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `PublishLinkedSource` | `PublishLinkedSource(assetId: int64, aliasName: string): null` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `RemovePlace` | `RemovePlace(placeId: int64): null` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `RenameAlias` | `RenameAlias(assetType: int, assetId: int64, oldAliasName: string, newAliasName: string): null` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `RenameModel` | `RenameModel(modelId: int64, newName: string): null` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `RenamePlace` | `RenamePlace(placeId: int64, newName: string): null` | - | RobloxScriptSecurity | Unsafe | Yields |
| Event | `AssetImportedSignal` | `AssetImportedSignal(assetType: AssetType, assetId: string, assetName: int64)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ImportSessionFinished` | `ImportSessionFinished()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ImportSessionStarted` | `ImportSessionStarted()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `MayBeLinkedSourceModified` | `MayBeLinkedSourceModified(aliasName: string)` | - | RobloxScriptSecurity | Unsafe | - |

### AssetPatchSettings

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ContentId` | `ContentId: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `OutputPath` | `OutputPath: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `PatchId` | `PatchId: string` | Data | Read=None; Write=None | ReadSafe | - |

### AssetService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 14

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `DeserializeInstance` | `DeserializeInstance(serializedInstance: string): Instance` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetBundleDetailsSync` | `GetBundleDetailsSync(bundleId: int64): Dictionary` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `CreatePlaceAsync` | `CreatePlaceAsync(placeName: string, templatePlaceID: int64, description: string = ): int64` | - | None | Unsafe | Yields |
| Function | `CreatePlaceInPlayerInventoryAsync` | `CreatePlaceInPlayerInventoryAsync(player: Instance, placeName: string, templatePlaceID: int64, description: string = ): int64` | - | None | Unsafe | Yields |
| Function | `GetAssetIdsForPackage` | `GetAssetIdsForPackage(packageAssetId: int64): Array` | - | None | Unsafe | Yields |
| Function | `GetBundleDetailsAsync` | `GetBundleDetailsAsync(bundleId: int64): Dictionary` | - | None | Unsafe | Yields |
| Function | `GetCreatorAssetID` | `GetCreatorAssetID(creationID: int64): int64` | - | None | Unsafe | Yields, Deprecated |
| Function | `GetGamePlacesAsync` | `GetGamePlacesAsync(): Instance` | - | None | Unsafe | Yields |
| Function | `LoadImageAsync` | `LoadImageAsync(textureId: Content): DynamicImage` | - | None | Unsafe | Yields |
| Function | `PromptCreateAssetAsync` | `PromptCreateAssetAsync(player: Player, instance: Instance, assetType: AssetType): Tuple` | - | None | Unsafe | Yields |
| Function | `SavePlaceAsync` | `SavePlaceAsync(): null` | - | None | Unsafe | Yields |
| Function | `SearchAudio` | `SearchAudio(searchParameters: AudioSearchParams): AudioPages` | - | None | Unsafe | Yields |
| Event | `OpenCreateResultModal` | `OpenCreateResultModal(resultType: PromptCreateAssetResult)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `OpenPublishResultModal` | `OpenPublishResultModal(resultType: PromptPublishAssetResult)` | - | RobloxScriptSecurity | Unsafe | - |

### AssetSoundEffect

- Superclass: `CustomSoundEffect`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 0


### Atmosphere

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Color` | `Color: Color3` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Decay` | `Decay: Color3` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Density` | `Density: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Glare` | `Glare: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Haze` | `Haze: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Offset` | `Offset: float` | Appearance | Read=None; Write=None | ReadSafe | - |

### Attachment

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 18

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Axis` | `Axis: Vector3` | Derived Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `CFrame` | `CFrame: CFrame` | Transform | Read=None; Write=None | ReadSafe | - |
| Property | `Orientation` | `Orientation: Vector3` | Transform | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `Position` | `Position: Vector3` | Transform | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `Rotation` | `Rotation: Vector3` | Transform | Read=None; Write=None | ReadSafe | Hidden, NotReplicated, Deprecated |
| Property | `SecondaryAxis` | `SecondaryAxis: Vector3` | Derived Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Visible` | `Visible: bool` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `WorldAxis` | `WorldAxis: Vector3` | Derived World Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `WorldCFrame` | `WorldCFrame: CFrame` | Derived World Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `WorldOrientation` | `WorldOrientation: Vector3` | Derived World Data | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `WorldPosition` | `WorldPosition: Vector3` | Derived World Data | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `WorldRotation` | `WorldRotation: Vector3` | Derived World Data | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated, Deprecated |
| Property | `WorldSecondaryAxis` | `WorldSecondaryAxis: Vector3` | Derived World Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Function | `GetAxis` | `GetAxis(): Vector3` | - | None | Unsafe | Deprecated |
| Function | `GetConstraints` | `GetConstraints(): Objects` | - | None | Unsafe | - |
| Function | `GetSecondaryAxis` | `GetSecondaryAxis(): Vector3` | - | None | Unsafe | Deprecated |
| Function | `SetAxis` | `SetAxis(axis: Vector3): null` | - | None | Unsafe | Deprecated |
| Function | `SetSecondaryAxis` | `SetSecondaryAxis(axis: Vector3): null` | - | None | Unsafe | Deprecated |

### AudioAnalyzer

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `PeakLevel` | `PeakLevel: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `RmsLevel` | `RmsLevel: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |

### AudioChorus

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Depth` | `Depth: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Mix` | `Mix: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Rate` | `Rate: float` | Data | Read=None; Write=None | ReadSafe | - |

### AudioCompressor

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Attack` | `Attack: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `MakeupGain` | `MakeupGain: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Ratio` | `Ratio: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Release` | `Release: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Threshold` | `Threshold: float` | Data | Read=None; Write=None | ReadSafe | - |

### AudioDeviceInput

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AccessType` | `AccessType: AccessModifierType` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Active` | `Active: bool` | Data | Read=None; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `IsReady` | `IsReady: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | ReadOnly, NotReplicated |
| Property | `Muted` | `Muted: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Player` | `Player: Player` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `GetUserIdAccessList` | `GetUserIdAccessList(): Array` | - | None | Unsafe | - |
| Function | `SetUserIdAccessList` | `SetUserIdAccessList(userIds: Array): null` | - | None | Unsafe | - |

### AudioDeviceOutput

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Player` | `Player: Player` | Data | Read=None; Write=None | ReadSafe | - |

### AudioDistortion

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Level` | `Level: float` | Data | Read=None; Write=None | ReadSafe | - |

### AudioEcho

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `DelayTime` | `DelayTime: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `DryLevel` | `DryLevel: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Feedback` | `Feedback: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `WetLevel` | `WetLevel: float` | Data | Read=None; Write=None | ReadSafe | - |

### AudioEmitter

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AudioInteractionGroup` | `AudioInteractionGroup: string` | Data | Read=None; Write=None | ReadSafe | - |

### AudioEqualizer

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `HighGain` | `HighGain: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `LowGain` | `LowGain: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `MidGain` | `MidGain: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `MidRange` | `MidRange: NumberRange` | Data | Read=None; Write=None | ReadSafe | - |

### AudioFader

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Volume` | `Volume: float` | Data | Read=None; Write=None | ReadSafe | - |

### AudioFlanger

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Depth` | `Depth: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Mix` | `Mix: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Rate` | `Rate: float` | Data | Read=None; Write=None | ReadSafe | - |

### AudioListener

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AudioInteractionGroup` | `AudioInteractionGroup: string` | Data | Read=None; Write=None | ReadSafe | - |

### AudioPages

- Superclass: `Pages`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 0


### AudioPitchShifter

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Pitch` | `Pitch: float` | Data | Read=None; Write=None | ReadSafe | - |

### AudioPlayer

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 12

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AssetId` | `AssetId: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `AutoLoad` | `AutoLoad: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `IsPlaying` | `IsPlaying: bool` | Data | Read=None; Write=RobloxSecurity | ReadSafe | - |
| Property | `IsReady` | `IsReady: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `LoopRegion` | `LoopRegion: NumberRange` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Looping` | `Looping: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `PlaybackRegion` | `PlaybackRegion: NumberRange` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `PlaybackSpeed` | `PlaybackSpeed: double` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `TimeLength` | `TimeLength: double` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `TimePosition` | `TimePosition: double` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `Play` | `Play(): null` | - | None | Unsafe | - |
| Function | `Stop` | `Stop(): null` | - | None | Unsafe | - |

### AudioReverb

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 12

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `DecayRatio` | `DecayRatio: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `DecayTime` | `DecayTime: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Density` | `Density: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Diffusion` | `Diffusion: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `DryLevel` | `DryLevel: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `EarlyDelayTime` | `EarlyDelayTime: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `HighCutFrequency` | `HighCutFrequency: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `LateDelayTime` | `LateDelayTime: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `LowShelfFrequency` | `LowShelfFrequency: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `LowShelfGain` | `LowShelfGain: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ReferenceFrequency` | `ReferenceFrequency: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `WetLevel` | `WetLevel: float` | Data | Read=None; Write=None | ReadSafe | - |

### AudioSearchParams

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotReplicated`
- Member count: 9

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Album` | `Album: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Artist` | `Artist: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `AudioSubType` | `AudioSubType: AudioSubType` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `AudioSubtype` | `AudioSubtype: AudioSubType` | Data | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Property | `MaxDuration` | `MaxDuration: int` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `MinDuration` | `MinDuration: int` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `SearchKeyword` | `SearchKeyword: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Tag` | `Tag: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Title` | `Title: string` | Data | Read=None; Write=None | ReadSafe | - |

### AvatarChatService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 10

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ClientFeatures` | `ClientFeatures: int` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `ClientFeaturesInitialized` | `ClientFeaturesInitialized: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `ServerFeatures` | `ServerFeatures: int` | State | Read=RobloxScriptSecurity; Write=RobloxSecurity | ReadSafe | Hidden |
| Function | `IsEnabled` | `IsEnabled(mask: int, feature: AvatarChatServiceFeature): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsPlaceEnabled` | `IsPlaceEnabled(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsUniverseEnabled` | `IsUniverseEnabled(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PollClientFeatures` | `PollClientFeatures(): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PollServerFeatures` | `PollServerFeatures(): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetClientFeaturesAsync` | `GetClientFeaturesAsync(): int` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `GetServerFeaturesAsync` | `GetServerFeaturesAsync(): int` | - | RobloxScriptSecurity | Unsafe | Yields |

### AvatarEditorService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 61

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetAccessoryType` | `GetAccessoryType(avatarAssetType: AvatarAssetType): AccessoryType` | - | None | Unsafe | - |
| Function | `NoPromptCreateOutfit` | `NoPromptCreateOutfit(humanoidDescription: HumanoidDescription, rigType: HumanoidRigType, name: string): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `NoPromptDeleteOutfit` | `NoPromptDeleteOutfit(outfitId: int64): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `NoPromptRenameOutfit` | `NoPromptRenameOutfit(outfitId: int64, name: string): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `NoPromptSaveAvatar` | `NoPromptSaveAvatar(humanoidDescription: HumanoidDescription, rigType: HumanoidRigType, saveDict: Dictionary, gearAssetId: int64 = 0): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `NoPromptSaveAvatarThumbnailCustomization` | `NoPromptSaveAvatarThumbnailCustomization(thumbnailType: AvatarThumbnailCustomizationType, emoteAssetId: int64, cameraDistanceScale: float, yRotDeg: float, fieldOfViewDeg: float = 0): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `NoPromptSetFavorite` | `NoPromptSetFavorite(itemId: int64, itemType: AvatarItemType, shouldFavorite: bool): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `NoPromptUpdateOutfit` | `NoPromptUpdateOutfit(outfitId: int64, humanoidDescription: HumanoidDescription, rigType: HumanoidRigType): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PerformCreateOutfitWithDescription` | `PerformCreateOutfitWithDescription(humanoidDescription: HumanoidDescription, name: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PerformDeleteOutfit` | `PerformDeleteOutfit(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PerformRenameOutfit` | `PerformRenameOutfit(name: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PerformSaveAvatarWithDescription` | `PerformSaveAvatarWithDescription(humanoidDescription: HumanoidDescription, addedAssets: Array, removedAssets: Array): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PerformSetFavorite` | `PerformSetFavorite(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PerformUpdateOutfit` | `PerformUpdateOutfit(humanoidDescription: HumanoidDescription): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PromptAllowInventoryReadAccess` | `PromptAllowInventoryReadAccess(): null` | - | None | Unsafe | - |
| Function | `PromptCreateOutfit` | `PromptCreateOutfit(outfit: HumanoidDescription, rigType: HumanoidRigType): null` | - | None | Unsafe | - |
| Function | `PromptDeleteOutfit` | `PromptDeleteOutfit(outfitId: int64): null` | - | None | Unsafe | - |
| Function | `PromptRenameOutfit` | `PromptRenameOutfit(outfitId: int64): null` | - | None | Unsafe | - |
| Function | `PromptSaveAvatar` | `PromptSaveAvatar(humanoidDescription: HumanoidDescription, rigType: HumanoidRigType): null` | - | None | Unsafe | - |
| Function | `PromptSetFavorite` | `PromptSetFavorite(itemId: int64, itemType: AvatarItemType, shouldFavorite: bool): null` | - | None | Unsafe | - |
| Function | `PromptUpdateOutfit` | `PromptUpdateOutfit(outfitId: int64, updatedOutfit: HumanoidDescription, rigType: HumanoidRigType): null` | - | None | Unsafe | - |
| Function | `SetAllowInventoryReadAccess` | `SetAllowInventoryReadAccess(inventoryReadAccessGranted: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalCreateOutfitFailed` | `SignalCreateOutfitFailed(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalCreateOutfitPermissionDenied` | `SignalCreateOutfitPermissionDenied(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalDeleteOutfitFailed` | `SignalDeleteOutfitFailed(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalDeleteOutfitPermissionDenied` | `SignalDeleteOutfitPermissionDenied(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalRenameOutfitFailed` | `SignalRenameOutfitFailed(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalRenameOutfitPermissionDenied` | `SignalRenameOutfitPermissionDenied(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalSaveAvatarFailed` | `SignalSaveAvatarFailed(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalSaveAvatarPermissionDenied` | `SignalSaveAvatarPermissionDenied(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalSetFavoriteFailed` | `SignalSetFavoriteFailed(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalSetFavoritePermissionDenied` | `SignalSetFavoritePermissionDenied(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalUpdateOutfitFailed` | `SignalUpdateOutfitFailed(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalUpdateOutfitPermissionDenied` | `SignalUpdateOutfitPermissionDenied(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `CheckApplyDefaultClothing` | `CheckApplyDefaultClothing(humanoidDescription: HumanoidDescription): HumanoidDescription` | - | None | Unsafe | Yields |
| Function | `ConformToAvatarRules` | `ConformToAvatarRules(humanoidDescription: HumanoidDescription): HumanoidDescription` | - | None | Unsafe | Yields |
| Function | `GetAvatarRules` | `GetAvatarRules(): Dictionary` | - | None | Unsafe | Yields |
| Function | `GetBatchItemDetails` | `GetBatchItemDetails(itemIds: Array, itemType: AvatarItemType): Array` | - | None | Unsafe | Yields |
| Function | `GetFavorite` | `GetFavorite(itemId: int64, itemType: AvatarItemType): bool` | - | None | Unsafe | Yields |
| Function | `GetInventory` | `GetInventory(assetTypes: Array): InventoryPages` | - | None | Unsafe | Yields |
| Function | `GetItemDetails` | `GetItemDetails(itemId: int64, itemType: AvatarItemType): Dictionary` | - | None | Unsafe | Yields |
| Function | `GetOutfitDetails` | `GetOutfitDetails(outfitId: int64): Dictionary` | - | None | Unsafe | Yields |
| Function | `GetOutfits` | `GetOutfits(outfitSource: OutfitSource = All, outfitType: OutfitType = All): OutfitPages` | - | None | Unsafe | Yields |
| Function | `GetRecommendedAssets` | `GetRecommendedAssets(assetType: AvatarAssetType, contextAssetId: int64 = 0): Array` | - | None | Unsafe | Yields |
| Function | `GetRecommendedBundles` | `GetRecommendedBundles(bundleId: int64): Array` | - | None | Unsafe | Yields |
| Function | `SearchCatalog` | `SearchCatalog(searchParameters: CatalogSearchParams): CatalogPages` | - | None | Unsafe | Yields |
| Event | `OpenAllowInventoryReadAccess` | `OpenAllowInventoryReadAccess()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `OpenPromptCreateOufit` | `OpenPromptCreateOufit(humanoidDescription: HumanoidDescription, rigType: HumanoidRigType)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `OpenPromptDeleteOutfit` | `OpenPromptDeleteOutfit(outfitId: int64)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `OpenPromptRenameOutfit` | `OpenPromptRenameOutfit(outfitId: int64)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `OpenPromptSaveAvatar` | `OpenPromptSaveAvatar(humanoidDescription: HumanoidDescription, rigType: HumanoidRigType)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `OpenPromptSetFavorite` | `OpenPromptSetFavorite(itemId: int64, itemType: AvatarItemType, shouldFavorite: bool)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `OpenPromptUpdateOutfit` | `OpenPromptUpdateOutfit(outfitId: int64, humanoidDescription: HumanoidDescription, rigType: HumanoidRigType)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `PromptAllowInventoryReadAccessCompleted` | `PromptAllowInventoryReadAccessCompleted(result: AvatarPromptResult)` | - | None | Unsafe | - |
| Event | `PromptCreateOutfitCompleted` | `PromptCreateOutfitCompleted(result: AvatarPromptResult, failureType: Variant)` | - | None | Unsafe | - |
| Event | `PromptDeleteOutfitCompleted` | `PromptDeleteOutfitCompleted(result: AvatarPromptResult)` | - | None | Unsafe | - |
| Event | `PromptRenameOutfitCompleted` | `PromptRenameOutfitCompleted(result: AvatarPromptResult)` | - | None | Unsafe | - |
| Event | `PromptSaveAvatarCompleted` | `PromptSaveAvatarCompleted(result: AvatarPromptResult, humanoidDescription: HumanoidDescription)` | - | None | Unsafe | - |
| Event | `PromptSaveAvatarThumbnailCustomizationCompleted` | `PromptSaveAvatarThumbnailCustomizationCompleted(result: AvatarPromptResult, failureType: Variant)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `PromptSetFavoriteCompleted` | `PromptSetFavoriteCompleted(result: AvatarPromptResult)` | - | None | Unsafe | - |
| Event | `PromptUpdateOutfitCompleted` | `PromptUpdateOutfitCompleted(result: AvatarPromptResult)` | - | None | Unsafe | - |

### AvatarImportService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `ImportFBXAnimationFromFilePathUserMayChooseModel` | `ImportFBXAnimationFromFilePathUserMayChooseModel(fbxFilePath: string, selectedRig: Instance, userChooseModelThenImportCB: Function): Instance` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `ImportFBXAnimationUserMayChooseModel` | `ImportFBXAnimationUserMayChooseModel(selectedRig: Instance, userChooseModelThenImportCB: Function): Instance` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `ImportFbxRigWithoutSceneLoad` | `ImportFbxRigWithoutSceneLoad(isR15: bool = true): Instance` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `ImportLoadedFBXAnimation` | `ImportLoadedFBXAnimation(useFBXModel: bool): Instance` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `LoadRigAndDetectType` | `LoadRigAndDetectType(promptR15Callback: Function): Instance` | - | RobloxScriptSecurity | Unsafe | Yields |

### Backpack

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### BackpackItem

- Superclass: `Model`
- MemoryCategory: `PhysicsParts`
- Tags: `NotCreatable`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `TextureId` | `TextureId: Content` | Data | Read=None; Write=None | ReadSafe | - |

### BadgeService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `AwardBadge` | `AwardBadge(userId: int64, badgeId: int64): bool` | - | None | Unsafe | Yields |
| Function | `GetBadgeInfoAsync` | `GetBadgeInfoAsync(badgeId: int64): Dictionary` | - | None | Unsafe | Yields |
| Function | `IsDisabled` | `IsDisabled(badgeId: int64): bool` | - | None | Unsafe | Yields, Deprecated |
| Function | `IsLegal` | `IsLegal(badgeId: int64): bool` | - | None | Unsafe | Yields, Deprecated |
| Function | `UserHasBadge` | `UserHasBadge(userId: int64, badgeId: int64): bool` | - | None | Unsafe | Yields, Deprecated |
| Function | `UserHasBadgeAsync` | `UserHasBadgeAsync(userId: int64, badgeId: int64): bool` | - | None | Unsafe | Yields |
| Event | `BadgeAwarded` | `BadgeAwarded(message: string, userId: int64, badgeId: int64)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `OnBadgeAwarded` | `OnBadgeAwarded(userId: int64, creatorId: int64, badgeId: int64)` | - | RobloxScriptSecurity | Unsafe | - |

### BallSocketConstraint

- Superclass: `Constraint`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `LimitsEnabled` | `LimitsEnabled: bool` | BallSocket | Read=None; Write=None | ReadSafe | - |
| Property | `MaxFrictionTorque` | `MaxFrictionTorque: float` | Friction | Read=None; Write=None | ReadSafe | - |
| Property | `Radius` | `Radius: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Restitution` | `Restitution: float` | Limits | Read=None; Write=None | ReadSafe | - |
| Property | `TwistLimitsEnabled` | `TwistLimitsEnabled: bool` | Limits | Read=None; Write=None | ReadSafe | - |
| Property | `TwistLowerAngle` | `TwistLowerAngle: float` | TwistLimits | Read=None; Write=None | ReadSafe | - |
| Property | `TwistUpperAngle` | `TwistUpperAngle: float` | TwistLimits | Read=None; Write=None | ReadSafe | - |
| Property | `UpperAngle` | `UpperAngle: float` | Limits | Read=None; Write=None | ReadSafe | - |

### BaseImportData

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Id` | `Id: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `ImportName` | `ImportName: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ShouldImport` | `ShouldImport: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `CreateTemplateFromData` | `CreateTemplateFromData(): Map` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetStatuses` | `GetStatuses(): Dictionary` | - | RobloxScriptSecurity | Unsafe | - |

### BasePart

- Superclass: `PVInstance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotBrowsable`
- Member count: 102

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Anchored` | `Anchored: bool` | Part | Read=None; Write=None | ReadSafe | - |
| Property | `AssemblyAngularVelocity` | `AssemblyAngularVelocity: Vector3` | Assembly | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `AssemblyCenterOfMass` | `AssemblyCenterOfMass: Vector3` | Assembly | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `AssemblyLinearVelocity` | `AssemblyLinearVelocity: Vector3` | Assembly | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `AssemblyMass` | `AssemblyMass: float` | Assembly | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `AssemblyRootPart` | `AssemblyRootPart: BasePart` | Assembly | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `BackParamA` | `BackParamA: float` | Surface Inputs | Read=None; Write=None | ReadSafe | Hidden, Deprecated |
| Property | `BackParamB` | `BackParamB: float` | Surface Inputs | Read=None; Write=None | ReadSafe | Hidden, Deprecated |
| Property | `BackSurface` | `BackSurface: SurfaceType` | Surface | Read=None; Write=None | ReadSafe | - |
| Property | `BackSurfaceInput` | `BackSurfaceInput: InputType` | Surface Inputs | Read=None; Write=None | ReadSafe | Hidden, Deprecated |
| Property | `BottomParamA` | `BottomParamA: float` | Surface Inputs | Read=None; Write=None | ReadSafe | Hidden, Deprecated |
| Property | `BottomParamB` | `BottomParamB: float` | Surface Inputs | Read=None; Write=None | ReadSafe | Hidden, Deprecated |
| Property | `BottomSurface` | `BottomSurface: SurfaceType` | Surface | Read=None; Write=None | ReadSafe | - |
| Property | `BottomSurfaceInput` | `BottomSurfaceInput: InputType` | Surface Inputs | Read=None; Write=None | ReadSafe | Hidden, Deprecated |
| Property | `BrickColor` | `BrickColor: BrickColor` | Appearance | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `CFrame` | `CFrame: CFrame` | Transform | Read=None; Write=None | ReadSafe | - |
| Property | `CanCollide` | `CanCollide: bool` | Collision | Read=None; Write=None | ReadSafe | - |
| Property | `CanQuery` | `CanQuery: bool` | Collision | Read=None; Write=None | ReadSafe | - |
| Property | `CanTouch` | `CanTouch: bool` | Collision | Read=None; Write=None | ReadSafe | - |
| Property | `CastShadow` | `CastShadow: bool` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `CenterOfMass` | `CenterOfMass: Vector3` | Part | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `CollisionGroup` | `CollisionGroup: string` | Collision | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `CollisionGroupId` | `CollisionGroupId: int` | Collision | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Property | `Color` | `Color: Color3` | Appearance | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `CurrentPhysicalProperties` | `CurrentPhysicalProperties: PhysicalProperties` | Part | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `CustomPhysicalProperties` | `CustomPhysicalProperties: PhysicalProperties` | Part | Read=None; Write=None | ReadSafe | - |
| Property | `Elasticity` | `Elasticity: float` | Part | Read=None; Write=None | ReadSafe | Hidden, NotReplicated, Deprecated |
| Property | `EnableFluidForces` | `EnableFluidForces: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `ExtentsCFrame` | `ExtentsCFrame: CFrame` | Transform | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `ExtentsSize` | `ExtentsSize: Vector3` | Transform | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Friction` | `Friction: float` | Part | Read=None; Write=None | ReadSafe | Hidden, NotReplicated, Deprecated |
| Property | `FrontParamA` | `FrontParamA: float` | Surface Inputs | Read=None; Write=None | ReadSafe | Hidden, Deprecated |
| Property | `FrontParamB` | `FrontParamB: float` | Surface Inputs | Read=None; Write=None | ReadSafe | Hidden, Deprecated |
| Property | `FrontSurface` | `FrontSurface: SurfaceType` | Surface | Read=None; Write=None | ReadSafe | - |
| Property | `FrontSurfaceInput` | `FrontSurfaceInput: InputType` | Surface Inputs | Read=None; Write=None | ReadSafe | Hidden, Deprecated |
| Property | `LeftParamA` | `LeftParamA: float` | Surface Inputs | Read=None; Write=None | ReadSafe | Hidden, Deprecated |
| Property | `LeftParamB` | `LeftParamB: float` | Surface Inputs | Read=None; Write=None | ReadSafe | Hidden, Deprecated |
| Property | `LeftSurface` | `LeftSurface: SurfaceType` | Surface | Read=None; Write=None | ReadSafe | - |
| Property | `LeftSurfaceInput` | `LeftSurfaceInput: InputType` | Surface Inputs | Read=None; Write=None | ReadSafe | Hidden, Deprecated |
| Property | `LocalTransparencyModifier` | `LocalTransparencyModifier: float` | Data | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `Locked` | `Locked: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Mass` | `Mass: float` | Part | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Massless` | `Massless: bool` | Part | Read=None; Write=None | ReadSafe | - |
| Property | `Material` | `Material: Material` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `MaterialVariant` | `MaterialVariant: string` | Appearance | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Orientation` | `Orientation: Vector3` | Transform | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `PivotOffset` | `PivotOffset: CFrame` | Pivot | Read=None; Write=None | ReadSafe | - |
| Property | `Position` | `Position: Vector3` | Transform | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `ReceiveAge` | `ReceiveAge: float` | Part | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Reflectance` | `Reflectance: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `ResizeIncrement` | `ResizeIncrement: int` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `ResizeableFaces` | `ResizeableFaces: Faces` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `RightParamA` | `RightParamA: float` | Surface Inputs | Read=None; Write=None | ReadSafe | Hidden, Deprecated |
| Property | `RightParamB` | `RightParamB: float` | Surface Inputs | Read=None; Write=None | ReadSafe | Hidden, Deprecated |
| Property | `RightSurface` | `RightSurface: SurfaceType` | Surface | Read=None; Write=None | ReadSafe | - |
| Property | `RightSurfaceInput` | `RightSurfaceInput: InputType` | Surface Inputs | Read=None; Write=None | ReadSafe | Hidden, Deprecated |
| Property | `RootPriority` | `RootPriority: int` | Part | Read=None; Write=None | ReadSafe | - |
| Property | `RotVelocity` | `RotVelocity: Vector3` | Data | Read=None; Write=None | ReadSafe | Hidden, Deprecated |
| Property | `Rotation` | `Rotation: Vector3` | Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Size` | `Size: Vector3` | Transform | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `SpecificGravity` | `SpecificGravity: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated, Deprecated |
| Property | `TopParamA` | `TopParamA: float` | Surface Inputs | Read=None; Write=None | ReadSafe | Hidden, Deprecated |
| Property | `TopParamB` | `TopParamB: float` | Surface Inputs | Read=None; Write=None | ReadSafe | Hidden, Deprecated |
| Property | `TopSurface` | `TopSurface: SurfaceType` | Surface | Read=None; Write=None | ReadSafe | - |
| Property | `TopSurfaceInput` | `TopSurfaceInput: InputType` | Surface Inputs | Read=None; Write=None | ReadSafe | Hidden, Deprecated |
| Property | `Transparency` | `Transparency: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Velocity` | `Velocity: Vector3` | Data | Read=None; Write=None | ReadSafe | Hidden, Deprecated |
| Property | `brickColor` | `brickColor: BrickColor` | Appearance | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Function | `ApplyAngularImpulse` | `ApplyAngularImpulse(impulse: Vector3): null` | - | None | Unsafe | - |
| Function | `ApplyImpulse` | `ApplyImpulse(impulse: Vector3): null` | - | None | Unsafe | - |
| Function | `ApplyImpulseAtPosition` | `ApplyImpulseAtPosition(impulse: Vector3, position: Vector3): null` | - | None | Unsafe | - |
| Function | `BreakJoints` | `BreakJoints(): null` | - | None | Unsafe | Deprecated |
| Function | `CanCollideWith` | `CanCollideWith(part: BasePart): bool` | - | None | Safe | - |
| Function | `CanSetNetworkOwnership` | `CanSetNetworkOwnership(): Tuple` | - | None | Unsafe | - |
| Function | `GetClosestPointOnSurface` | `GetClosestPointOnSurface(position: Vector3): Vector3` | - | None | Unsafe | - |
| Function | `GetConnectedParts` | `GetConnectedParts(recursive: bool = false): Objects` | - | None | Safe | - |
| Function | `GetJoints` | `GetJoints(): Objects` | - | None | Safe | - |
| Function | `GetMass` | `GetMass(): float` | - | None | Safe | - |
| Function | `GetNetworkOwner` | `GetNetworkOwner(): Instance` | - | None | Safe | - |
| Function | `GetNetworkOwnershipAuto` | `GetNetworkOwnershipAuto(): bool` | - | None | Safe | - |
| Function | `GetNoCollisionConstraints` | `GetNoCollisionConstraints(): Objects` | - | None | Unsafe | - |
| Function | `GetRenderCFrame` | `GetRenderCFrame(): CFrame` | - | None | Unsafe | Deprecated |
| Function | `GetRootPart` | `GetRootPart(): Instance` | - | None | Safe | - |
| Function | `GetTouchingParts` | `GetTouchingParts(): Objects` | - | None | Unsafe | - |
| Function | `GetVelocityAtPosition` | `GetVelocityAtPosition(position: Vector3): Vector3` | - | None | Safe | - |
| Function | `IsGrounded` | `IsGrounded(): bool` | - | None | Safe | - |
| Function | `MakeJoints` | `MakeJoints(): null` | - | None | Unsafe | Deprecated |
| Function | `Resize` | `Resize(normalId: NormalId, deltaAmount: int): bool` | - | None | Unsafe | - |
| Function | `SetNetworkOwner` | `SetNetworkOwner(playerInstance: Player = nil): null` | - | None | Unsafe | - |
| Function | `SetNetworkOwnershipAuto` | `SetNetworkOwnershipAuto(): null` | - | None | Unsafe | - |
| Function | `breakJoints` | `breakJoints(): null` | - | None | Unsafe | Deprecated |
| Function | `getMass` | `getMass(): float` | - | None | Unsafe | Deprecated |
| Function | `makeJoints` | `makeJoints(): null` | - | None | Unsafe | Deprecated |
| Function | `resize` | `resize(normalId: NormalId, deltaAmount: int): bool` | - | None | Unsafe | Deprecated |
| Function | `IntersectAsync` | `IntersectAsync(parts: Objects, collisionfidelity: CollisionFidelity = Default, renderFidelity: RenderFidelity = Automatic): Instance` | - | None | Unsafe | Yields |
| Function | `SubtractAsync` | `SubtractAsync(parts: Objects, collisionfidelity: CollisionFidelity = Default, renderFidelity: RenderFidelity = Automatic): Instance` | - | None | Unsafe | Yields |
| Function | `UnionAsync` | `UnionAsync(parts: Objects, collisionfidelity: CollisionFidelity = Default, renderFidelity: RenderFidelity = Automatic): Instance` | - | None | Unsafe | Yields |
| Event | `LocalSimulationTouched` | `LocalSimulationTouched(part: BasePart)` | - | None | Unsafe | Deprecated |
| Event | `OutfitChanged` | `OutfitChanged()` | - | None | Unsafe | Deprecated |
| Event | `StoppedTouching` | `StoppedTouching(otherPart: BasePart)` | - | None | Unsafe | Deprecated |
| Event | `TouchEnded` | `TouchEnded(otherPart: BasePart)` | - | None | Unsafe | - |
| Event | `Touched` | `Touched(otherPart: BasePart)` | - | None | Unsafe | - |

### BasePlayerGui

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetGuiObjectsAtPosition` | `GetGuiObjectsAtPosition(x: int, y: int): Objects` | - | None | Unsafe | - |
| Function | `GetGuiObjectsInCircle` | `GetGuiObjectsInCircle(position: Vector2, radius: float): Objects` | - | RobloxScriptSecurity | Unsafe | - |

### BaseScript

- Superclass: `LuaSourceContainer`
- MemoryCategory: `Script`
- Tags: `NotCreatable`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Disabled` | `Disabled: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `Enabled` | `Enabled: bool` | Behavior | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `LinkedSource` | `LinkedSource: Content` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `RunContext` | `RunContext: RunContext` | Behavior | Read=None; Write=PluginSecurity | ReadSafe | - |

### BaseWrap

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 10

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CageMeshId` | `CageMeshId: Content` | Appearance | Read=None; Write=PluginSecurity | ReadSafe | - |
| Property | `CageOrigin` | `CageOrigin: CFrame` | Appearance | Read=None; Write=PluginSecurity | ReadSafe | - |
| Property | `CageOriginWorld` | `CageOriginWorld: CFrame` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `HSRAssetId` | `HSRAssetId: Content` | Data | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `ImportOrigin` | `ImportOrigin: CFrame` | Appearance | Read=None; Write=PluginSecurity | ReadSafe | - |
| Property | `ImportOriginWorld` | `ImportOriginWorld: CFrame` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `GetFaces` | `GetFaces(cageType: CageType): Array` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetVertices` | `GetVertices(cageType: CageType): Array` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsHSRReady` | `IsHSRReady(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ModifyVertices` | `ModifyVertices(cageType: CageType, vertices: Array): null` | - | RobloxScriptSecurity | Unsafe | - |

### Beam

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 20

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Attachment0` | `Attachment0: Attachment` | Shape | Read=None; Write=None | ReadSafe | - |
| Property | `Attachment1` | `Attachment1: Attachment` | Shape | Read=None; Write=None | ReadSafe | - |
| Property | `Brightness` | `Brightness: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Color` | `Color: ColorSequence` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `CurveSize0` | `CurveSize0: float` | Shape | Read=None; Write=None | ReadSafe | - |
| Property | `CurveSize1` | `CurveSize1: float` | Shape | Read=None; Write=None | ReadSafe | - |
| Property | `Enabled` | `Enabled: bool` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `FaceCamera` | `FaceCamera: bool` | Shape | Read=None; Write=None | ReadSafe | - |
| Property | `LightEmission` | `LightEmission: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `LightInfluence` | `LightInfluence: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Segments` | `Segments: int` | Shape | Read=None; Write=None | ReadSafe | - |
| Property | `Texture` | `Texture: Content` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `TextureLength` | `TextureLength: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `TextureMode` | `TextureMode: TextureMode` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `TextureSpeed` | `TextureSpeed: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Transparency` | `Transparency: NumberSequence` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Width0` | `Width0: float` | Shape | Read=None; Write=None | ReadSafe | - |
| Property | `Width1` | `Width1: float` | Shape | Read=None; Write=None | ReadSafe | - |
| Property | `ZOffset` | `ZOffset: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Function | `SetTextureOffset` | `SetTextureOffset(offset: float = 0): null` | - | None | Unsafe | - |

### BevelMesh

- Superclass: `DataModelMesh`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotBrowsable, Deprecated`
- Member count: 0


### BillboardGui

- Superclass: `LayerCollector`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 19

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Active` | `Active: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Adornee` | `Adornee: Instance` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `AlwaysOnTop` | `AlwaysOnTop: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Brightness` | `Brightness: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ClipsDescendants` | `ClipsDescendants: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `CurrentDistance` | `CurrentDistance: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `DistanceLowerLimit` | `DistanceLowerLimit: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `DistanceStep` | `DistanceStep: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `DistanceUpperLimit` | `DistanceUpperLimit: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ExtentsOffset` | `ExtentsOffset: Vector3` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ExtentsOffsetWorldSpace` | `ExtentsOffsetWorldSpace: Vector3` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `LightInfluence` | `LightInfluence: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `MaxDistance` | `MaxDistance: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `PlayerToHideFrom` | `PlayerToHideFrom: Instance` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Size` | `Size: UDim2` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `SizeOffset` | `SizeOffset: Vector2` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `StudsOffset` | `StudsOffset: Vector3` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `StudsOffsetWorldSpace` | `StudsOffsetWorldSpace: Vector3` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `GetScreenSpaceBounds` | `GetScreenSpaceBounds(): Variant` | - | RobloxScriptSecurity | Unsafe | - |

### BinaryStringValue

- Superclass: `ValueBase`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Event | `Changed` | `Changed(value: BinaryString)` | - | None | Unsafe | - |

### BindableEvent

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `Fire` | `Fire(arguments: Tuple): null` | - | None | Safe | - |
| Event | `Event` | `Event(arguments: Tuple)` | - | None | Unsafe | - |

### BindableFunction

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `Invoke` | `Invoke(arguments: Tuple): Tuple` | - | None | Unsafe | Yields |
| Callback | `OnInvoke` | `OnInvoke(arguments: Tuple): Tuple` | - | None | Unsafe | - |

### BlockMesh

- Superclass: `BevelMesh`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 0


### BloomEffect

- Superclass: `PostEffect`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Intensity` | `Intensity: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Size` | `Size: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Threshold` | `Threshold: float` | State | Read=None; Write=None | ReadSafe | - |

### BlurEffect

- Superclass: `PostEffect`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Size` | `Size: float` | State | Read=None; Write=None | ReadSafe | - |

### BodyAngularVelocity

- Superclass: `BodyMover`
- MemoryCategory: `Instances`
- Tags: `Deprecated`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AngularVelocity` | `AngularVelocity: Vector3` | Goals | Read=None; Write=None | ReadSafe | - |
| Property | `MaxTorque` | `MaxTorque: Vector3` | Goals | Read=None; Write=None | ReadSafe | - |
| Property | `P` | `P: float` | Goals | Read=None; Write=None | ReadSafe | - |
| Property | `angularvelocity` | `angularvelocity: Vector3` | Goals | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Property | `maxTorque` | `maxTorque: Vector3` | Goals | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |

### BodyColors

- Superclass: `CharacterAppearance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 12

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `HeadColor` | `HeadColor: BrickColor` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `HeadColor3` | `HeadColor3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `LeftArmColor` | `LeftArmColor: BrickColor` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `LeftArmColor3` | `LeftArmColor3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `LeftLegColor` | `LeftLegColor: BrickColor` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `LeftLegColor3` | `LeftLegColor3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `RightArmColor` | `RightArmColor: BrickColor` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `RightArmColor3` | `RightArmColor3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `RightLegColor` | `RightLegColor: BrickColor` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `RightLegColor3` | `RightLegColor3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `TorsoColor` | `TorsoColor: BrickColor` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `TorsoColor3` | `TorsoColor3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |

### BodyForce

- Superclass: `BodyMover`
- MemoryCategory: `Instances`
- Tags: `Deprecated`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Force` | `Force: Vector3` | Goals | Read=None; Write=None | ReadSafe | - |
| Property | `force` | `force: Vector3` | Goals | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |

### BodyGyro

- Superclass: `BodyMover`
- MemoryCategory: `Instances`
- Tags: `Deprecated`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CFrame` | `CFrame: CFrame` | Goals | Read=None; Write=None | ReadSafe | - |
| Property | `D` | `D: float` | Goals | Read=None; Write=None | ReadSafe | - |
| Property | `MaxTorque` | `MaxTorque: Vector3` | Goals | Read=None; Write=None | ReadSafe | - |
| Property | `P` | `P: float` | Goals | Read=None; Write=None | ReadSafe | - |
| Property | `cframe` | `cframe: CFrame` | Goals | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Property | `maxTorque` | `maxTorque: Vector3` | Goals | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |

### BodyMover

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Deprecated`
- Member count: 0


### BodyPosition

- Superclass: `BodyMover`
- MemoryCategory: `Instances`
- Tags: `Deprecated`
- Member count: 9

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `D` | `D: float` | Goals | Read=None; Write=None | ReadSafe | - |
| Property | `MaxForce` | `MaxForce: Vector3` | Goals | Read=None; Write=None | ReadSafe | - |
| Property | `P` | `P: float` | Goals | Read=None; Write=None | ReadSafe | - |
| Property | `Position` | `Position: Vector3` | Goals | Read=None; Write=None | ReadSafe | - |
| Property | `maxForce` | `maxForce: Vector3` | Goals | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Property | `position` | `position: Vector3` | Goals | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Function | `GetLastForce` | `GetLastForce(): Vector3` | - | None | Unsafe | - |
| Function | `lastForce` | `lastForce(): Vector3` | - | None | Unsafe | Deprecated |
| Event | `ReachedTarget` | `ReachedTarget()` | - | None | Unsafe | - |

### BodyThrust

- Superclass: `BodyMover`
- MemoryCategory: `Instances`
- Tags: `Deprecated`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Force` | `Force: Vector3` | Goals | Read=None; Write=None | ReadSafe | - |
| Property | `Location` | `Location: Vector3` | Goals | Read=None; Write=None | ReadSafe | - |
| Property | `force` | `force: Vector3` | Goals | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Property | `location` | `location: Vector3` | Goals | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |

### BodyVelocity

- Superclass: `BodyMover`
- MemoryCategory: `Instances`
- Tags: `Deprecated`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `MaxForce` | `MaxForce: Vector3` | Goals | Read=None; Write=None | ReadSafe | - |
| Property | `P` | `P: float` | Goals | Read=None; Write=None | ReadSafe | - |
| Property | `Velocity` | `Velocity: Vector3` | Goals | Read=None; Write=None | ReadSafe | - |
| Property | `maxForce` | `maxForce: Vector3` | Goals | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Property | `velocity` | `velocity: Vector3` | Goals | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Function | `GetLastForce` | `GetLastForce(): Vector3` | - | None | Unsafe | - |
| Function | `lastForce` | `lastForce(): Vector3` | - | None | Unsafe | - |

### Bone

- Superclass: `Attachment`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Transform` | `Transform: CFrame` | Transform | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `TransformedCFrame` | `TransformedCFrame: CFrame` | Derived Data | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `TransformedWorldCFrame` | `TransformedWorldCFrame: CFrame` | Derived World Data | Read=None; Write=None | Unsafe | ReadOnly, NotReplicated |

### BoolValue

- Superclass: `ValueBase`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Value` | `Value: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Event | `Changed` | `Changed(value: bool)` | - | None | Unsafe | - |
| Event | `changed` | `changed(value: bool)` | - | None | Unsafe | Deprecated |

### BoxHandleAdornment

- Superclass: `HandleAdornment`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Size` | `Size: Vector3` | Data | Read=None; Write=None | ReadSafe | - |

### Breakpoint

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotReplicated`
- Member count: 11

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Condition` | `Condition: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `ContinueExecution` | `ContinueExecution: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `Enabled` | `Enabled: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `Id` | `Id: int` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Line` | `Line: int` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `LogMessage` | `LogMessage: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `MetaBreakpointId` | `MetaBreakpointId: int` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `RemoveOnHit` | `RemoveOnHit: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `Script` | `Script: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Valid` | `Valid: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Verified` | `Verified: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |

### BrickColorValue

- Superclass: `ValueBase`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Value` | `Value: BrickColor` | Data | Read=None; Write=None | ReadSafe | - |
| Event | `Changed` | `Changed(value: BrickColor)` | - | None | Unsafe | - |
| Event | `changed` | `changed(value: BrickColor)` | - | None | Unsafe | Deprecated |

### BrowserService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 13

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `CloseBrowserWindow` | `CloseBrowserWindow(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `CopyAuthCookieFromBrowserToEngine` | `CopyAuthCookieFromBrowserToEngine(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `EmitHybridEvent` | `EmitHybridEvent(moduleName: string, eventName: string, params: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ExecuteJavaScript` | `ExecuteJavaScript(javascript: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `OpenBrowserWindow` | `OpenBrowserWindow(url: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `OpenNativeOverlay` | `OpenNativeOverlay(title: string, url: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `OpenWeChatAuthWindow` | `OpenWeChatAuthWindow(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ReturnToJavaScript` | `ReturnToJavaScript(callbackId: string, success: bool, params: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SendCommand` | `SendCommand(command: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `AuthCookieCopiedToEngine` | `AuthCookieCopiedToEngine()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `BrowserWindowClosed` | `BrowserWindowClosed()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `BrowserWindowWillNavigate` | `BrowserWindowWillNavigate(url: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `JavaScriptCallback` | `JavaScriptCallback(content: string)` | - | RobloxScriptSecurity | Unsafe | - |

### BubbleChatConfiguration

- Superclass: `TextChatConfigurations`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 16

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AdorneeName` | `AdorneeName: string` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `BackgroundColor3` | `BackgroundColor3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `BackgroundTransparency` | `BackgroundTransparency: double` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `BubbleDuration` | `BubbleDuration: float` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `BubblesSpacing` | `BubblesSpacing: float` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `Enabled` | `Enabled: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `Font` | `Font: Font` | Appearance | Read=None; Write=None | ReadSafe | Hidden |
| Property | `FontFace` | `FontFace: Font` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `LocalPlayerStudsOffset` | `LocalPlayerStudsOffset: Vector3` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `MaxBubbles` | `MaxBubbles: float` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `MaxDistance` | `MaxDistance: float` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `MinimizeDistance` | `MinimizeDistance: float` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `TailVisible` | `TailVisible: bool` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `TextColor3` | `TextColor3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `TextSize` | `TextSize: int64` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `VerticalStudsOffset` | `VerticalStudsOffset: float` | Behavior | Read=None; Write=None | ReadSafe | - |

### BubbleChatMessageProperties

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `BackgroundColor3` | `BackgroundColor3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `BackgroundTransparency` | `BackgroundTransparency: double` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `FontFace` | `FontFace: Font` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `TextColor3` | `TextColor3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `TextSize` | `TextSize: int64` | Appearance | Read=None; Write=None | ReadSafe | - |

### BulkImportService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `LaunchBulkImport` | `LaunchBulkImport(assetTypeToImport: int): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ShowBulkImportView` | `ShowBulkImportView(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `AssetImported` | `AssetImported(assetType: AssetType, name: string, id: int64)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `BulkImportFinished` | `BulkImportFinished(state: int)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `BulkImportStarted` | `BulkImportStarted()` | - | RobloxScriptSecurity | Unsafe | - |

### BuoyancySensor

- Superclass: `SensorBase`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `FullySubmerged` | `FullySubmerged: bool` | Output | Read=None; Write=None | ReadSafe | - |
| Property | `TouchingSurface` | `TouchingSurface: bool` | Output | Read=None; Write=None | ReadSafe | - |

### CacheableContentProvider

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### CalloutService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `AttachCallout` | `AttachCallout(definitionId: string, locationId: string, target: Instance): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `DefineCallout` | `DefineCallout(definitionId: string, title: string, description: string, learnMoreURL: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `DetachCalloutsByDefinitionId` | `DetachCalloutsByDefinitionId(definitionId: string): null` | - | RobloxScriptSecurity | Unsafe | - |

### Camera

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotReplicated`
- Member count: 35

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CFrame` | `CFrame: CFrame` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `CameraSubject` | `CameraSubject: Instance` | Camera | Read=None; Write=None | ReadSafe | - |
| Property | `CameraType` | `CameraType: CameraType` | Camera | Read=None; Write=None | ReadSafe | - |
| Property | `CoordinateFrame` | `CoordinateFrame: CFrame` | Data | Read=None; Write=None | ReadSafe | Hidden, NotReplicated, Deprecated |
| Property | `DiagonalFieldOfView` | `DiagonalFieldOfView: float` | Camera | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `FieldOfView` | `FieldOfView: float` | Camera | Read=None; Write=None | ReadSafe | - |
| Property | `FieldOfViewMode` | `FieldOfViewMode: FieldOfViewMode` | Camera | Read=None; Write=None | ReadSafe | - |
| Property | `Focus` | `Focus: CFrame` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `HeadLocked` | `HeadLocked: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `HeadScale` | `HeadScale: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `MaxAxisFieldOfView` | `MaxAxisFieldOfView: float` | Camera | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `NearPlaneZ` | `NearPlaneZ: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `VRTiltAndRollEnabled` | `VRTiltAndRollEnabled: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ViewportSize` | `ViewportSize: Vector2` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `focus` | `focus: CFrame` | Data | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Function | `GetLargestCutoffDistance` | `GetLargestCutoffDistance(ignoreList: Objects): float` | - | None | Unsafe | Deprecated |
| Function | `GetPanSpeed` | `GetPanSpeed(): float` | - | None | Unsafe | Deprecated |
| Function | `GetPartsObscuringTarget` | `GetPartsObscuringTarget(castPoints: Array, ignoreList: Objects): Objects` | - | None | Unsafe | - |
| Function | `GetRenderCFrame` | `GetRenderCFrame(): CFrame` | - | None | Unsafe | - |
| Function | `GetRoll` | `GetRoll(): float` | - | None | Unsafe | - |
| Function | `GetTiltSpeed` | `GetTiltSpeed(): float` | - | None | Unsafe | Deprecated |
| Function | `Interpolate` | `Interpolate(endPos: CFrame, endFocus: CFrame, duration: float): null` | - | None | Unsafe | Deprecated |
| Function | `PanUnits` | `PanUnits(units: int): null` | - | None | Unsafe | Deprecated |
| Function | `ScreenPointToRay` | `ScreenPointToRay(x: float, y: float, depth: float = 0): Ray` | - | None | Safe | - |
| Function | `SetCameraPanMode` | `SetCameraPanMode(mode: CameraPanMode = Classic): null` | - | None | Unsafe | - |
| Function | `SetImageServerView` | `SetImageServerView(modelCoord: CFrame): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetRoll` | `SetRoll(rollAngle: float): null` | - | None | Unsafe | - |
| Function | `TiltUnits` | `TiltUnits(units: int): bool` | - | None | Unsafe | Deprecated |
| Function | `ViewportPointToRay` | `ViewportPointToRay(x: float, y: float, depth: float = 0): Ray` | - | None | Safe | - |
| Function | `WorldToScreenPoint` | `WorldToScreenPoint(worldPoint: Vector3): Tuple` | - | None | Safe | - |
| Function | `WorldToViewportPoint` | `WorldToViewportPoint(worldPoint: Vector3): Tuple` | - | None | Safe | - |
| Function | `Zoom` | `Zoom(distance: float): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ZoomToExtents` | `ZoomToExtents(boundingBoxCFrame: CFrame, boundingBoxSize: Vector3): null` | - | None | Unsafe | - |
| Event | `FirstPersonTransition` | `FirstPersonTransition(entering: bool)` | - | LocalUserSecurity | Unsafe | - |
| Event | `InterpolationFinished` | `InterpolationFinished()` | - | None | Unsafe | - |

### CanvasGroup

- Superclass: `GuiObject`
- MemoryCategory: `Gui`
- Tags: `-`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `GroupColor3` | `GroupColor3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `GroupTransparency` | `GroupTransparency: float` | Appearance | Read=None; Write=None | ReadSafe | - |

### CaptureService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `RetrieveCaptures` | `RetrieveCaptures(): Array` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SaveScreenshotCapture` | `SaveScreenshotCapture(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetCaptureSizeAsync` | `GetCaptureSizeAsync(captureContentId: Content): Vector2` | - | RobloxScriptSecurity | Unsafe | Yields |
| Event | `CaptureSaved` | `CaptureSaved(captureInfo: Dictionary)` | - | RobloxScriptSecurity | Unsafe | - |

### CatalogPages

- Superclass: `Pages`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 0


### CFrameValue

- Superclass: `ValueBase`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Value` | `Value: CFrame` | Data | Read=None; Write=None | ReadSafe | - |
| Event | `Changed` | `Changed(value: CFrame)` | - | None | Unsafe | - |
| Event | `changed` | `changed(value: CFrame)` | - | None | Unsafe | Deprecated |

### ChangeHistoryService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 14

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `FinishRecording` | `FinishRecording(identifier: string, operation: FinishRecordingOperation, finalOptions: Dictionary?): null` | - | PluginSecurity | Unsafe | - |
| Function | `GetCanRedo` | `GetCanRedo(): Tuple` | - | PluginSecurity | Unsafe | - |
| Function | `GetCanUndo` | `GetCanUndo(): Tuple` | - | PluginSecurity | Unsafe | - |
| Function | `IsRecordingInProgress` | `IsRecordingInProgress(identifier: string?): bool` | - | PluginSecurity | Unsafe | - |
| Function | `Redo` | `Redo(): null` | - | PluginSecurity | Unsafe | - |
| Function | `ResetWaypoints` | `ResetWaypoints(): null` | - | PluginSecurity | Unsafe | - |
| Function | `SetEnabled` | `SetEnabled(state: bool): null` | - | PluginSecurity | Unsafe | - |
| Function | `SetWaypoint` | `SetWaypoint(name: string): null` | - | PluginSecurity | Unsafe | - |
| Function | `TryBeginRecording` | `TryBeginRecording(name: string, displayName: string?): string?` | - | PluginSecurity | Unsafe | - |
| Function | `Undo` | `Undo(): null` | - | PluginSecurity | Unsafe | - |
| Event | `OnRecordingFinished` | `OnRecordingFinished(name: string, displayName: string?, identifier: string?, operationn: FinishRecordingOperation, finalOptions: Dictionary?)` | - | PluginSecurity | Unsafe | - |
| Event | `OnRecordingStarted` | `OnRecordingStarted(name: string, displayName: string?)` | - | PluginSecurity | Unsafe | - |
| Event | `OnRedo` | `OnRedo(waypoint: string)` | - | PluginSecurity | Unsafe | - |
| Event | `OnUndo` | `OnUndo(waypoint: string)` | - | PluginSecurity | Unsafe | - |

### ChannelSelectorSoundEffect

- Superclass: `CustomSoundEffect`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotBrowsable`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Channel` | `Channel: int` | State | Read=None; Write=None | ReadSafe | - |

### CharacterAppearance

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 0


### CharacterMesh

- Superclass: `CharacterAppearance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `BaseTextureId` | `BaseTextureId: int64` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `BodyPart` | `BodyPart: BodyPart` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `MeshId` | `MeshId: int64` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `OverlayTextureId` | `OverlayTextureId: int64` | Data | Read=None; Write=None | ReadSafe | - |

### Chat

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 15

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `BubbleChatEnabled` | `BubbleChatEnabled: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `LoadDefaultChat` | `LoadDefaultChat: bool` | Behavior | Read=None; Write=NotAccessibleSecurity | ReadSafe | - |
| Function | `Chat` | `Chat(partOrCharacter: Instance, message: string, color: ChatColor = Blue): null` | - | None | Unsafe | - |
| Function | `ChatLocal` | `ChatLocal(partOrCharacter: Instance, message: string, color: ChatColor = Blue): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetShouldUseLuaChat` | `GetShouldUseLuaChat(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `InvokeChatCallback` | `InvokeChatCallback(callbackType: ChatCallbackType, callbackArguments: Tuple): Tuple` | - | None | Unsafe | - |
| Function | `RegisterChatCallback` | `RegisterChatCallback(callbackType: ChatCallbackType, callbackFunction: Function): null` | - | None | Unsafe | - |
| Function | `SetBubbleChatSettings` | `SetBubbleChatSettings(settings: Variant): null` | - | None | Unsafe | - |
| Function | `CanUserChatAsync` | `CanUserChatAsync(userId: int64): bool` | - | None | Unsafe | Yields |
| Function | `CanUsersChatAsync` | `CanUsersChatAsync(userIdFrom: int64, userIdTo: int64): bool` | - | None | Unsafe | Yields |
| Function | `FilterStringAsync` | `FilterStringAsync(stringToFilter: string, playerFrom: Player, playerTo: Player): string` | - | None | Unsafe | Yields |
| Function | `FilterStringForBroadcast` | `FilterStringForBroadcast(stringToFilter: string, playerFrom: Player): string` | - | None | Unsafe | Yields |
| Function | `FilterStringForPlayerAsync` | `FilterStringForPlayerAsync(stringToFilter: string, playerToFilterFor: Player): string` | - | None | Unsafe | Yields, Deprecated |
| Event | `BubbleChatSettingsChanged` | `BubbleChatSettingsChanged(settings: Variant)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `Chatted` | `Chatted(part: Instance, message: string, color: ChatColor)` | - | None | Unsafe | - |

### ChatInputBarConfiguration

- Superclass: `TextChatConfigurations`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 19

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AbsolutePosition` | `AbsolutePosition: Vector2` | Data | Read=None; Write=None | Unsafe | ReadOnly, NotReplicated |
| Property | `AbsolutePositionWrite` | `AbsolutePositionWrite: Vector2` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `AbsoluteSize` | `AbsoluteSize: Vector2` | Data | Read=None; Write=None | Unsafe | ReadOnly, NotReplicated |
| Property | `AbsoluteSizeWrite` | `AbsoluteSizeWrite: Vector2` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `AutocompleteEnabled` | `AutocompleteEnabled: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `BackgroundColor3` | `BackgroundColor3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `BackgroundTransparency` | `BackgroundTransparency: double` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Enabled` | `Enabled: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `FontFace` | `FontFace: Font` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `IsFocused` | `IsFocused: bool` | Data | Read=None; Write=None | Unsafe | ReadOnly, NotReplicated |
| Property | `IsFocusedWrite` | `IsFocusedWrite: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `KeyboardKeyCode` | `KeyboardKeyCode: KeyCode` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `PlaceholderColor3` | `PlaceholderColor3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `TargetTextChannel` | `TargetTextChannel: TextChannel` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `TextBox` | `TextBox: TextBox` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `TextColor3` | `TextColor3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `TextSize` | `TextSize: int64` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `TextStrokeColor3` | `TextStrokeColor3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `TextStrokeTransparency` | `TextStrokeTransparency: double` | Appearance | Read=None; Write=None | ReadSafe | - |

### ChatWindowConfiguration

- Superclass: `TextChatConfigurations`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 16

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AbsolutePosition` | `AbsolutePosition: Vector2` | Data | Read=None; Write=None | Unsafe | ReadOnly, NotReplicated |
| Property | `AbsolutePositionWrite` | `AbsolutePositionWrite: Vector2` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `AbsoluteSize` | `AbsoluteSize: Vector2` | Data | Read=None; Write=None | Unsafe | ReadOnly, NotReplicated |
| Property | `AbsoluteSizeWrite` | `AbsoluteSizeWrite: Vector2` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `BackgroundColor3` | `BackgroundColor3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `BackgroundTransparency` | `BackgroundTransparency: double` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Enabled` | `Enabled: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `FontFace` | `FontFace: Font` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `HeightScale` | `HeightScale: float` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `HorizontalAlignment` | `HorizontalAlignment: HorizontalAlignment` | Data | Read=None; Write=None | Unsafe | - |
| Property | `TextColor3` | `TextColor3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `TextSize` | `TextSize: int64` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `TextStrokeColor3` | `TextStrokeColor3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `TextStrokeTransparency` | `TextStrokeTransparency: double` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `VerticalAlignment` | `VerticalAlignment: VerticalAlignment` | Data | Read=None; Write=None | Unsafe | - |
| Property | `WidthScale` | `WidthScale: float` | Behavior | Read=None; Write=None | ReadSafe | - |

### ChorusSoundEffect

- Superclass: `SoundEffect`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Depth` | `Depth: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Mix` | `Mix: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Rate` | `Rate: float` | State | Read=None; Write=None | ReadSafe | - |

### ClickDetector

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CursorIcon` | `CursorIcon: Content` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `MaxActivationDistance` | `MaxActivationDistance: float` | Data | Read=None; Write=None | ReadSafe | - |
| Event | `MouseClick` | `MouseClick(playerWhoClicked: Player)` | - | None | Unsafe | - |
| Event | `MouseHoverEnter` | `MouseHoverEnter(playerWhoHovered: Player)` | - | None | Unsafe | - |
| Event | `MouseHoverLeave` | `MouseHoverLeave(playerWhoHovered: Player)` | - | None | Unsafe | - |
| Event | `RightMouseClick` | `RightMouseClick(playerWhoClicked: Player)` | - | None | Unsafe | - |
| Event | `mouseClick` | `mouseClick(playerWhoClicked: Player)` | - | None | Unsafe | Deprecated |

### ClientReplicator

- Superclass: `NetworkReplicator`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `RequestRCCProfilerData` | `RequestRCCProfilerData(frameRate: int, timeFrame: int): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RequestServerScriptProfiling` | `RequestServerScriptProfiling(start: bool, frequency: int?): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RequestServerStats` | `RequestServerStats(request: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `RCCProfilerDataComplete` | `RCCProfilerDataComplete(success: bool, message: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `StatsReceived` | `StatsReceived(stats: Dictionary)` | - | RobloxScriptSecurity | Unsafe | - |

### ClimbController

- Superclass: `ControllerBase`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AccelerationTime` | `AccelerationTime: float` | Movement | Read=None; Write=None | ReadSafe | - |
| Property | `BalanceMaxTorque` | `BalanceMaxTorque: float` | Balance | Read=None; Write=None | ReadSafe | - |
| Property | `BalanceSpeed` | `BalanceSpeed: float` | Balance | Read=None; Write=None | ReadSafe | - |
| Property | `MoveMaxForce` | `MoveMaxForce: float` | Movement | Read=None; Write=None | ReadSafe | - |

### Clothing

- Superclass: `CharacterAppearance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Color3` | `Color3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |

### CloudLocalizationTable

- Superclass: `LocalizationTable`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 0


### Clouds

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Color` | `Color: Color3` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Cover` | `Cover: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Density` | `Density: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Enabled` | `Enabled: bool` | State | Read=None; Write=None | ReadSafe | - |

### ClusterPacketCache

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### CollectionService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 13

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `AddTag` | `AddTag(instance: Instance, tag: string): null` | - | None | Unsafe | - |
| Function | `GetAllTags` | `GetAllTags(): Array` | - | None | Safe | - |
| Function | `GetCollection` | `GetCollection(class: string): Objects` | - | None | Unsafe | Deprecated |
| Function | `GetInstanceAddedSignal` | `GetInstanceAddedSignal(tag: string): RBXScriptSignal` | - | None | Unsafe | - |
| Function | `GetInstanceRemovedSignal` | `GetInstanceRemovedSignal(tag: string): RBXScriptSignal` | - | None | Unsafe | - |
| Function | `GetTagged` | `GetTagged(tag: string): Objects` | - | None | Safe | - |
| Function | `GetTags` | `GetTags(instance: Instance): Array` | - | None | Safe | - |
| Function | `HasTag` | `HasTag(instance: Instance, tag: string): bool` | - | None | Safe | - |
| Function | `RemoveTag` | `RemoveTag(instance: Instance, tag: string): null` | - | None | Unsafe | - |
| Event | `ItemAdded` | `ItemAdded(instance: Instance)` | - | None | Unsafe | Deprecated |
| Event | `ItemRemoved` | `ItemRemoved(instance: Instance)` | - | None | Unsafe | Deprecated |
| Event | `TagAdded` | `TagAdded(tag: string)` | - | None | Unsafe | - |
| Event | `TagRemoved` | `TagRemoved(tag: string)` | - | None | Unsafe | - |

### Color3Value

- Superclass: `ValueBase`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Value` | `Value: Color3` | Data | Read=None; Write=None | ReadSafe | - |
| Event | `Changed` | `Changed(value: Color3)` | - | None | Unsafe | - |
| Event | `changed` | `changed(value: Color3)` | - | None | Unsafe | Deprecated |

### ColorCorrectionEffect

- Superclass: `PostEffect`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Brightness` | `Brightness: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Contrast` | `Contrast: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Saturation` | `Saturation: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `TintColor` | `TintColor: Color3` | State | Read=None; Write=None | ReadSafe | - |

### CommandInstance

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 11

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AllowGUIAccessPoints` | `AllowGUIAccessPoints: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Checked` | `Checked: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | NotReplicated |
| Property | `DefaultShortcut` | `DefaultShortcut: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | ReadOnly, NotReplicated |
| Property | `DisplayName` | `DisplayName: string` | Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Enabled` | `Enabled: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | NotReplicated |
| Property | `Icon` | `Icon: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | NotReplicated |
| Property | `Name` | `Name: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Permission` | `Permission: CommandPermission` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | ReadOnly, NotReplicated |
| Property | `StatusTip` | `StatusTip: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | NotReplicated |
| Function | `EnableGuiAccess` | `EnableGuiAccess(displayName: string, statusTip: string, defaultShortcut: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RegisterExecutionCallback` | `RegisterExecutionCallback(callbackFunction: Function): null` | - | RobloxScriptSecurity | Unsafe | - |

### CommandService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `Execute` | `Execute(name: string, params: Variant): Variant` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `RegisterCommand` | `RegisterCommand(plugin: Plugin, name: string, context: string, permission: CommandPermission = LocalUser): CommandInstance` | - | RobloxScriptSecurity | Unsafe | Yields |
| Event | `CommandExecuting` | `CommandExecuting(name: string, params: Variant)` | - | RobloxScriptSecurity | Unsafe | - |

### CompressorSoundEffect

- Superclass: `SoundEffect`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Attack` | `Attack: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `GainMakeup` | `GainMakeup: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Ratio` | `Ratio: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Release` | `Release: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `SideChain` | `SideChain: Instance` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Threshold` | `Threshold: float` | State | Read=None; Write=None | ReadSafe | - |

### ConeHandleAdornment

- Superclass: `HandleAdornment`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Height` | `Height: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Radius` | `Radius: float` | Data | Read=None; Write=None | ReadSafe | - |

### Configuration

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### ConfigureServerService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### Constraint

- Superclass: `Instance`
- MemoryCategory: `PhysicsParts`
- Tags: `NotCreatable`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Active` | `Active: bool` | Behavior | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Attachment0` | `Attachment0: Attachment` | Attachments | Read=None; Write=None | ReadSafe | - |
| Property | `Attachment1` | `Attachment1: Attachment` | Attachments | Read=None; Write=None | ReadSafe | - |
| Property | `Color` | `Color: BrickColor` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Enabled` | `Enabled: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `Visible` | `Visible: bool` | Appearance | Read=None; Write=None | ReadSafe | - |

### ContentProvider

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 19

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `BaseUrl` | `BaseUrl: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `RequestQueueSize` | `RequestQueueSize: int` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `CalculateNumTrianglesInMeshSync` | `CalculateNumTrianglesInMeshSync(meshId: string): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetAssetFetchStatus` | `GetAssetFetchStatus(contentId: Content): AssetFetchStatus` | - | None | Unsafe | - |
| Function | `GetAssetFetchStatusChangedSignal` | `GetAssetFetchStatusChangedSignal(contentId: Content): RBXScriptSignal` | - | None | Unsafe | - |
| Function | `GetDetailedFailedRequests` | `GetDetailedFailedRequests(): Array` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetFailedRequests` | `GetFailedRequests(): Array` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ListEncryptedAssets` | `ListEncryptedAssets(): Array` | - | None | Unsafe | - |
| Function | `Preload` | `Preload(contentId: Content): null` | - | None | Unsafe | Deprecated |
| Function | `RegisterDefaultEncryptionKey` | `RegisterDefaultEncryptionKey(encryptionKey: string): null` | - | None | Unsafe | - |
| Function | `RegisterDefaultSessionKey` | `RegisterDefaultSessionKey(sessionKey: string): null` | - | None | Unsafe | - |
| Function | `RegisterEncryptedAsset` | `RegisterEncryptedAsset(assetId: Content, encryptionKey: string): null` | - | None | Unsafe | - |
| Function | `RegisterSessionEncryptedAsset` | `RegisterSessionEncryptedAsset(contentId: Content, sessionKey: string): null` | - | None | Unsafe | - |
| Function | `SetBaseUrl` | `SetBaseUrl(url: string): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `UnregisterDefaultEncryptionKey` | `UnregisterDefaultEncryptionKey(): null` | - | None | Unsafe | - |
| Function | `UnregisterEncryptedAsset` | `UnregisterEncryptedAsset(assetId: Content): null` | - | None | Unsafe | - |
| Function | `CalculateNumTrianglesInMesh` | `CalculateNumTrianglesInMesh(meshId: string): int` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `PreloadAsync` | `PreloadAsync(contentIdList: Array, callbackFunction: Function = nil): null` | - | None | Unsafe | Yields |
| Event | `AssetFetchFailed` | `AssetFetchFailed(assetId: Content)` | - | None | Unsafe | - |

### ContextActionService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 30

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `BindAction` | `BindAction(actionName: string, functionToBind: Function, createTouchButton: bool, inputTypes: Tuple): null` | - | None | Unsafe | - |
| Function | `BindActionAtPriority` | `BindActionAtPriority(actionName: string, functionToBind: Function, createTouchButton: bool, priorityLevel: int, inputTypes: Tuple): null` | - | None | Unsafe | - |
| Function | `BindActionToInputTypes` | `BindActionToInputTypes(actionName: string, functionToBind: Function, createTouchButton: bool, inputTypes: Tuple): null` | - | None | Unsafe | Deprecated |
| Function | `BindActivate` | `BindActivate(userInputTypeForActivation: UserInputType, keyCodesForActivation: Tuple): null` | - | None | Unsafe | - |
| Function | `BindCoreAction` | `BindCoreAction(actionName: string, functionToBind: Function, createTouchButton: bool, inputTypes: Tuple): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `BindCoreActionAtPriority` | `BindCoreActionAtPriority(actionName: string, functionToBind: Function, createTouchButton: bool, priorityLevel: int, inputTypes: Tuple): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `BindCoreActivate` | `BindCoreActivate(userInputTypeForActivation: UserInputType, keyCodesForActivation: Tuple): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `CallFunction` | `CallFunction(actionName: string, state: UserInputState, inputObject: Instance): Tuple` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `FireActionButtonFoundSignal` | `FireActionButtonFoundSignal(actionName: string, actionButton: Instance): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetAllBoundActionInfo` | `GetAllBoundActionInfo(): Dictionary` | - | None | Unsafe | - |
| Function | `GetAllBoundCoreActionInfo` | `GetAllBoundCoreActionInfo(): Dictionary` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetBoundActionInfo` | `GetBoundActionInfo(actionName: string): Dictionary` | - | None | Unsafe | - |
| Function | `GetBoundCoreActionInfo` | `GetBoundCoreActionInfo(actionName: string): Dictionary` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetCurrentLocalToolIcon` | `GetCurrentLocalToolIcon(): string` | - | None | Unsafe | - |
| Function | `SetDescription` | `SetDescription(actionName: string, description: string): null` | - | None | Unsafe | - |
| Function | `SetImage` | `SetImage(actionName: string, image: string): null` | - | None | Unsafe | - |
| Function | `SetPosition` | `SetPosition(actionName: string, position: UDim2): null` | - | None | Unsafe | - |
| Function | `SetTitle` | `SetTitle(actionName: string, title: string): null` | - | None | Unsafe | - |
| Function | `UnbindAction` | `UnbindAction(actionName: string): null` | - | None | Unsafe | - |
| Function | `UnbindActivate` | `UnbindActivate(userInputTypeForActivation: UserInputType, keyCodeForActivation: KeyCode = Unknown): null` | - | None | Unsafe | - |
| Function | `UnbindAllActions` | `UnbindAllActions(): null` | - | None | Unsafe | - |
| Function | `UnbindCoreAction` | `UnbindCoreAction(actionName: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `UnbindCoreActivate` | `UnbindCoreActivate(userInputTypeForActivation: UserInputType, keyCodeForActivation: KeyCode = Unknown): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetButton` | `GetButton(actionName: string): Instance` | - | None | Unsafe | Yields |
| Event | `BoundActionAdded` | `BoundActionAdded(actionAdded: string, createTouchButton: bool, functionInfoTable: Dictionary, isCore: bool)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `BoundActionChanged` | `BoundActionChanged(actionChanged: string, changeName: string, changeTable: Dictionary)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `BoundActionRemoved` | `BoundActionRemoved(actionRemoved: string, functionInfoTable: Dictionary, isCore: bool)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `GetActionButtonEvent` | `GetActionButtonEvent(actionName: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `LocalToolEquipped` | `LocalToolEquipped(toolEquipped: Instance)` | - | None | Unsafe | - |
| Event | `LocalToolUnequipped` | `LocalToolUnequipped(toolUnequipped: Instance)` | - | None | Unsafe | - |

### Controller

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `BindButton` | `BindButton(button: Button, caption: string): null` | - | None | Unsafe | - |
| Function | `GetButton` | `GetButton(button: Button): bool` | - | None | Unsafe | - |
| Function | `UnbindButton` | `UnbindButton(button: Button): null` | - | None | Unsafe | - |
| Function | `bindButton` | `bindButton(button: Button, caption: string): null` | - | None | Unsafe | Deprecated |
| Function | `getButton` | `getButton(button: Button): bool` | - | None | Unsafe | Deprecated |
| Event | `ButtonChanged` | `ButtonChanged(button: Button)` | - | None | Unsafe | - |

### ControllerBase

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Active` | `Active: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `BalanceRigidityEnabled` | `BalanceRigidityEnabled: bool` | Balance | Read=None; Write=None | ReadSafe | - |
| Property | `MoveSpeedFactor` | `MoveSpeedFactor: float` | Movement | Read=None; Write=None | ReadSafe | - |

### ControllerManager

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ActiveController` | `ActiveController: ControllerBase` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `BaseMoveSpeed` | `BaseMoveSpeed: float` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `BaseTurnSpeed` | `BaseTurnSpeed: float` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `ClimbSensor` | `ClimbSensor: ControllerSensor` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `FacingDirection` | `FacingDirection: Vector3` | Input | Read=None; Write=None | ReadSafe | - |
| Property | `GroundSensor` | `GroundSensor: ControllerSensor` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `MovingDirection` | `MovingDirection: Vector3` | Input | Read=None; Write=None | ReadSafe | - |
| Property | `RootPart` | `RootPart: BasePart` | Behavior | Read=None; Write=None | ReadSafe | - |

### ControllerPartSensor

- Superclass: `ControllerSensor`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `HitFrame` | `HitFrame: CFrame` | Output | Read=None; Write=None | ReadSafe | - |
| Property | `HitNormal` | `HitNormal: Vector3` | Output | Read=None; Write=None | ReadSafe | - |
| Property | `SearchDistance` | `SearchDistance: float` | Input | Read=None; Write=None | ReadSafe | - |
| Property | `SensedPart` | `SensedPart: BasePart` | Output | Read=None; Write=None | ReadSafe | - |
| Property | `SensorMode` | `SensorMode: SensorMode` | Input | Read=None; Write=None | ReadSafe | - |

### ControllerSensor

- Superclass: `SensorBase`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 0


### ControllerService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### CookiesService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### CoreGui

- Superclass: `BasePlayerGui`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `SelectionImageObject` | `SelectionImageObject: GuiObject` | Appearance | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `Version` | `Version: int` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `SetUserGuiRendering` | `SetUserGuiRendering(enabled: bool, guiAdornee: Instance, faceId: NormalId, horizontalCurvature: float = 0): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `TakeScreenshot` | `TakeScreenshot(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ToggleRecording` | `ToggleRecording(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `UserGuiRenderingChanged` | `UserGuiRenderingChanged(enabled: bool, guiAdornee: Instance, faceId: NormalId, horizontalCurvature: float)` | - | RobloxScriptSecurity | Unsafe | - |

### CorePackages

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### CoreScript

- Superclass: `BaseScript`
- MemoryCategory: `Script`
- Tags: `NotCreatable, NotReplicated`
- Member count: 0


### CoreScriptDebuggingManagerHelper

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### CoreScriptSyncService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetScriptFilePath` | `GetScriptFilePath(script: Instance): Variant` | - | RobloxScriptSecurity | Unsafe | - |

### CornerWedgePart

- Superclass: `BasePart`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### CrossDMScriptChangeListener

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `IsWatchingScriptLine` | `IsWatchingScriptLine(scriptRef: string, lineNumber: int): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `StartWatchingScriptLine` | `StartWatchingScriptLine(scriptRef: string, debuggerConnectionId: int, lineNumber: int): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `GuidLineContentsChanged` | `GuidLineContentsChanged(guid: string, lineNumber: int, contents: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `GuidNameChanged` | `GuidNameChanged(guid: string, fullName: string)` | - | RobloxScriptSecurity | Unsafe | - |

### CSGDictionaryService

- Superclass: `FlyweightService`
- MemoryCategory: `Instances`
- Tags: `Service`
- Member count: 0


### CurveAnimation

- Superclass: `AnimationClip`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### CustomEvent

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `Deprecated`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetAttachedReceivers` | `GetAttachedReceivers(): Objects` | - | None | Unsafe | - |
| Function | `SetValue` | `SetValue(newValue: float): null` | - | None | Unsafe | - |
| Event | `ReceiverConnected` | `ReceiverConnected(receiver: Instance)` | - | None | Unsafe | - |
| Event | `ReceiverDisconnected` | `ReceiverDisconnected(receiver: Instance)` | - | None | Unsafe | - |

### CustomEventReceiver

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `Deprecated`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Source` | `Source: Instance` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `GetCurrentValue` | `GetCurrentValue(): float` | - | None | Unsafe | - |
| Event | `EventConnected` | `EventConnected(event: Instance)` | - | None | Unsafe | - |
| Event | `EventDisconnected` | `EventDisconnected(event: Instance)` | - | None | Unsafe | - |
| Event | `SourceValueChanged` | `SourceValueChanged(newValue: float)` | - | None | Unsafe | - |

### CustomSoundEffect

- Superclass: `SoundEffect`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 0


### CylinderHandleAdornment

- Superclass: `HandleAdornment`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Angle` | `Angle: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Height` | `Height: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `InnerRadius` | `InnerRadius: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Radius` | `Radius: float` | Data | Read=None; Write=None | ReadSafe | - |

### CylinderMesh

- Superclass: `BevelMesh`
- MemoryCategory: `PhysicsParts`
- Tags: `Deprecated`
- Member count: 0


### CylindricalConstraint

- Superclass: `SlidingBallConstraint`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 16

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AngularActuatorType` | `AngularActuatorType: ActuatorType` | Cylinder | Read=None; Write=None | ReadSafe | - |
| Property | `AngularLimitsEnabled` | `AngularLimitsEnabled: bool` | Cylinder | Read=None; Write=None | ReadSafe | - |
| Property | `AngularResponsiveness` | `AngularResponsiveness: float` | AngularServo | Read=None; Write=None | ReadSafe | - |
| Property | `AngularRestitution` | `AngularRestitution: float` | AngularLimits | Read=None; Write=None | ReadSafe | - |
| Property | `AngularSpeed` | `AngularSpeed: float` | AngularServo | Read=None; Write=None | ReadSafe | - |
| Property | `AngularVelocity` | `AngularVelocity: float` | AngularMotor | Read=None; Write=None | ReadSafe | - |
| Property | `CurrentAngle` | `CurrentAngle: float` | Derived | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `InclinationAngle` | `InclinationAngle: float` | Cylinder | Read=None; Write=None | ReadSafe | - |
| Property | `LowerAngle` | `LowerAngle: float` | AngularLimits | Read=None; Write=None | ReadSafe | - |
| Property | `MotorMaxAngularAcceleration` | `MotorMaxAngularAcceleration: float` | AngularMotor | Read=None; Write=None | ReadSafe | - |
| Property | `MotorMaxTorque` | `MotorMaxTorque: float` | AngularMotor | Read=None; Write=None | ReadSafe | - |
| Property | `RotationAxisVisible` | `RotationAxisVisible: bool` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `ServoMaxTorque` | `ServoMaxTorque: float` | AngularServo | Read=None; Write=None | ReadSafe | - |
| Property | `TargetAngle` | `TargetAngle: float` | AngularServo | Read=None; Write=None | ReadSafe | - |
| Property | `UpperAngle` | `UpperAngle: float` | AngularLimits | Read=None; Write=None | ReadSafe | - |
| Property | `WorldRotationAxis` | `WorldRotationAxis: Vector3` | Derived | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |

### DataModel

- Superclass: `ServiceProvider`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 60

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CreatorId` | `CreatorId: int64` | State | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `CreatorType` | `CreatorType: CreatorType` | State | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `GameId` | `GameId: int64` | State | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `GearGenreSetting` | `GearGenreSetting: GearGenreSetting` | State | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated, Deprecated |
| Property | `Genre` | `Genre: Genre` | State | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `IsSFFlagsLoaded` | `IsSFFlagsLoaded: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `JobId` | `JobId: string` | JobInfo | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `PlaceId` | `PlaceId: int64` | State | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `PlaceVersion` | `PlaceVersion: int` | State | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `PrivateServerId` | `PrivateServerId: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `PrivateServerOwnerId` | `PrivateServerOwnerId: int64` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `VIPServerId` | `VIPServerId: string` | Data | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated, Deprecated |
| Property | `VIPServerOwnerId` | `VIPServerOwnerId: int64` | Data | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated, Deprecated |
| Property | `Workspace` | `Workspace: Workspace` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `lighting` | `lighting: Instance` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated, Deprecated |
| Property | `workspace` | `workspace: Workspace` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated, Deprecated |
| Function | `BindToClose` | `BindToClose(function: Function): null` | - | None | Unsafe | - |
| Function | `DefineFastFlag` | `DefineFastFlag(name: string, defaultValue: bool): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `DefineFastInt` | `DefineFastInt(name: string, defaultValue: int): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `DefineFastString` | `DefineFastString(name: string, defaultValue: string): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetEngineFeature` | `GetEngineFeature(name: string): bool` | - | LocalUserSecurity | Unsafe | - |
| Function | `GetFastFlag` | `GetFastFlag(name: string): bool` | - | LocalUserSecurity | Unsafe | - |
| Function | `GetFastInt` | `GetFastInt(name: string): int` | - | LocalUserSecurity | Unsafe | - |
| Function | `GetFastString` | `GetFastString(name: string): string` | - | LocalUserSecurity | Unsafe | - |
| Function | `GetJobsInfo` | `GetJobsInfo(): Array` | - | PluginSecurity | Unsafe | - |
| Function | `GetMessage` | `GetMessage(): string` | - | None | Unsafe | Deprecated |
| Function | `GetObjects` | `GetObjects(url: Content): Objects` | - | PluginSecurity | Unsafe | - |
| Function | `GetObjectsAllOrNone` | `GetObjectsAllOrNone(url: Content, binaryFormatOnly: bool = false): Objects` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetObjectsList` | `GetObjectsList(urls: Array): Array` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetPlaySessionId` | `GetPlaySessionId(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetRemoteBuildMode` | `GetRemoteBuildMode(): bool` | - | None | Unsafe | Deprecated |
| Function | `IsContentLoaded` | `IsContentLoaded(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsGearTypeAllowed` | `IsGearTypeAllowed(gearType: GearType): bool` | - | None | Unsafe | Deprecated |
| Function | `IsLoaded` | `IsLoaded(): bool` | - | None | Unsafe | - |
| Function | `IsUniverseMetadataLoaded` | `IsUniverseMetadataLoaded(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Load` | `Load(url: Content): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `OpenScreenshotsFolder` | `OpenScreenshotsFolder(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `OpenVideosFolder` | `OpenVideosFolder(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ReportInGoogleAnalytics` | `ReportInGoogleAnalytics(category: string, action: string = custom, label: string = none, value: int = 0): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetFastFlagForTesting` | `SetFastFlagForTesting(name: string, newValue: bool): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetFastIntForTesting` | `SetFastIntForTesting(name: string, newValue: int): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetFastStringForTesting` | `SetFastStringForTesting(name: string, newValue: string): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetFlagVersion` | `SetFlagVersion(name: string, version: int): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetIsLoaded` | `SetIsLoaded(value: bool, placeSizeInBytes: int?): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetPlaceId` | `SetPlaceId(placeId: int64): null` | - | PluginSecurity | Unsafe | - |
| Function | `SetUniverseId` | `SetUniverseId(universeId: int64): null` | - | PluginSecurity | Unsafe | - |
| Function | `Shutdown` | `Shutdown(): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `GetObjectsAsync` | `GetObjectsAsync(url: Content): Objects` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `HttpGetAsync` | `HttpGetAsync(url: string, httpRequestType: HttpRequestType = Default): string` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `HttpPostAsync` | `HttpPostAsync(url: string, data: string, contentType: string = */*, httpRequestType: HttpRequestType = Default): string` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `InsertObjectsAndJoinIfLegacyAsync` | `InsertObjectsAndJoinIfLegacyAsync(url: Content): Objects` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `SavePlace` | `SavePlace(saveFilter: SaveFilter = SaveAll): bool` | - | None | Unsafe | Yields, Deprecated |
| Event | `AllowedGearTypeChanged` | `AllowedGearTypeChanged()` | - | None | Unsafe | Deprecated |
| Event | `GraphicsQualityChangeRequest` | `GraphicsQualityChangeRequest(betterQuality: bool)` | - | None | Unsafe | - |
| Event | `ItemChanged` | `ItemChanged(object: Instance, descriptor: string)` | - | None | Unsafe | Deprecated |
| Event | `Loaded` | `Loaded()` | - | None | Unsafe | - |
| Event | `ScreenshotReady` | `ScreenshotReady(path: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ScreenshotSavedToAlbum` | `ScreenshotSavedToAlbum(filename: string, success: bool, message: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `UniverseMetadataLoaded` | `UniverseMetadataLoaded()` | - | RobloxScriptSecurity | Unsafe | - |
| Callback | `OnClose` | `OnClose(): Tuple` | - | None | Unsafe | Deprecated |

### DataModelMesh

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotBrowsable`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Offset` | `Offset: Vector3` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Scale` | `Scale: Vector3` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `VertexColor` | `VertexColor: Vector3` | Data | Read=None; Write=None | ReadSafe | - |

### DataModelPatchService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetPatch` | `GetPatch(patchName: string): Instance` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RegisterPatch` | `RegisterPatch(patchName: string, behaviorName: string, localConfigPath: string, userId: int64): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `UpdatePatch` | `UpdatePatch(userId: int64, patchName: string, callbackFunction: Function): null` | - | RobloxScriptSecurity | Unsafe | - |

### DataModelSession

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CurrentDataModelType` | `CurrentDataModelType: StudioDataModelType` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `SessionId` | `SessionId: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Event | `CurrentDataModelTypeAboutToChange` | `CurrentDataModelTypeAboutToChange(dataModelType: StudioDataModelType)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `CurrentDataModelTypeChanged` | `CurrentDataModelTypeChanged()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `DataModelCreated` | `DataModelCreated(gameStateType: StudioDataModelType)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `DataModelWillBeDestroyed` | `DataModelWillBeDestroyed(gameStateType: StudioDataModelType)` | - | RobloxScriptSecurity | Unsafe | - |

### DataStore

- Superclass: `GlobalDataStore`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetVersionAsync` | `GetVersionAsync(key: string, version: string): Tuple` | - | None | Unsafe | Yields |
| Function | `ListKeysAsync` | `ListKeysAsync(prefix: string = , pageSize: int = 0, cursor: string = , excludeDeleted: bool = false): DataStoreKeyPages` | - | None | Unsafe | Yields |
| Function | `ListVersionsAsync` | `ListVersionsAsync(key: string, sortDirection: SortDirection = Ascending, minDate: int64 = 0, maxDate: int64 = 0, pageSize: int = 0): DataStoreVersionPages` | - | None | Unsafe | Yields |
| Function | `RemoveVersionAsync` | `RemoveVersionAsync(key: string, version: string): null` | - | None | Unsafe | Yields |

### DataStoreIncrementOptions

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotReplicated`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetMetadata` | `GetMetadata(): Dictionary` | - | None | Unsafe | - |
| Function | `SetMetadata` | `SetMetadata(attributes: Dictionary): null` | - | None | Unsafe | - |

### DataStoreInfo

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CreatedTime` | `CreatedTime: int64` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `DataStoreName` | `DataStoreName: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `UpdatedTime` | `UpdatedTime: int64` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |

### DataStoreKey

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `KeyName` | `KeyName: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |

### DataStoreKeyInfo

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CreatedTime` | `CreatedTime: int64` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `UpdatedTime` | `UpdatedTime: int64` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Version` | `Version: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `GetMetadata` | `GetMetadata(): Dictionary` | - | None | Unsafe | - |
| Function | `GetUserIds` | `GetUserIds(): Array` | - | None | Unsafe | - |

### DataStoreKeyPages

- Superclass: `Pages`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Cursor` | `Cursor: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |

### DataStoreListingPages

- Superclass: `Pages`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Cursor` | `Cursor: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |

### DataStoreObjectVersionInfo

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CreatedTime` | `CreatedTime: int64` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `IsDeleted` | `IsDeleted: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Version` | `Version: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |

### DataStoreOptions

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotReplicated`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AllScopes` | `AllScopes: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `SetExperimentalFeatures` | `SetExperimentalFeatures(experimentalFeatures: Dictionary): null` | - | None | Unsafe | - |

### DataStorePages

- Superclass: `Pages`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 0


### DataStoreService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AutomaticRetry` | `AutomaticRetry: bool` | Behavior | Read=LocalUserSecurity; Write=LocalUserSecurity | ReadSafe | NotReplicated |
| Property | `LegacyNamingScheme` | `LegacyNamingScheme: bool` | Behavior | Read=LocalUserSecurity; Write=LocalUserSecurity | ReadSafe | Hidden, Deprecated |
| Function | `GetDataStore` | `GetDataStore(name: string, scope: string = global, options: Instance = nil): GlobalDataStore` | - | None | Unsafe | - |
| Function | `GetGlobalDataStore` | `GetGlobalDataStore(): GlobalDataStore` | - | None | Unsafe | - |
| Function | `GetOrderedDataStore` | `GetOrderedDataStore(name: string, scope: string = global): OrderedDataStore` | - | None | Unsafe | - |
| Function | `GetRequestBudgetForRequestType` | `GetRequestBudgetForRequestType(requestType: DataStoreRequestType): int` | - | None | Unsafe | - |
| Function | `ListDataStoresAsync` | `ListDataStoresAsync(prefix: string = , pageSize: int = 0, cursor: string = ): DataStoreListingPages` | - | None | Unsafe | Yields |

### DataStoreSetOptions

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotReplicated`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetMetadata` | `GetMetadata(): Dictionary` | - | None | Unsafe | - |
| Function | `SetMetadata` | `SetMetadata(attributes: Dictionary): null` | - | None | Unsafe | - |

### DataStoreVersionPages

- Superclass: `Pages`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 0


### Debris

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `MaxItems` | `MaxItems: int` | Data | Read=None; Write=None | ReadSafe | Deprecated |
| Function | `AddItem` | `AddItem(item: Instance, lifetime: double = 10): null` | - | None | Unsafe | - |
| Function | `SetLegacyMaxItems` | `SetLegacyMaxItems(enabled: bool): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `addItem` | `addItem(item: Instance, lifetime: double = 10): null` | - | None | Unsafe | Deprecated |

### DebuggablePluginWatcher

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### DebuggerBreakpoint

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Condition` | `Condition: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ContinueExecution` | `ContinueExecution: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `IsEnabled` | `IsEnabled: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Line` | `Line: int` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `LogExpression` | `LogExpression: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `isContextDependentBreakpoint` | `isContextDependentBreakpoint: bool` | Data | Read=None; Write=None | ReadSafe | - |

### DebuggerConnection

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 27

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ErrorMessage` | `ErrorMessage: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `HasError` | `HasError: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Id` | `Id: int` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `IsPaused` | `IsPaused: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Function | `AddBreakpoint` | `AddBreakpoint(script: string, line: int, breakpoint: Breakpoint): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Close` | `Close(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `EvaluateWatch` | `EvaluateWatch(expression: string, frame: StackFrame, callback: Function): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetFrameById` | `GetFrameById(id: int): StackFrame` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetSource` | `GetSource(scriptRef: string, status: Function): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetThreadById` | `GetThreadById(id: int): ThreadState` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetThreads` | `GetThreads(callback: Function): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetVariableById` | `GetVariableById(id: int): DebuggerVariable` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Pause` | `Pause(thread: ThreadState, status: Function): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Populate` | `Populate(instance: Instance, callback: Function): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RemoveBreakpoint` | `RemoveBreakpoint(breakpoint: Breakpoint): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Resume` | `Resume(thread: ThreadState, status: Function): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetExceptionBreakMode` | `SetExceptionBreakMode(breakMode: DebuggerExceptionBreakMode, callback: Function): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetVariable` | `SetVariable(variable: DebuggerVariable, value: string, callback: Function): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Step` | `Step(thread: ThreadState, callback: Function): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `StepIn` | `StepIn(thread: ThreadState, callback: Function): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `StepOut` | `StepOut(thread: ThreadState, callback: Function): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `UpdateSelectedFrame` | `UpdateSelectedFrame(threadId: int, frameNumber: int): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `BreakpointAdded` | `BreakpointAdded(breakpoint: Breakpoint)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `BreakpointChanged` | `BreakpointChanged(breakpoint: Breakpoint)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `BreakpointRemoved` | `BreakpointRemoved(breakpoint: Breakpoint, reason: BreakpointRemoveReason)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `Paused` | `Paused(pausedState: PausedState, reason: DebuggerPauseReason)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `Resumed` | `Resumed(pausedState: PausedState)` | - | RobloxScriptSecurity | Unsafe | - |

### DebuggerConnectionManager

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Timeout` | `Timeout: double` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Function | `ConnectLocal` | `ConnectLocal(dataModel: DataModel): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ConnectRemote` | `ConnectRemote(host: string, port: int): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `FocusConnection` | `FocusConnection(connection: DebuggerConnection): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetConnectionById` | `GetConnectionById(id: int): DebuggerConnection` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ConnectionEnded` | `ConnectionEnded(connection: DebuggerConnection, reason: DebuggerEndReason)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ConnectionStarted` | `ConnectionStarted(connection: DebuggerConnection)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `FocusChanged` | `FocusChanged(connection: DebuggerConnection)` | - | RobloxScriptSecurity | Unsafe | - |

### DebuggerLuaResponse

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `IsError` | `IsError: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `IsSuccess` | `IsSuccess: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Message` | `Message: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `RequestId` | `RequestId: int` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Status` | `Status: DebuggerStatus` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Function | `GetArg` | `GetArg(): Variant` | - | RobloxScriptSecurity | Unsafe | - |

### DebuggerManager

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 10

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `DebuggingEnabled` | `DebuggingEnabled: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `AddDebugger` | `AddDebugger(script: Instance): Instance` | - | None | Unsafe | - |
| Function | `EnableDebugging` | `EnableDebugging(): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `GetDebuggers` | `GetDebuggers(): Objects` | - | None | Unsafe | - |
| Function | `Resume` | `Resume(): null` | - | None | Unsafe | - |
| Function | `StepIn` | `StepIn(): null` | - | None | Unsafe | Deprecated |
| Function | `StepOut` | `StepOut(): null` | - | None | Unsafe | Deprecated |
| Function | `StepOver` | `StepOver(): null` | - | None | Unsafe | Deprecated |
| Event | `DebuggerAdded` | `DebuggerAdded(debugger: Instance)` | - | None | Unsafe | - |
| Event | `DebuggerRemoved` | `DebuggerRemoved(debugger: Instance)` | - | None | Unsafe | - |

### DebuggerUIService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 13

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `EditBreakpoint` | `EditBreakpoint(metaBreakpointId: int): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `EditWatch` | `EditWatch(expression: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsConnectionForPlayDataModel` | `IsConnectionForPlayDataModel(debuggerConnectionId: int): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `OpenExceptionMessagePopup` | `OpenExceptionMessagePopup(exceptionMessage: string, pausedLine: int): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `OpenScriptAtLine` | `OpenScriptAtLine(guid: string, debuggerConnectionId: int, line: int, showErrorOnFail: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Pause` | `Pause(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RemoveScriptLineMarkers` | `RemoveScriptLineMarkers(debuggerConnectionId: int, allMarkers: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Resume` | `Resume(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetCurrentThreadId` | `SetCurrentThreadId(debuggerThreadId: int): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetScriptLineMarker` | `SetScriptLineMarker(guid: string, debuggerConnectionId: int, line: int, lineMarkerType: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetWatchExpressions` | `SetWatchExpressions(expressions: Array): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ExpressionAdded` | `ExpressionAdded(expression: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ExpressionsCleared` | `ExpressionsCleared()` | - | RobloxScriptSecurity | Unsafe | - |

### DebuggerVariable

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Name` | `Name: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Populated` | `Populated: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Type` | `Type: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Value` | `Value: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `VariableId` | `VariableId: int` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `VariablesCount` | `VariablesCount: int` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Function | `GetVariableByIndex` | `GetVariableByIndex(index: int): DebuggerVariable` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetVariableByName` | `GetVariableByName(name: string): DebuggerVariable` | - | RobloxScriptSecurity | Unsafe | - |

### DebuggerWatch

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Expression` | `Expression: string` | Data | Read=None; Write=None | ReadSafe | - |

### DebugSettings

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Settings, NotBrowsable`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `DataModel` | `DataModel: int` | Performance | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `InstanceCount` | `InstanceCount: int` | Performance | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `IsScriptStackTracingEnabled` | `IsScriptStackTracingEnabled: bool` | Errors | Read=None; Write=None | ReadSafe | - |
| Property | `JobCount` | `JobCount: int` | Performance | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `PlayerCount` | `PlayerCount: int` | Performance | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `ReportSoundWarnings` | `ReportSoundWarnings: bool` | Errors | Read=None; Write=None | ReadSafe | - |
| Property | `RobloxVersion` | `RobloxVersion: string` | Profile | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `TickCountPreciseOverride` | `TickCountPreciseOverride: TickCountSampleMethod` | Benchmarking | Read=None; Write=None | ReadSafe | - |

### Decal

- Superclass: `FaceInstance`
- MemoryCategory: `GraphicsTexture`
- Tags: `-`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Color3` | `Color3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `LocalTransparencyModifier` | `LocalTransparencyModifier: float` | Appearance | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `Shiny` | `Shiny: float` | Appearance | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Property | `Specular` | `Specular: float` | Appearance | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Property | `Texture` | `Texture: Content` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Transparency` | `Transparency: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `ZIndex` | `ZIndex: int` | Appearance | Read=None; Write=None | ReadSafe | - |

### DepthOfFieldEffect

- Superclass: `PostEffect`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `FarIntensity` | `FarIntensity: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `FocusDistance` | `FocusDistance: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `InFocusRadius` | `InFocusRadius: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `NearIntensity` | `NearIntensity: float` | State | Read=None; Write=None | ReadSafe | - |

### DeviceIdService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetDeviceId` | `GetDeviceId(): string` | - | RobloxScriptSecurity | Unsafe | - |

### Dialog

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 14

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `BehaviorType` | `BehaviorType: DialogBehaviorType` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ConversationDistance` | `ConversationDistance: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `GoodbyeChoiceActive` | `GoodbyeChoiceActive: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `GoodbyeDialog` | `GoodbyeDialog: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `InUse` | `InUse: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `InitialPrompt` | `InitialPrompt: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Purpose` | `Purpose: DialogPurpose` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Tone` | `Tone: DialogTone` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `TriggerDistance` | `TriggerDistance: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `TriggerOffset` | `TriggerOffset: Vector3` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `GetCurrentPlayers` | `GetCurrentPlayers(): Objects` | - | None | Unsafe | - |
| Function | `SetPlayerIsUsing` | `SetPlayerIsUsing(player: Instance, isUsing: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalDialogChoiceSelected` | `SignalDialogChoiceSelected(player: Instance, dialogChoice: Instance): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `DialogChoiceSelected` | `DialogChoiceSelected(player: Instance, dialogChoice: Instance)` | - | None | Unsafe | - |

### DialogChoice

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `GoodbyeChoiceActive` | `GoodbyeChoiceActive: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `GoodbyeDialog` | `GoodbyeDialog: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ResponseDialog` | `ResponseDialog: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `UserDialog` | `UserDialog: string` | Data | Read=None; Write=None | ReadSafe | - |

### DistortionSoundEffect

- Superclass: `SoundEffect`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Level` | `Level: float` | State | Read=None; Write=None | ReadSafe | - |

### DockWidgetPluginGui

- Superclass: `PluginGui`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `HostWidgetWasRestored` | `HostWidgetWasRestored: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `RequestRaise` | `RequestRaise(): null` | - | RobloxScriptSecurity | Unsafe | - |

### DoubleConstrainedValue

- Superclass: `ValueBase`
- MemoryCategory: `Instances`
- Tags: `Deprecated`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ConstrainedValue` | `ConstrainedValue: double` | Data | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `MaxValue` | `MaxValue: double` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `MinValue` | `MinValue: double` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Value` | `Value: double` | Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Event | `Changed` | `Changed(value: double)` | - | None | Unsafe | - |
| Event | `changed` | `changed(value: double)` | - | None | Unsafe | Deprecated |

### DraftsService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 15

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `DiscardEdits` | `DiscardEdits(scripts: Objects): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetDraftStatus` | `GetDraftStatus(script: Instance): DraftStatusCode` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetEditors` | `GetEditors(script: Instance): Objects` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RestoreScripts` | `RestoreScripts(scripts: Objects): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ShowDiffsAgainstBase` | `ShowDiffsAgainstBase(scripts: Objects): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ShowDiffsAgainstServer` | `ShowDiffsAgainstServer(scripts: Objects): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `CommitEdits` | `CommitEdits(scripts: Objects): null` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `GetDrafts` | `GetDrafts(): Objects` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `UpdateToLatestVersion` | `UpdateToLatestVersion(scripts: Objects): null` | - | RobloxScriptSecurity | Unsafe | Yields |
| Event | `CommitStatusChanged` | `CommitStatusChanged(script: Instance, status: DraftStatusCode)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `DraftAdded` | `DraftAdded(script: Instance)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `DraftRemoved` | `DraftRemoved(script: Instance)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `DraftStatusChanged` | `DraftStatusChanged(script: Instance)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `EditorsListChanged` | `EditorsListChanged(script: Instance)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `UpdateStatusChanged` | `UpdateStatusChanged(script: Instance, status: DraftStatusCode)` | - | RobloxScriptSecurity | Unsafe | - |

### DragDetector

- Superclass: `ClickDetector`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 32

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ActivatedCursorIcon` | `ActivatedCursorIcon: Content` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `ApplyAtCenterOfMass` | `ApplyAtCenterOfMass: bool` | Physics Response | Read=None; Write=None | ReadSafe | - |
| Property | `Axis` | `Axis: Vector3` | Drag Directions | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `DragFrame` | `DragFrame: CFrame` | Dragged Amount | Read=None; Write=None | ReadSafe | - |
| Property | `DragStyle` | `DragStyle: DragDetectorDragStyle` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `Enabled` | `Enabled: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `GamepadModeSwitchKeyCode` | `GamepadModeSwitchKeyCode: KeyCode` | Mode Switching | Read=None; Write=None | ReadSafe | - |
| Property | `KeyboardModeSwitchKeyCode` | `KeyboardModeSwitchKeyCode: KeyCode` | Mode Switching | Read=None; Write=None | ReadSafe | - |
| Property | `MaxDragAngle` | `MaxDragAngle: float` | Drag Limits | Read=None; Write=None | ReadSafe | - |
| Property | `MaxDragTranslation` | `MaxDragTranslation: Vector3` | Drag Limits | Read=None; Write=None | ReadSafe | - |
| Property | `MaxForce` | `MaxForce: float` | Physics Response | Read=None; Write=None | ReadSafe | - |
| Property | `MaxTorque` | `MaxTorque: float` | Physics Response | Read=None; Write=None | ReadSafe | - |
| Property | `MinDragAngle` | `MinDragAngle: float` | Drag Limits | Read=None; Write=None | ReadSafe | - |
| Property | `MinDragTranslation` | `MinDragTranslation: Vector3` | Drag Limits | Read=None; Write=None | ReadSafe | - |
| Property | `Orientation` | `Orientation: Vector3` | Drag Directions | Read=None; Write=None | ReadSafe | - |
| Property | `ReferenceInstance` | `ReferenceInstance: Instance` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ResponseStyle` | `ResponseStyle: DragDetectorResponseStyle` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `Responsiveness` | `Responsiveness: float` | Physics Response | Read=None; Write=None | ReadSafe | - |
| Property | `RunLocally` | `RunLocally: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `SecondaryAxis` | `SecondaryAxis: Vector3` | Drag Directions | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `TrackballRadialPullFactor` | `TrackballRadialPullFactor: float` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `TrackballRollFactor` | `TrackballRollFactor: float` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `VRSwitchKeyCode` | `VRSwitchKeyCode: KeyCode` | Mode Switching | Read=None; Write=None | ReadSafe | - |
| Property | `WorldAxis` | `WorldAxis: Vector3` | Drag Directions | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `WorldSecondaryAxis` | `WorldSecondaryAxis: Vector3` | Drag Directions | Read=None; Write=None | ReadSafe | NotReplicated |
| Function | `AddConstraintFunction` | `AddConstraintFunction(priority: int, function: Function): RBXScriptConnection` | - | None | Unsafe | - |
| Function | `GetReferenceFrame` | `GetReferenceFrame(): CFrame` | - | None | Unsafe | - |
| Function | `RestartDrag` | `RestartDrag(): null` | - | None | Unsafe | - |
| Function | `SetDragStyleFunction` | `SetDragStyleFunction(function: Function): null` | - | None | Unsafe | - |
| Event | `DragContinue` | `DragContinue(playerWhoDragged: Player, cursorRay: Ray, viewFrame: CFrame, vrInputFrame: OptionalCoordinateFrame, isModeSwitchKeyDown: bool)` | - | None | Unsafe | - |
| Event | `DragEnd` | `DragEnd(playerWhoDragged: Player)` | - | None | Unsafe | - |
| Event | `DragStart` | `DragStart(playerWhoDragged: Player, cursorRay: Ray, viewFrame: CFrame, hitFrame: CFrame, clickedPart: BasePart, vrInputFrame: OptionalCoordinateFrame, isModeSwitchKeyDown: bool)` | - | None | Unsafe | - |

### Dragger

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `AxisRotate` | `AxisRotate(axis: Axis = X): null` | - | None | Unsafe | - |
| Function | `MouseDown` | `MouseDown(mousePart: Instance, pointOnMousePart: Vector3, parts: Objects): null` | - | None | Unsafe | - |
| Function | `MouseMove` | `MouseMove(mouseRay: Ray): null` | - | None | Unsafe | - |
| Function | `MouseUp` | `MouseUp(): null` | - | None | Unsafe | - |

### DraggerService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 17

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AlignDraggedObjects` | `AlignDraggedObjects: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `AngleSnapEnabled` | `AngleSnapEnabled: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `AngleSnapIncrement` | `AngleSnapIncrement: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `AnimateHover` | `AnimateHover: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `CollisionsEnabled` | `CollisionsEnabled: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `DraggerCoordinateSpace` | `DraggerCoordinateSpace: DraggerCoordinateSpace` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `DraggerMovementMode` | `DraggerMovementMode: DraggerMovementMode` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `GeometrySnapColor` | `GeometrySnapColor: Color3` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `HoverAnimateFrequency` | `HoverAnimateFrequency: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `HoverLineThickness` | `HoverLineThickness: int` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `HoverThickness` | `HoverThickness: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `JointsEnabled` | `JointsEnabled: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `LinearSnapEnabled` | `LinearSnapEnabled: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `LinearSnapIncrement` | `LinearSnapIncrement: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `PivotSnapToGeometry` | `PivotSnapToGeometry: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | ReadOnly, NotReplicated |
| Property | `ShowHover` | `ShowHover: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `ShowPivotIndicator` | `ShowPivotIndicator: bool` | Data | Read=None; Write=None | ReadSafe | NotReplicated |

### DynamicImage

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Size` | `Size: Vector2` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `Clear` | `Clear(): null` | - | None | Unsafe | - |
| Function | `DrawCircle` | `DrawCircle(center: Vector2, radius: int, color: Color3, transparency: float): null` | - | None | Unsafe | - |
| Function | `ReadPixels` | `ReadPixels(position: Vector2, size: Vector2): Array` | - | None | Unsafe | CustomLuaState |
| Function | `Resize` | `Resize(newSize: Vector2): null` | - | None | Unsafe | - |
| Function | `Rotate` | `Rotate(degrees: float, resizeCanvas: bool = true): null` | - | None | Unsafe | - |
| Function | `WritePixels` | `WritePixels(position: Vector2, size: Vector2, pixels: Array): null` | - | None | Unsafe | CustomLuaState |

### DynamicMesh

- Superclass: `DataModelMesh`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 26

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `AddTriangle` | `AddTriangle(vertexId0: int, vertexId1: int, vertexId2: int): int` | - | None | Unsafe | - |
| Function | `AddVertex` | `AddVertex(p: Vector3): int` | - | None | Unsafe | - |
| Function | `FindClosestPointOnSurface` | `FindClosestPointOnSurface(point: Vector3): Tuple` | - | None | Unsafe | - |
| Function | `FindClosestVertex` | `FindClosestVertex(toThisPoint: Vector3): int` | - | None | Unsafe | - |
| Function | `FindVerticesWithinSphere` | `FindVerticesWithinSphere(center: Vector3, radius: float): Array` | - | None | Unsafe | - |
| Function | `GetAdjacentTriangles` | `GetAdjacentTriangles(triangleId: int): Array` | - | None | Unsafe | - |
| Function | `GetAdjacentVertices` | `GetAdjacentVertices(vertexId: int): Array` | - | None | Unsafe | - |
| Function | `GetPosition` | `GetPosition(vertexId: int): Vector3` | - | None | Unsafe | - |
| Function | `GetTriangleVertices` | `GetTriangleVertices(triangleId: int): Tuple` | - | None | Unsafe | - |
| Function | `GetTriangles` | `GetTriangles(): Array` | - | None | Unsafe | - |
| Function | `GetUV` | `GetUV(vertexId: int): Vector2` | - | None | Unsafe | - |
| Function | `GetVertexColor` | `GetVertexColor(vertexId: int): Color3` | - | None | Unsafe | - |
| Function | `GetVertexColorAlpha` | `GetVertexColorAlpha(vertexId: int): float` | - | None | Unsafe | - |
| Function | `GetVertexNormal` | `GetVertexNormal(vertexId: int): Vector3` | - | None | Unsafe | - |
| Function | `GetVertices` | `GetVertices(): Array` | - | None | Unsafe | - |
| Function | `InitializeFromMeshIdAsync` | `InitializeFromMeshIdAsync(meshId: Content): null` | - | None | Unsafe | - |
| Function | `InitializeFromMeshPartAsync` | `InitializeFromMeshPartAsync(meshPart: Instance): null` | - | None | Unsafe | - |
| Function | `Raycast` | `Raycast(origin: Vector3, direction: Vector3): Tuple` | - | None | Unsafe | - |
| Function | `RemoveTriangle` | `RemoveTriangle(triangleId: int): null` | - | None | Unsafe | - |
| Function | `RemoveVertex` | `RemoveVertex(vertexId: int): null` | - | None | Unsafe | - |
| Function | `SetPosition` | `SetPosition(vertexId: int, p: Vector3): null` | - | None | Unsafe | - |
| Function | `SetUV` | `SetUV(vertexId: int, uv: Vector2): null` | - | None | Unsafe | - |
| Function | `SetVertexColor` | `SetVertexColor(vertexId: int, color: Color3): null` | - | None | Unsafe | - |
| Function | `SetVertexColorAlpha` | `SetVertexColorAlpha(vertexId: int, alpha: float): null` | - | None | Unsafe | - |
| Function | `SetVertexNormal` | `SetVertexNormal(vertexId: int, vnormal: Vector3): null` | - | None | Unsafe | - |
| Function | `CreateMeshPartAsync` | `CreateMeshPartAsync(collisionFidelity: CollisionFidelity): MeshPart` | - | None | Unsafe | Yields |

### DynamicRotate

- Superclass: `JointInstance`
- MemoryCategory: `PhysicsParts`
- Tags: `NotCreatable`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `BaseAngle` | `BaseAngle: float` | Data | Read=None; Write=None | ReadSafe | - |

### EchoSoundEffect

- Superclass: `SoundEffect`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Delay` | `Delay: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `DryLevel` | `DryLevel: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Feedback` | `Feedback: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `WetLevel` | `WetLevel: float` | State | Read=None; Write=None | ReadSafe | - |

### EmotesPages

- Superclass: `InventoryPages`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 0


### EqualizerSoundEffect

- Superclass: `SoundEffect`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `HighGain` | `HighGain: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `LowGain` | `LowGain: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `MidGain` | `MidGain: float` | State | Read=None; Write=None | ReadSafe | - |

### EulerRotationCurve

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `RotationOrder` | `RotationOrder: RotationOrder` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `GetAnglesAtTime` | `GetAnglesAtTime(time: float): Array` | - | None | Unsafe | - |
| Function | `GetRotationAtTime` | `GetRotationAtTime(time: float): CFrame` | - | None | Unsafe | - |
| Function | `X` | `X(): FloatCurve` | - | None | Unsafe | - |
| Function | `Y` | `Y(): FloatCurve` | - | None | Unsafe | - |
| Function | `Z` | `Z(): FloatCurve` | - | None | Unsafe | - |

### EventIngestService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `SendEventDeferred` | `SendEventDeferred(target: string, eventContext: string, eventName: string, additionalArgs: Dictionary): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SendEventImmediately` | `SendEventImmediately(target: string, eventContext: string, eventName: string, additionalArgs: Dictionary): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetRBXEvent` | `SetRBXEvent(target: string, eventContext: string, eventName: string, additionalArgs: Dictionary): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetRBXEventStream` | `SetRBXEventStream(target: string, eventContext: string, eventName: string, additionalArgs: Dictionary): null` | - | RobloxScriptSecurity | Unsafe | - |

### ExperienceAuthService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `ScopeCheckUIComplete` | `ScopeCheckUIComplete(guid: string, scopes: Array, result: ScopeCheckResult, metadata: Dictionary): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `OpenAuthPrompt` | `OpenAuthPrompt(guid: string, scopes: Array, metadata: Dictionary)` | - | RobloxScriptSecurity | Unsafe | - |

### ExperienceInviteOptions

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotReplicated`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `InviteMessageId` | `InviteMessageId: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `InviteUser` | `InviteUser: int64` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `LaunchData` | `LaunchData: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `PromptMessage` | `PromptMessage: string` | Data | Read=None; Write=None | ReadSafe | - |

### Explosion

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `BlastPressure` | `BlastPressure: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `BlastRadius` | `BlastRadius: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `DestroyJointRadiusPercent` | `DestroyJointRadiusPercent: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ExplosionType` | `ExplosionType: ExplosionType` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Position` | `Position: Vector3` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `TimeScale` | `TimeScale: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Visible` | `Visible: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Event | `Hit` | `Hit(part: BasePart, distance: float)` | - | None | Unsafe | - |

### FaceAnimatorService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 11

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AudioAnimationEnabled` | `AudioAnimationEnabled: bool` | Control | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `FlipHeadOrientation` | `FlipHeadOrientation: bool` | Control | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `VideoAnimationEnabled` | `VideoAnimationEnabled: bool` | Control | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Function | `GetTrackerLodController` | `GetTrackerLodController(): TrackerLodController` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Init` | `Init(videoEnabled: bool, audioEnabled: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsStarted` | `IsStarted(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Start` | `Start(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Step` | `Step(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Stop` | `Stop(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `TrackerError` | `TrackerError(error: TrackerError)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `TrackerPrompt` | `TrackerPrompt(prompt: TrackerPromptEvent)` | - | RobloxScriptSecurity | Unsafe | - |

### FaceControls

- Superclass: `Instance`
- MemoryCategory: `Animation`
- Tags: `-`
- Member count: 50

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ChinRaiser` | `ChinRaiser: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `ChinRaiserUpperLip` | `ChinRaiserUpperLip: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `Corrugator` | `Corrugator: float` | Brows | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `EyesLookDown` | `EyesLookDown: float` | Eyes | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `EyesLookLeft` | `EyesLookLeft: float` | Eyes | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `EyesLookRight` | `EyesLookRight: float` | Eyes | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `EyesLookUp` | `EyesLookUp: float` | Eyes | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `FlatPucker` | `FlatPucker: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `Funneler` | `Funneler: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `JawDrop` | `JawDrop: float` | Jaw | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `JawLeft` | `JawLeft: float` | Jaw | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `JawRight` | `JawRight: float` | Jaw | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `LeftBrowLowerer` | `LeftBrowLowerer: float` | Brows | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `LeftCheekPuff` | `LeftCheekPuff: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `LeftCheekRaiser` | `LeftCheekRaiser: float` | Eyes | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `LeftDimpler` | `LeftDimpler: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `LeftEyeClosed` | `LeftEyeClosed: float` | Eyes | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `LeftEyeUpperLidRaiser` | `LeftEyeUpperLidRaiser: float` | Eyes | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `LeftInnerBrowRaiser` | `LeftInnerBrowRaiser: float` | Brows | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `LeftLipCornerDown` | `LeftLipCornerDown: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `LeftLipCornerPuller` | `LeftLipCornerPuller: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `LeftLipStretcher` | `LeftLipStretcher: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `LeftLowerLipDepressor` | `LeftLowerLipDepressor: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `LeftNoseWrinkler` | `LeftNoseWrinkler: float` | Brows | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `LeftOuterBrowRaiser` | `LeftOuterBrowRaiser: float` | Brows | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `LeftUpperLipRaiser` | `LeftUpperLipRaiser: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `LipPresser` | `LipPresser: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `LipsTogether` | `LipsTogether: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `LowerLipSuck` | `LowerLipSuck: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `MouthLeft` | `MouthLeft: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `MouthRight` | `MouthRight: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `Pucker` | `Pucker: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `RightBrowLowerer` | `RightBrowLowerer: float` | Brows | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `RightCheekPuff` | `RightCheekPuff: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `RightCheekRaiser` | `RightCheekRaiser: float` | Eyes | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `RightDimpler` | `RightDimpler: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `RightEyeClosed` | `RightEyeClosed: float` | Eyes | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `RightEyeUpperLidRaiser` | `RightEyeUpperLidRaiser: float` | Eyes | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `RightInnerBrowRaiser` | `RightInnerBrowRaiser: float` | Brows | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `RightLipCornerDown` | `RightLipCornerDown: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `RightLipCornerPuller` | `RightLipCornerPuller: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `RightLipStretcher` | `RightLipStretcher: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `RightLowerLipDepressor` | `RightLowerLipDepressor: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `RightNoseWrinkler` | `RightNoseWrinkler: float` | Brows | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `RightOuterBrowRaiser` | `RightOuterBrowRaiser: float` | Brows | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `RightUpperLipRaiser` | `RightUpperLipRaiser: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `TongueDown` | `TongueDown: float` | Tongue | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `TongueOut` | `TongueOut: float` | Tongue | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `TongueUp` | `TongueUp: float` | Tongue | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `UpperLipSuck` | `UpperLipSuck: float` | Mouth | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |

### FaceInstance

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotBrowsable`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Face` | `Face: NormalId` | Data | Read=None; Write=None | ReadSafe | - |

### FacialAnimationRecordingService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `BiometricDataConsent` | `BiometricDataConsent: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Function | `IsAgeRestricted` | `IsAgeRestricted(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `CheckOrRequestCameraPermission` | `CheckOrRequestCameraPermission(): string` | - | RobloxScriptSecurity | Unsafe | Yields |

### FacialAnimationStreamingServiceStats

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `Get` | `Get(label: string): int64` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetWithPlayerId` | `GetWithPlayerId(label: string, playerId: int64): int64` | - | RobloxScriptSecurity | Unsafe | - |

### FacialAnimationStreamingServiceV2

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ServiceState` | `ServiceState: int` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Function | `GetStats` | `GetStats(): FacialAnimationStreamingServiceStats` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsAudioEnabled` | `IsAudioEnabled(mask: int): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsPlaceEnabled` | `IsPlaceEnabled(mask: int): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsServerEnabled` | `IsServerEnabled(mask: int): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsVideoEnabled` | `IsVideoEnabled(mask: int): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ResolveStateForUser` | `ResolveStateForUser(userId: int64): int` | - | RobloxScriptSecurity | Unsafe | Yields |

### FacialAnimationStreamingSubsessionStats

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 0


### FacsImportData

- Superclass: `BaseImportData`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 0


### Feature

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `FaceId` | `FaceId: NormalId` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `InOut` | `InOut: InOut` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `LeftRight` | `LeftRight: LeftRight` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `TopBottom` | `TopBottom: TopBottom` | Data | Read=None; Write=None | ReadSafe | - |

### File

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Size` | `Size: int64` | Data | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Function | `GetBinaryContents` | `GetBinaryContents(): string` | - | PluginSecurity | Unsafe | - |
| Function | `GetTemporaryId` | `GetTemporaryId(): Content` | - | PluginSecurity | Unsafe | - |

### FileMesh

- Superclass: `DataModelMesh`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `MeshId` | `MeshId: Content` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `TextureId` | `TextureId: Content` | Data | Read=None; Write=None | ReadSafe | - |

### Fire

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Color` | `Color: Color3` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Enabled` | `Enabled: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Heat` | `Heat: float` | Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `SecondaryColor` | `SecondaryColor: Color3` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Size` | `Size: float` | Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `TimeScale` | `TimeScale: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `size` | `size: float` | Data | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Function | `FastForward` | `FastForward(numFrames: int): null` | - | RobloxScriptSecurity | Unsafe | - |

### Flag

- Superclass: `Tool`
- MemoryCategory: `PhysicsParts`
- Tags: `Deprecated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `TeamColor` | `TeamColor: BrickColor` | Data | Read=None; Write=None | ReadSafe | - |

### FlagStand

- Superclass: `Part`
- MemoryCategory: `PhysicsParts`
- Tags: `Deprecated`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `TeamColor` | `TeamColor: BrickColor` | Data | Read=None; Write=None | ReadSafe | - |
| Event | `FlagCaptured` | `FlagCaptured(player: Instance)` | - | None | Unsafe | - |

### FlagStandService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### FlangeSoundEffect

- Superclass: `SoundEffect`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Depth` | `Depth: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Mix` | `Mix: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Rate` | `Rate: float` | State | Read=None; Write=None | ReadSafe | - |

### FloatCurve

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Length` | `Length: int` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `GetKeyAtIndex` | `GetKeyAtIndex(index: int): FloatCurveKey` | - | None | Unsafe | - |
| Function | `GetKeyIndicesAtTime` | `GetKeyIndicesAtTime(time: float): Array` | - | None | Unsafe | - |
| Function | `GetKeys` | `GetKeys(): Array` | - | None | Unsafe | - |
| Function | `GetValueAtTime` | `GetValueAtTime(time: float): float?` | - | None | Unsafe | - |
| Function | `InsertKey` | `InsertKey(key: FloatCurveKey): Array` | - | None | Unsafe | - |
| Function | `RemoveKeyAtIndex` | `RemoveKeyAtIndex(startingIndex: int, count: int = 1): int` | - | None | Unsafe | - |
| Function | `SetKeys` | `SetKeys(keys: Array): int` | - | None | Unsafe | - |

### FloorWire

- Superclass: `GuiBase3d`
- MemoryCategory: `Instances`
- Tags: `Deprecated`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CycleOffset` | `CycleOffset: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `From` | `From: BasePart` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `StudsBetweenTextures` | `StudsBetweenTextures: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Texture` | `Texture: Content` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `TextureSize` | `TextureSize: Vector2` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `To` | `To: BasePart` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Velocity` | `Velocity: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `WireRadius` | `WireRadius: float` | Data | Read=None; Write=None | ReadSafe | - |

### FlyweightService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `Service`
- Member count: 0


### Folder

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### ForceField

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Visible` | `Visible: bool` | Data | Read=None; Write=None | ReadSafe | - |

### FormFactorPart

- Superclass: `BasePart`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `FormFactor` | `FormFactor: FormFactor` | Part | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Property | `formFactor` | `formFactor: FormFactor` | Part | Read=None; Write=None | ReadSafe | Hidden, NotReplicated, Deprecated |

### Frame

- Superclass: `GuiObject`
- MemoryCategory: `Gui`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Style` | `Style: FrameStyle` | Data | Read=None; Write=None | ReadSafe | - |

### FriendPages

- Superclass: `Pages`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 0


### FriendService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetPlatformFriends` | `GetPlatformFriends(): Array` | - | RobloxScriptSecurity | Unsafe | Yields |
| Event | `FriendsUpdated` | `FriendsUpdated(friendData: Array)` | - | RobloxScriptSecurity | Unsafe | - |

### FunctionalTest

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `Deprecated`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Description` | `Description: string` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `Error` | `Error(message: string = ): null` | - | None | Unsafe | - |
| Function | `Failed` | `Failed(message: string = ): null` | - | None | Unsafe | - |
| Function | `Pass` | `Pass(message: string = ): null` | - | None | Unsafe | - |
| Function | `Passed` | `Passed(message: string = ): null` | - | None | Unsafe | - |
| Function | `Warn` | `Warn(message: string = ): null` | - | None | Unsafe | - |

### GamepadService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `GamepadCursorEnabled` | `GamepadCursorEnabled: bool` | Data | Read=None; Write=RobloxScriptSecurity | ReadSafe | - |
| Function | `DisableGamepadCursor` | `DisableGamepadCursor(): null` | - | None | Unsafe | - |
| Function | `EnableGamepadCursor` | `EnableGamepadCursor(guiObject: Instance): null` | - | None | Unsafe | - |
| Function | `GetGamepadCursorPosition` | `GetGamepadCursorPosition(): Vector2` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetGamepadCursorPosition` | `SetGamepadCursorPosition(position: Vector2): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `GamepadThumbstick1Changed` | `GamepadThumbstick1Changed(event: Vector2)` | - | RobloxScriptSecurity | Unsafe | - |

### GamePassService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `PlayerHasPass` | `PlayerHasPass(player: Player, gamePassId: int64): bool` | - | None | Unsafe | Yields, Deprecated |

### GameSettings

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Settings, NotBrowsable`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `VideoCaptureEnabled` | `VideoCaptureEnabled: bool` | Video | Read=None; Write=None | ReadSafe | - |
| Property | `VideoRecording` | `VideoRecording: bool` | Video | Read=RobloxScriptSecurity; Write=RobloxSecurity | ReadSafe | NotReplicated |
| Event | `VideoRecordingChangeRequest` | `VideoRecordingChangeRequest(recording: bool)` | - | RobloxScriptSecurity | Unsafe | - |

### GenericSettings

- Superclass: `ServiceProvider`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 0


### Geometry

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### GeometryService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `CalculateConstraintsToPreserve` | `CalculateConstraintsToPreserve(source: Instance, destination: Objects, options: Variant): Dictionary` | - | None | Unsafe | - |
| Function | `IntersectAsync` | `IntersectAsync(part: Instance, parts: Objects, options: Variant): Objects` | - | None | Unsafe | Yields |
| Function | `SubtractAsync` | `SubtractAsync(part: Instance, parts: Objects, options: Variant): Objects` | - | None | Unsafe | Yields |
| Function | `UnionAsync` | `UnionAsync(part: Instance, parts: Objects, options: Variant): Objects` | - | None | Unsafe | Yields |

### GetTextBoundsParams

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotReplicated`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Font` | `Font: Font` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Size` | `Size: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Text` | `Text: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Width` | `Width: float` | Data | Read=None; Write=None | ReadSafe | - |

### GlobalDataStore

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `OnUpdate` | `OnUpdate(key: string, callback: Function): RBXScriptConnection` | - | None | Unsafe | Deprecated |
| Function | `GetAsync` | `GetAsync(key: string): Tuple` | - | None | Unsafe | Yields |
| Function | `IncrementAsync` | `IncrementAsync(key: string, delta: int = 1, userIds: Array = {}, options: DataStoreIncrementOptions = nil): Variant` | - | None | Unsafe | Yields |
| Function | `RemoveAsync` | `RemoveAsync(key: string): Tuple` | - | None | Unsafe | Yields |
| Function | `SetAsync` | `SetAsync(key: string, value: Variant, userIds: Array = {}, options: DataStoreSetOptions = nil): Variant` | - | None | Unsafe | Yields |
| Function | `UpdateAsync` | `UpdateAsync(key: string, transformFunction: Function): Tuple` | - | None | Unsafe | Yields |

### GlobalSettings

- Superclass: `GenericSettings`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotBrowsable`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetFFlag` | `GetFFlag(name: string): bool` | - | None | Unsafe | - |
| Function | `GetFVariable` | `GetFVariable(name: string): string` | - | None | Unsafe | - |

### Glue

- Superclass: `JointInstance`
- MemoryCategory: `PhysicsParts`
- Tags: `Deprecated`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `F0` | `F0: Vector3` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `F1` | `F1: Vector3` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `F2` | `F2: Vector3` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `F3` | `F3: Vector3` | Data | Read=None; Write=None | ReadSafe | - |

### GoogleAnalyticsConfiguration

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### GroundController

- Superclass: `ControllerBase`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 11

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AccelerationLean` | `AccelerationLean: float` | Balance | Read=None; Write=None | ReadSafe | - |
| Property | `AccelerationTime` | `AccelerationTime: float` | Movement | Read=None; Write=None | ReadSafe | - |
| Property | `BalanceMaxTorque` | `BalanceMaxTorque: float` | Balance | Read=None; Write=None | ReadSafe | - |
| Property | `BalanceSpeed` | `BalanceSpeed: float` | Balance | Read=None; Write=None | ReadSafe | - |
| Property | `DecelerationTime` | `DecelerationTime: float` | Movement | Read=None; Write=None | ReadSafe | - |
| Property | `Friction` | `Friction: float` | Movement | Read=None; Write=None | ReadSafe | - |
| Property | `FrictionWeight` | `FrictionWeight: float` | Movement | Read=None; Write=None | ReadSafe | - |
| Property | `GroundOffset` | `GroundOffset: float` | Movement | Read=None; Write=None | ReadSafe | - |
| Property | `StandForce` | `StandForce: float` | Movement | Read=None; Write=None | ReadSafe | - |
| Property | `StandSpeed` | `StandSpeed: float` | Movement | Read=None; Write=None | ReadSafe | - |
| Property | `TurnSpeedFactor` | `TurnSpeedFactor: float` | Movement | Read=None; Write=None | ReadSafe | - |

### GroupImportData

- Superclass: `BaseImportData`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Anchored` | `Anchored: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ImportAsModelAsset` | `ImportAsModelAsset: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `InsertInWorkspace` | `InsertInWorkspace: bool` | Data | Read=None; Write=None | ReadSafe | - |

### GroupService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetAlliesAsync` | `GetAlliesAsync(groupId: int64): StandardPages` | - | None | Unsafe | Yields |
| Function | `GetEnemiesAsync` | `GetEnemiesAsync(groupId: int64): StandardPages` | - | None | Unsafe | Yields |
| Function | `GetGroupInfoAsync` | `GetGroupInfoAsync(groupId: int64): Variant` | - | None | Unsafe | Yields |
| Function | `GetGroupsAsync` | `GetGroupsAsync(userId: int64): Array` | - | None | Unsafe | Yields |

### GuiBase

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 0


### GuiBase2d

- Superclass: `GuiBase`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotBrowsable`
- Member count: 16

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AbsolutePosition` | `AbsolutePosition: Vector2` | Data | Read=None; Write=None | Unsafe | ReadOnly, NotReplicated |
| Property | `AbsoluteRotation` | `AbsoluteRotation: float` | Data | Read=None; Write=None | Unsafe | ReadOnly, NotReplicated |
| Property | `AbsoluteSize` | `AbsoluteSize: Vector2` | Data | Read=None; Write=None | Unsafe | ReadOnly, NotReplicated |
| Property | `AutoLocalize` | `AutoLocalize: bool` | Localization | Read=None; Write=None | ReadSafe | - |
| Property | `ClippedRect` | `ClippedRect: Rect` | Debugging | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `IsNotOccluded` | `IsNotOccluded: bool` | Debugging | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Localize` | `Localize: bool` | Localization | Read=None; Write=None | ReadSafe | Hidden, NotReplicated, Deprecated |
| Property | `RawRect2D` | `RawRect2D: Rect` | Debugging | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `RootLocalizationTable` | `RootLocalizationTable: LocalizationTable` | Localization | Read=None; Write=None | ReadSafe | - |
| Property | `SelectionBehaviorDown` | `SelectionBehaviorDown: SelectionBehavior` | Selection | Read=None; Write=None | ReadSafe | - |
| Property | `SelectionBehaviorLeft` | `SelectionBehaviorLeft: SelectionBehavior` | Selection | Read=None; Write=None | ReadSafe | - |
| Property | `SelectionBehaviorRight` | `SelectionBehaviorRight: SelectionBehavior` | Selection | Read=None; Write=None | ReadSafe | - |
| Property | `SelectionBehaviorUp` | `SelectionBehaviorUp: SelectionBehavior` | Selection | Read=None; Write=None | ReadSafe | - |
| Property | `SelectionGroup` | `SelectionGroup: bool` | Selection | Read=None; Write=None | ReadSafe | - |
| Property | `TotalGroupScale` | `TotalGroupScale: float` | Debugging | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Event | `SelectionChanged` | `SelectionChanged(amISelected: bool, previousSelection: GuiObject, newSelection: GuiObject)` | - | None | Unsafe | - |

### GuiBase3d

- Superclass: `GuiBase`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Color` | `Color: BrickColor` | Appearance | Read=None; Write=None | ReadSafe | Hidden, NotReplicated, Deprecated |
| Property | `Color3` | `Color3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Transparency` | `Transparency: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Visible` | `Visible: bool` | Data | Read=None; Write=None | ReadSafe | - |

### GuiButton

- Superclass: `GuiObject`
- MemoryCategory: `Gui`
- Tags: `NotCreatable, NotBrowsable`
- Member count: 11

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AutoButtonColor` | `AutoButtonColor: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Modal` | `Modal: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Selected` | `Selected: bool` | Selection | Read=None; Write=None | ReadSafe | - |
| Property | `Style` | `Style: ButtonStyle` | Data | Read=None; Write=None | ReadSafe | - |
| Event | `Activated` | `Activated(inputObject: InputObject, clickCount: int)` | - | None | Unsafe | - |
| Event | `MouseButton1Click` | `MouseButton1Click()` | - | None | Unsafe | - |
| Event | `MouseButton1Down` | `MouseButton1Down(x: int, y: int)` | - | None | Unsafe | - |
| Event | `MouseButton1Up` | `MouseButton1Up(x: int, y: int)` | - | None | Unsafe | - |
| Event | `MouseButton2Click` | `MouseButton2Click()` | - | None | Unsafe | - |
| Event | `MouseButton2Down` | `MouseButton2Down(x: int, y: int)` | - | None | Unsafe | - |
| Event | `MouseButton2Up` | `MouseButton2Up(x: int, y: int)` | - | None | Unsafe | - |

### GuidRegistryService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### GuiLabel

- Superclass: `GuiObject`
- MemoryCategory: `Gui`
- Tags: `NotCreatable`
- Member count: 0


### GuiMain

- Superclass: `ScreenGui`
- MemoryCategory: `Instances`
- Tags: `Deprecated`
- Member count: 0


### GuiObject

- Superclass: `GuiBase2d`
- MemoryCategory: `Gui`
- Tags: `NotCreatable, NotBrowsable`
- Member count: 49

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Active` | `Active: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `AnchorPoint` | `AnchorPoint: Vector2` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `AutomaticSize` | `AutomaticSize: AutomaticSize` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `BackgroundColor` | `BackgroundColor: BrickColor` | Data | Read=None; Write=None | ReadSafe | Hidden, NotReplicated, Deprecated |
| Property | `BackgroundColor3` | `BackgroundColor3: Color3` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `BackgroundTransparency` | `BackgroundTransparency: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `BorderColor` | `BorderColor: BrickColor` | Data | Read=None; Write=None | ReadSafe | Hidden, NotReplicated, Deprecated |
| Property | `BorderColor3` | `BorderColor3: Color3` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `BorderMode` | `BorderMode: BorderMode` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `BorderSizePixel` | `BorderSizePixel: int` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ClipsDescendants` | `ClipsDescendants: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `Draggable` | `Draggable: bool` | Behavior | Read=None; Write=None | ReadSafe | Deprecated |
| Property | `GuiState` | `GuiState: GuiState` | State | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `LayoutOrder` | `LayoutOrder: int` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `NextSelectionDown` | `NextSelectionDown: GuiObject` | Selection | Read=None; Write=None | ReadSafe | - |
| Property | `NextSelectionLeft` | `NextSelectionLeft: GuiObject` | Selection | Read=None; Write=None | ReadSafe | - |
| Property | `NextSelectionRight` | `NextSelectionRight: GuiObject` | Selection | Read=None; Write=None | ReadSafe | - |
| Property | `NextSelectionUp` | `NextSelectionUp: GuiObject` | Selection | Read=None; Write=None | ReadSafe | - |
| Property | `Position` | `Position: UDim2` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Rotation` | `Rotation: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Selectable` | `Selectable: bool` | Selection | Read=None; Write=None | ReadSafe | - |
| Property | `SelectionImageObject` | `SelectionImageObject: GuiObject` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `SelectionOrder` | `SelectionOrder: int` | Selection | Read=None; Write=None | ReadSafe | - |
| Property | `Size` | `Size: UDim2` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `SizeConstraint` | `SizeConstraint: SizeConstraint` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Transparency` | `Transparency: float` | Data | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `Visible` | `Visible: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ZIndex` | `ZIndex: int` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `TweenPosition` | `TweenPosition(endPosition: UDim2, easingDirection: EasingDirection = Out, easingStyle: EasingStyle = Quad, time: float = 1, override: bool = false, callback: Function = nil): bool` | - | None | Unsafe | - |
| Function | `TweenSize` | `TweenSize(endSize: UDim2, easingDirection: EasingDirection = Out, easingStyle: EasingStyle = Quad, time: float = 1, override: bool = false, callback: Function = nil): bool` | - | None | Unsafe | - |
| Function | `TweenSizeAndPosition` | `TweenSizeAndPosition(endSize: UDim2, endPosition: UDim2, easingDirection: EasingDirection = Out, easingStyle: EasingStyle = Quad, time: float = 1, override: bool = false, callback: Function = nil): bool` | - | None | Unsafe | - |
| Event | `DragBegin` | `DragBegin(initialPosition: UDim2)` | - | None | Unsafe | Deprecated |
| Event | `DragStopped` | `DragStopped(x: int, y: int)` | - | None | Unsafe | Deprecated |
| Event | `InputBegan` | `InputBegan(input: InputObject)` | - | None | Unsafe | - |
| Event | `InputChanged` | `InputChanged(input: InputObject)` | - | None | Unsafe | - |
| Event | `InputEnded` | `InputEnded(input: InputObject)` | - | None | Unsafe | - |
| Event | `MouseEnter` | `MouseEnter(x: int, y: int)` | - | None | Unsafe | - |
| Event | `MouseLeave` | `MouseLeave(x: int, y: int)` | - | None | Unsafe | - |
| Event | `MouseMoved` | `MouseMoved(x: int, y: int)` | - | None | Unsafe | - |
| Event | `MouseWheelBackward` | `MouseWheelBackward(x: int, y: int)` | - | None | Unsafe | - |
| Event | `MouseWheelForward` | `MouseWheelForward(x: int, y: int)` | - | None | Unsafe | - |
| Event | `SelectionGained` | `SelectionGained()` | - | None | Unsafe | - |
| Event | `SelectionLost` | `SelectionLost()` | - | None | Unsafe | - |
| Event | `TouchLongPress` | `TouchLongPress(touchPositions: Array, state: UserInputState)` | - | None | Unsafe | - |
| Event | `TouchPan` | `TouchPan(touchPositions: Array, totalTranslation: Vector2, velocity: Vector2, state: UserInputState)` | - | None | Unsafe | - |
| Event | `TouchPinch` | `TouchPinch(touchPositions: Array, scale: float, velocity: float, state: UserInputState)` | - | None | Unsafe | - |
| Event | `TouchRotate` | `TouchRotate(touchPositions: Array, rotation: float, velocity: float, state: UserInputState)` | - | None | Unsafe | - |
| Event | `TouchSwipe` | `TouchSwipe(swipeDirection: SwipeDirection, numberOfTouches: int)` | - | None | Unsafe | - |
| Event | `TouchTap` | `TouchTap(touchPositions: Array)` | - | None | Unsafe | - |

### GuiService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 84

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AutoSelectGuiEnabled` | `AutoSelectGuiEnabled: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `CoreEffectFolder` | `CoreEffectFolder: Folder` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `CoreGuiFolder` | `CoreGuiFolder: Folder` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `CoreGuiNavigationEnabled` | `CoreGuiNavigationEnabled: bool` | Data | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `GuiNavigationEnabled` | `GuiNavigationEnabled: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `IsModalDialog` | `IsModalDialog: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated, Deprecated |
| Property | `IsWindows` | `IsWindows: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated, Deprecated |
| Property | `MenuIsOpen` | `MenuIsOpen: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `PreferredTransparency` | `PreferredTransparency: float` | Data | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `ReducedMotionEnabled` | `ReducedMotionEnabled: bool` | Data | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `SelectedCoreObject` | `SelectedCoreObject: GuiObject` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `SelectedObject` | `SelectedObject: GuiObject` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `TouchControlsEnabled` | `TouchControlsEnabled: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `AddCenterDialog` | `AddCenterDialog(dialog: Instance, centerDialogType: CenterDialogType, showFunction: Function, hideFunction: Function): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `AddKey` | `AddKey(key: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `AddSelectionParent` | `AddSelectionParent(selectionName: string, selectionParent: Instance): null` | - | None | Unsafe | - |
| Function | `AddSelectionTuple` | `AddSelectionTuple(selectionName: string, selections: Tuple): null` | - | None | Unsafe | - |
| Function | `AddSpecialKey` | `AddSpecialKey(key: SpecialKey): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `BroadcastNotification` | `BroadcastNotification(data: string, notificationType: int): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ClearError` | `ClearError(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `CloseInspectMenu` | `CloseInspectMenu(): null` | - | None | Unsafe | - |
| Function | `CloseStatsBasedOnInputString` | `CloseStatsBasedOnInputString(input: string): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ForceTenFootInterface` | `ForceTenFootInterface(isForced: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetBrickCount` | `GetBrickCount(): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetClosestDialogToPosition` | `GetClosestDialogToPosition(position: Vector3): Instance` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetEmotesMenuOpen` | `GetEmotesMenuOpen(): bool` | - | None | Unsafe | - |
| Function | `GetErrorCode` | `GetErrorCode(): ConnectionError` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetErrorMessage` | `GetErrorMessage(): string` | - | RobloxScriptSecurity | Unsafe | Deprecated |
| Function | `GetErrorType` | `GetErrorType(): ConnectionError` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetGameplayPausedNotificationEnabled` | `GetGameplayPausedNotificationEnabled(): bool` | - | None | Unsafe | - |
| Function | `GetGuiInset` | `GetGuiInset(): Tuple` | - | None | Unsafe | - |
| Function | `GetGuiIsVisible` | `GetGuiIsVisible(guiType: GuiType): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetInspectMenuEnabled` | `GetInspectMenuEnabled(): bool` | - | None | Unsafe | - |
| Function | `GetNotificationTypeList` | `GetNotificationTypeList(): Dictionary` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetResolutionScale` | `GetResolutionScale(): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetSafeZoneOffsets` | `GetSafeZoneOffsets(): Dictionary` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetUiMessage` | `GetUiMessage(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `InspectPlayerFromHumanoidDescription` | `InspectPlayerFromHumanoidDescription(humanoidDescription: Instance, name: string): null` | - | None | Unsafe | - |
| Function | `InspectPlayerFromUserId` | `InspectPlayerFromUserId(userId: int64): null` | - | None | Unsafe | - |
| Function | `InspectPlayerFromUserIdWithCtx` | `InspectPlayerFromUserIdWithCtx(userId: int64, ctx: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsMemoryTrackerEnabled` | `IsMemoryTrackerEnabled(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsTenFootInterface` | `IsTenFootInterface(): bool` | - | None | Unsafe | - |
| Function | `OpenBrowserWindow` | `OpenBrowserWindow(url: string): null` | - | RobloxScriptSecurity | Unsafe | Deprecated |
| Function | `OpenNativeOverlay` | `OpenNativeOverlay(title: string, url: string): null` | - | RobloxScriptSecurity | Unsafe | Deprecated |
| Function | `RemoveCenterDialog` | `RemoveCenterDialog(dialog: Instance): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RemoveKey` | `RemoveKey(key: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RemoveSelectionGroup` | `RemoveSelectionGroup(selectionName: string): null` | - | None | Unsafe | - |
| Function | `RemoveSpecialKey` | `RemoveSpecialKey(key: SpecialKey): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Select` | `Select(selectionParent: Instance): null` | - | None | Unsafe | - |
| Function | `SetEmotesMenuOpen` | `SetEmotesMenuOpen(isOpen: bool): null` | - | None | Unsafe | - |
| Function | `SetGameplayPausedNotificationEnabled` | `SetGameplayPausedNotificationEnabled(enabled: bool): null` | - | None | Unsafe | - |
| Function | `SetGlobalGuiInset` | `SetGlobalGuiInset(x1: int, y1: int, x2: int, y2: int): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetHardwareSafeAreaInsets` | `SetHardwareSafeAreaInsets(left: float, top: float, right: float, bottom: float): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetInspectMenuEnabled` | `SetInspectMenuEnabled(enabled: bool): null` | - | None | Unsafe | - |
| Function | `SetMenuIsOpen` | `SetMenuIsOpen(open: bool, menuName: string = default): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetPurchasePromptIsShown` | `SetPurchasePromptIsShown(isShown: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetSafeZoneOffsets` | `SetSafeZoneOffsets(top: float, bottom: float, left: float, right: float): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetUiMessage` | `SetUiMessage(msgType: UiMessageType, uiMessage: string = errorCode): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `ShowStatsBasedOnInputString` | `ShowStatsBasedOnInputString(input: string): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ToggleFullscreen` | `ToggleFullscreen(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ToggleGuiIsVisibleForCaptures` | `ToggleGuiIsVisibleForCaptures(guiType: GuiType): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ToggleGuiIsVisibleIfAllowed` | `ToggleGuiIsVisibleIfAllowed(guiType: GuiType): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetScreenResolution` | `GetScreenResolution(): Vector2` | - | RobloxScriptSecurity | Unsafe | Yields |
| Event | `BrowserWindowClosed` | `BrowserWindowClosed()` | - | RobloxScriptSecurity | Unsafe | Deprecated |
| Event | `CloseInspectMenuRequest` | `CloseInspectMenuRequest()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `CoreGuiRenderOverflowed` | `CoreGuiRenderOverflowed()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `EmotesMenuOpenChanged` | `EmotesMenuOpenChanged(isOpen: bool)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ErrorMessageChanged` | `ErrorMessageChanged(newErrorMessage: string)` | - | RobloxScriptSecurity | Unsafe | Deprecated |
| Event | `GuiVisibilityChangedSignal` | `GuiVisibilityChangedSignal(guiType: GuiType, visible: bool)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `InspectMenuEnabledChangedSignal` | `InspectMenuEnabledChangedSignal(enabled: bool)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `InspectPlayerFromHumanoidDescriptionRequest` | `InspectPlayerFromHumanoidDescriptionRequest(humanoidDescription: Instance, name: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `InspectPlayerFromUserIdWithCtxRequest` | `InspectPlayerFromUserIdWithCtxRequest(userId: int64, ctx: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `KeyPressed` | `KeyPressed(key: string, modifiers: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `MenuClosed` | `MenuClosed()` | - | None | Unsafe | - |
| Event | `MenuOpened` | `MenuOpened()` | - | None | Unsafe | - |
| Event | `NativeClose` | `NativeClose()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `NetworkPausedEnabledChanged` | `NetworkPausedEnabledChanged(enabled: bool)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `Open9SliceEditor` | `Open9SliceEditor(selectedImageObject: Instance)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `PurchasePromptShown` | `PurchasePromptShown()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `SafeZoneOffsetsChanged` | `SafeZoneOffsetsChanged()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ShowLeaveConfirmation` | `ShowLeaveConfirmation()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `SpecialKeyPressed` | `SpecialKeyPressed(key: SpecialKey, modifiers: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `UiMessageChanged` | `UiMessageChanged(msgType: UiMessageType, newUiMessage: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Callback | `SendCoreUiNotification` | `SendCoreUiNotification(title: string, text: string): null` | - | RobloxScriptSecurity | Unsafe | - |

### HandleAdornment

- Superclass: `PVAdornment`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 9

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AdornCullingMode` | `AdornCullingMode: AdornCullingMode` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `AlwaysOnTop` | `AlwaysOnTop: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `CFrame` | `CFrame: CFrame` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `SizeRelativeOffset` | `SizeRelativeOffset: Vector3` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ZIndex` | `ZIndex: int` | Data | Read=None; Write=None | ReadSafe | - |
| Event | `MouseButton1Down` | `MouseButton1Down()` | - | None | Unsafe | - |
| Event | `MouseButton1Up` | `MouseButton1Up()` | - | None | Unsafe | - |
| Event | `MouseEnter` | `MouseEnter()` | - | None | Unsafe | - |
| Event | `MouseLeave` | `MouseLeave()` | - | None | Unsafe | - |

### Handles

- Superclass: `HandlesBase`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Faces` | `Faces: Faces` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Style` | `Style: HandlesStyle` | Appearance | Read=None; Write=None | ReadSafe | - |
| Event | `MouseButton1Down` | `MouseButton1Down(face: NormalId)` | - | None | Unsafe | - |
| Event | `MouseButton1Up` | `MouseButton1Up(face: NormalId)` | - | None | Unsafe | - |
| Event | `MouseDrag` | `MouseDrag(face: NormalId, distance: float)` | - | None | Unsafe | - |
| Event | `MouseEnter` | `MouseEnter(face: NormalId)` | - | None | Unsafe | - |
| Event | `MouseLeave` | `MouseLeave(face: NormalId)` | - | None | Unsafe | - |

### HandlesBase

- Superclass: `PartAdornment`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 0


### HapticService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetMotor` | `GetMotor(inputType: UserInputType, vibrationMotor: VibrationMotor): Tuple` | - | None | Unsafe | - |
| Function | `IsMotorSupported` | `IsMotorSupported(inputType: UserInputType, vibrationMotor: VibrationMotor): bool` | - | None | Unsafe | - |
| Function | `IsVibrationSupported` | `IsVibrationSupported(inputType: UserInputType): bool` | - | None | Unsafe | - |
| Function | `SetMotor` | `SetMotor(inputType: UserInputType, vibrationMotor: VibrationMotor, vibrationValues: Tuple): null` | - | None | Unsafe | - |

### Hat

- Superclass: `Accoutrement`
- MemoryCategory: `Instances`
- Tags: `Deprecated`
- Member count: 0


### HeightmapImporterService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `Service, NotReplicated`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `CancelImportHeightmap` | `CancelImportHeightmap(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsValidColormap` | `IsValidColormap(colormapAssetId: Content): Tuple` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsValidHeightmap` | `IsValidHeightmap(heightmapAssetId: Content): Tuple` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetImportHeightmapPaused` | `SetImportHeightmapPaused(paused: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetHeightmapPreviewAsync` | `GetHeightmapPreviewAsync(heightmapAssetId: Content): Tuple` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `ImportHeightmap` | `ImportHeightmap(region: Region3, heightmapAssetId: Content, colormapAssetId: Content, defaultMaterial: Material): null` | - | RobloxScriptSecurity | Unsafe | Yields |
| Event | `ColormapHasUnknownPixels` | `ColormapHasUnknownPixels()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ProgressUpdate` | `ProgressUpdate(progressRatio: float, operation: string)` | - | RobloxScriptSecurity | Unsafe | - |

### HiddenSurfaceRemovalAsset

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### Highlight

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 9

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Adornee` | `Adornee: Instance` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `DepthMode` | `DepthMode: HighlightDepthMode` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Enabled` | `Enabled: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `FillColor` | `FillColor: Color3` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `FillTransparency` | `FillTransparency: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `LineThickness` | `LineThickness: int` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `OutlineColor` | `OutlineColor: Color3` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `OutlineTransparency` | `OutlineTransparency: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ReservedId` | `ReservedId: ReservedHighlightId` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |

### HingeConstraint

- Superclass: `Constraint`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 14

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ActuatorType` | `ActuatorType: ActuatorType` | Hinge | Read=None; Write=None | ReadSafe | - |
| Property | `AngularResponsiveness` | `AngularResponsiveness: float` | Servo | Read=None; Write=None | ReadSafe | - |
| Property | `AngularSpeed` | `AngularSpeed: float` | Servo | Read=None; Write=None | ReadSafe | - |
| Property | `AngularVelocity` | `AngularVelocity: float` | Motor | Read=None; Write=None | ReadSafe | - |
| Property | `CurrentAngle` | `CurrentAngle: float` | Derived | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `LimitsEnabled` | `LimitsEnabled: bool` | Hinge | Read=None; Write=None | ReadSafe | - |
| Property | `LowerAngle` | `LowerAngle: float` | Limits | Read=None; Write=None | ReadSafe | - |
| Property | `MotorMaxAcceleration` | `MotorMaxAcceleration: float` | Motor | Read=None; Write=None | ReadSafe | - |
| Property | `MotorMaxTorque` | `MotorMaxTorque: float` | Motor | Read=None; Write=None | ReadSafe | - |
| Property | `Radius` | `Radius: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Restitution` | `Restitution: float` | Limits | Read=None; Write=None | ReadSafe | - |
| Property | `ServoMaxTorque` | `ServoMaxTorque: float` | Servo | Read=None; Write=None | ReadSafe | - |
| Property | `TargetAngle` | `TargetAngle: float` | Servo | Read=None; Write=None | ReadSafe | - |
| Property | `UpperAngle` | `UpperAngle: float` | Limits | Read=None; Write=None | ReadSafe | - |

### Hint

- Superclass: `Message`
- MemoryCategory: `Instances`
- Tags: `Deprecated`
- Member count: 0


### Hole

- Superclass: `Feature`
- MemoryCategory: `Instances`
- Tags: `Deprecated`
- Member count: 0


### Hopper

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, Deprecated`
- Member count: 0


### HopperBin

- Superclass: `BackpackItem`
- MemoryCategory: `PhysicsParts`
- Tags: `Deprecated`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Active` | `Active: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `BinType` | `BinType: BinType` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `Disable` | `Disable(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ToggleSelect` | `ToggleSelect(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `Deselected` | `Deselected()` | - | None | Unsafe | - |
| Event | `Selected` | `Selected(mouse: Instance)` | - | None | Unsafe | - |

### HSRDataContentProvider

- Superclass: `CacheableContentProvider`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### HttpRbxApiService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetDocumentationUrl` | `GetDocumentationUrl(partialUrl: string): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetAsync` | `GetAsync(apiUrlPath: string, priority: ThrottlingPriority = Default, httpRequestType: HttpRequestType = Default): string` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `GetAsyncFullUrl` | `GetAsyncFullUrl(apiUrl: string, priority: ThrottlingPriority = Default, httpRequestType: HttpRequestType = Default): string` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `PostAsync` | `PostAsync(apiUrlPath: string, data: string, priority: ThrottlingPriority = Default, content_type: HttpContentType = ApplicationJson, httpRequestType: HttpRequestType = Default): string` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `PostAsyncFullUrl` | `PostAsyncFullUrl(apiUrl: string, data: string, priority: ThrottlingPriority = Default, content_type: HttpContentType = ApplicationJson, httpRequestType: HttpRequestType = Default): string` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `RequestAsync` | `RequestAsync(requestOptions: Dictionary, priority: ThrottlingPriority = Default, content_type: HttpContentType = ApplicationJson, httpRequestType: HttpRequestType = Default): string` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `RequestLimitedAsync` | `RequestLimitedAsync(requestOptions: Dictionary, priority: ThrottlingPriority = Default, content_type: HttpContentType = ApplicationJson, httpRequestType: HttpRequestType = Default): string` | - | None | Unsafe | Yields |

### HttpRequest

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `Cancel` | `Cancel(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Start` | `Start(callback: Function): null` | - | RobloxScriptSecurity | Unsafe | - |

### HttpService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 12

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `HttpEnabled` | `HttpEnabled: bool` | Data | Read=LocalUserSecurity; Write=LocalUserSecurity | ReadSafe | - |
| Function | `GenerateGUID` | `GenerateGUID(wrapInCurlyBraces: bool = true): string` | - | None | Safe | - |
| Function | `GetHttpEnabled` | `GetHttpEnabled(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetUserAgent` | `GetUserAgent(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `JSONDecode` | `JSONDecode(input: string): Variant` | - | None | Safe | CustomLuaState |
| Function | `JSONEncode` | `JSONEncode(input: Variant): string` | - | None | Safe | CustomLuaState |
| Function | `RequestInternal` | `RequestInternal(options: Dictionary): Instance` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetHttpEnabled` | `SetHttpEnabled(enabled: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `UrlEncode` | `UrlEncode(input: string): string` | - | None | Safe | - |
| Function | `GetAsync` | `GetAsync(url: string, nocache: bool = false, headers: Variant): string` | - | None | Unsafe | Yields |
| Function | `PostAsync` | `PostAsync(url: string, data: string, content_type: HttpContentType = ApplicationJson, compress: bool = false, headers: Variant): string` | - | None | Unsafe | Yields |
| Function | `RequestAsync` | `RequestAsync(requestOptions: Dictionary): Dictionary` | - | None | Unsafe | Yields |

### Humanoid

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 100

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AutoJumpEnabled` | `AutoJumpEnabled: bool` | Jump Settings | Read=None; Write=None | ReadSafe | - |
| Property | `AutoRotate` | `AutoRotate: bool` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `AutomaticScalingEnabled` | `AutomaticScalingEnabled: bool` | Game | Read=None; Write=None | ReadSafe | - |
| Property | `BreakJointsOnDeath` | `BreakJointsOnDeath: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `CameraOffset` | `CameraOffset: Vector3` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `CollisionType` | `CollisionType: HumanoidCollisionType` | Behavior | Read=None; Write=PluginSecurity | ReadSafe | Deprecated |
| Property | `DisplayDistanceType` | `DisplayDistanceType: HumanoidDisplayDistanceType` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `DisplayName` | `DisplayName: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `EvaluateStateMachine` | `EvaluateStateMachine: bool` | Behavior | Read=None; Write=None | ReadSafe | NotBrowsable |
| Property | `FloorMaterial` | `FloorMaterial: Material` | Control | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Health` | `Health: float` | Game | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `HealthDisplayDistance` | `HealthDisplayDistance: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `HealthDisplayType` | `HealthDisplayType: HumanoidHealthDisplayType` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `HipHeight` | `HipHeight: float` | Game | Read=None; Write=None | ReadSafe | - |
| Property | `InternalDisplayName` | `InternalDisplayName: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `Jump` | `Jump: bool` | Control | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `JumpHeight` | `JumpHeight: float` | Jump Settings | Read=None; Write=None | ReadSafe | - |
| Property | `JumpPower` | `JumpPower: float` | Jump Settings | Read=None; Write=None | ReadSafe | - |
| Property | `LeftLeg` | `LeftLeg: BasePart` | Data | Read=None; Write=None | ReadSafe | Hidden, NotReplicated, Deprecated |
| Property | `MaxHealth` | `MaxHealth: float` | Game | Read=None; Write=None | ReadSafe | - |
| Property | `MaxSlopeAngle` | `MaxSlopeAngle: float` | Game | Read=None; Write=None | ReadSafe | - |
| Property | `MoveDirection` | `MoveDirection: Vector3` | Control | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `NameDisplayDistance` | `NameDisplayDistance: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `NameOcclusion` | `NameOcclusion: NameOcclusion` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `PlatformStand` | `PlatformStand: bool` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `RequiresNeck` | `RequiresNeck: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `RigType` | `RigType: HumanoidRigType` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `RightLeg` | `RightLeg: BasePart` | Data | Read=None; Write=None | ReadSafe | Hidden, NotReplicated, Deprecated |
| Property | `RootPart` | `RootPart: BasePart` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `SeatPart` | `SeatPart: BasePart` | Control | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Sit` | `Sit: bool` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `TargetPoint` | `TargetPoint: Vector3` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `Torso` | `Torso: BasePart` | Data | Read=None; Write=None | ReadSafe | Hidden, NotReplicated, Deprecated |
| Property | `UseJumpPower` | `UseJumpPower: bool` | Jump Settings | Read=None; Write=None | ReadSafe | - |
| Property | `WalkSpeed` | `WalkSpeed: float` | Game | Read=None; Write=None | ReadSafe | - |
| Property | `WalkToPart` | `WalkToPart: BasePart` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `WalkToPoint` | `WalkToPoint: Vector3` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `maxHealth` | `maxHealth: float` | Game | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Function | `AddAccessory` | `AddAccessory(accessory: Instance): null` | - | None | Unsafe | - |
| Function | `AddCustomStatus` | `AddCustomStatus(status: string): bool` | - | None | Unsafe | Deprecated |
| Function | `AddStatus` | `AddStatus(status: Status = Poison): bool` | - | None | Unsafe | Deprecated |
| Function | `ApplyDescriptionBlocking` | `ApplyDescriptionBlocking(humanoidDescription: HumanoidDescription): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `BuildRigFromAttachments` | `BuildRigFromAttachments(): null` | - | None | Unsafe | - |
| Function | `CacheDefaults` | `CacheDefaults(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ChangeState` | `ChangeState(state: HumanoidStateType = None): null` | - | None | Unsafe | - |
| Function | `EquipTool` | `EquipTool(tool: Instance): null` | - | None | Unsafe | - |
| Function | `GetAccessories` | `GetAccessories(): Array` | - | None | Unsafe | - |
| Function | `GetAccessoryHandleScale` | `GetAccessoryHandleScale(instance: Instance, partType: BodyPartR15): Vector3` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetAppliedDescription` | `GetAppliedDescription(): HumanoidDescription` | - | None | Unsafe | - |
| Function | `GetBodyPartR15` | `GetBodyPartR15(part: Instance): BodyPartR15` | - | None | Unsafe | - |
| Function | `GetLimb` | `GetLimb(part: Instance): Limb` | - | None | Unsafe | - |
| Function | `GetMoveVelocity` | `GetMoveVelocity(): Vector3` | - | None | Unsafe | NotBrowsable |
| Function | `GetPlayingAnimationTracks` | `GetPlayingAnimationTracks(): Array` | - | None | Unsafe | Deprecated |
| Function | `GetState` | `GetState(): HumanoidStateType` | - | None | Safe | - |
| Function | `GetStateEnabled` | `GetStateEnabled(state: HumanoidStateType): bool` | - | None | Safe | - |
| Function | `GetStatuses` | `GetStatuses(): Array` | - | None | Unsafe | Deprecated |
| Function | `HasCustomStatus` | `HasCustomStatus(status: string): bool` | - | None | Unsafe | Deprecated |
| Function | `HasStatus` | `HasStatus(status: Status = Poison): bool` | - | None | Unsafe | Deprecated |
| Function | `LoadAnimation` | `LoadAnimation(animation: Animation): AnimationTrack` | - | None | Unsafe | Deprecated |
| Function | `Move` | `Move(moveDirection: Vector3, relativeToCamera: bool = false): null` | - | None | Unsafe | - |
| Function | `MoveTo` | `MoveTo(location: Vector3, part: Instance = nil): null` | - | None | Unsafe | - |
| Function | `RemoveAccessories` | `RemoveAccessories(): null` | - | None | Unsafe | - |
| Function | `RemoveCustomStatus` | `RemoveCustomStatus(status: string): bool` | - | None | Unsafe | Deprecated |
| Function | `RemoveStatus` | `RemoveStatus(status: Status = Poison): bool` | - | None | Unsafe | Deprecated |
| Function | `ReplaceBodyPartR15` | `ReplaceBodyPartR15(bodyPart: BodyPartR15, part: BasePart): bool` | - | None | Unsafe | - |
| Function | `SetClickToWalkEnabled` | `SetClickToWalkEnabled(enabled: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetStateEnabled` | `SetStateEnabled(state: HumanoidStateType, enabled: bool): null` | - | None | Unsafe | - |
| Function | `TakeDamage` | `TakeDamage(amount: float): null` | - | None | Unsafe | - |
| Function | `UnequipTools` | `UnequipTools(): null` | - | None | Unsafe | - |
| Function | `loadAnimation` | `loadAnimation(animation: Animation): AnimationTrack` | - | None | Unsafe | Deprecated |
| Function | `takeDamage` | `takeDamage(amount: float): null` | - | None | Unsafe | Deprecated |
| Function | `ApplyDescription` | `ApplyDescription(humanoidDescription: HumanoidDescription, assetTypeVerification: AssetTypeVerification = Default): null` | - | None | Unsafe | Yields |
| Function | `ApplyDescriptionClientServer` | `ApplyDescriptionClientServer(humanoidDescription: HumanoidDescription): null` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `ApplyDescriptionReset` | `ApplyDescriptionReset(humanoidDescription: HumanoidDescription, assetTypeVerification: AssetTypeVerification = Default): null` | - | None | Unsafe | Yields |
| Function | `PlayEmote` | `PlayEmote(emoteName: string): bool` | - | None | Unsafe | Yields |
| Function | `PlayEmoteAndGetAnimTrackById` | `PlayEmoteAndGetAnimTrackById(emoteId: int64): Tuple` | - | RobloxScriptSecurity | Unsafe | Yields |
| Event | `AnimationPlayed` | `AnimationPlayed(animationTrack: AnimationTrack)` | - | None | Unsafe | Deprecated |
| Event | `Climbing` | `Climbing(speed: float)` | - | None | Unsafe | - |
| Event | `ClusterCompositionFinished` | `ClusterCompositionFinished()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `CustomStatusAdded` | `CustomStatusAdded(status: string)` | - | None | Unsafe | Deprecated |
| Event | `CustomStatusRemoved` | `CustomStatusRemoved(status: string)` | - | None | Unsafe | Deprecated |
| Event | `Died` | `Died()` | - | None | Unsafe | - |
| Event | `EmoteTriggered` | `EmoteTriggered(success: bool, animationTrack: AnimationTrack)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `FallingDown` | `FallingDown(active: bool)` | - | None | Unsafe | - |
| Event | `FreeFalling` | `FreeFalling(active: bool)` | - | None | Unsafe | - |
| Event | `GettingUp` | `GettingUp(active: bool)` | - | None | Unsafe | - |
| Event | `HealthChanged` | `HealthChanged(health: float)` | - | None | Unsafe | - |
| Event | `Jumping` | `Jumping(active: bool)` | - | None | Unsafe | - |
| Event | `MoveToFinished` | `MoveToFinished(reached: bool)` | - | None | Unsafe | - |
| Event | `PlatformStanding` | `PlatformStanding(active: bool)` | - | None | Unsafe | - |
| Event | `Ragdoll` | `Ragdoll(active: bool)` | - | None | Unsafe | - |
| Event | `Running` | `Running(speed: float)` | - | None | Unsafe | - |
| Event | `Seated` | `Seated(active: bool, currentSeatPart: BasePart)` | - | None | Unsafe | - |
| Event | `StateChanged` | `StateChanged(old: HumanoidStateType, new: HumanoidStateType)` | - | None | Unsafe | - |
| Event | `StateEnabledChanged` | `StateEnabledChanged(state: HumanoidStateType, isEnabled: bool)` | - | None | Unsafe | - |
| Event | `StatusAdded` | `StatusAdded(status: Status)` | - | None | Unsafe | Deprecated |
| Event | `StatusRemoved` | `StatusRemoved(status: Status)` | - | None | Unsafe | Deprecated |
| Event | `Strafing` | `Strafing(active: bool)` | - | None | Unsafe | - |
| Event | `Swimming` | `Swimming(speed: float)` | - | None | Unsafe | - |
| Event | `Touched` | `Touched(touchingPart: BasePart, humanoidPart: BasePart)` | - | None | Unsafe | - |

### HumanoidController

- Superclass: `Controller`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### HumanoidDescription

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 50

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AccessoryBlob` | `AccessoryBlob: string` | Accessories | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `BackAccessory` | `BackAccessory: string` | Accessories | Read=None; Write=None | ReadSafe | - |
| Property | `BodyTypeScale` | `BodyTypeScale: float` | Scale | Read=None; Write=None | ReadSafe | - |
| Property | `ClimbAnimation` | `ClimbAnimation: int64` | Animation | Read=None; Write=None | ReadSafe | - |
| Property | `DepthScale` | `DepthScale: float` | Scale | Read=None; Write=None | ReadSafe | - |
| Property | `Face` | `Face: int64` | Body Parts | Read=None; Write=None | ReadSafe | - |
| Property | `FaceAccessory` | `FaceAccessory: string` | Accessories | Read=None; Write=None | ReadSafe | - |
| Property | `FallAnimation` | `FallAnimation: int64` | Animation | Read=None; Write=None | ReadSafe | - |
| Property | `FrontAccessory` | `FrontAccessory: string` | Accessories | Read=None; Write=None | ReadSafe | - |
| Property | `GraphicTShirt` | `GraphicTShirt: int64` | Clothes | Read=None; Write=None | ReadSafe | - |
| Property | `HairAccessory` | `HairAccessory: string` | Accessories | Read=None; Write=None | ReadSafe | - |
| Property | `HatAccessory` | `HatAccessory: string` | Accessories | Read=None; Write=None | ReadSafe | - |
| Property | `Head` | `Head: int64` | Body Parts | Read=None; Write=None | ReadSafe | - |
| Property | `HeadColor` | `HeadColor: Color3` | Body Colors | Read=None; Write=None | ReadSafe | - |
| Property | `HeadScale` | `HeadScale: float` | Scale | Read=None; Write=None | ReadSafe | - |
| Property | `HeightScale` | `HeightScale: float` | Scale | Read=None; Write=None | ReadSafe | - |
| Property | `IdleAnimation` | `IdleAnimation: int64` | Animation | Read=None; Write=None | ReadSafe | - |
| Property | `JumpAnimation` | `JumpAnimation: int64` | Animation | Read=None; Write=None | ReadSafe | - |
| Property | `LeftArm` | `LeftArm: int64` | Body Parts | Read=None; Write=None | ReadSafe | - |
| Property | `LeftArmColor` | `LeftArmColor: Color3` | Body Colors | Read=None; Write=None | ReadSafe | - |
| Property | `LeftLeg` | `LeftLeg: int64` | Body Parts | Read=None; Write=None | ReadSafe | - |
| Property | `LeftLegColor` | `LeftLegColor: Color3` | Body Colors | Read=None; Write=None | ReadSafe | - |
| Property | `MoodAnimation` | `MoodAnimation: int64` | Animation | Read=None; Write=None | ReadSafe | - |
| Property | `NeckAccessory` | `NeckAccessory: string` | Accessories | Read=None; Write=None | ReadSafe | - |
| Property | `NumberEmotesLoaded` | `NumberEmotesLoaded: int` | Animation | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `Pants` | `Pants: int64` | Clothes | Read=None; Write=None | ReadSafe | - |
| Property | `ProportionScale` | `ProportionScale: float` | Scale | Read=None; Write=None | ReadSafe | - |
| Property | `RightArm` | `RightArm: int64` | Body Parts | Read=None; Write=None | ReadSafe | - |
| Property | `RightArmColor` | `RightArmColor: Color3` | Body Colors | Read=None; Write=None | ReadSafe | - |
| Property | `RightLeg` | `RightLeg: int64` | Body Parts | Read=None; Write=None | ReadSafe | - |
| Property | `RightLegColor` | `RightLegColor: Color3` | Body Colors | Read=None; Write=None | ReadSafe | - |
| Property | `RunAnimation` | `RunAnimation: int64` | Animation | Read=None; Write=None | ReadSafe | - |
| Property | `Shirt` | `Shirt: int64` | Clothes | Read=None; Write=None | ReadSafe | - |
| Property | `ShouldersAccessory` | `ShouldersAccessory: string` | Accessories | Read=None; Write=None | ReadSafe | - |
| Property | `SwimAnimation` | `SwimAnimation: int64` | Animation | Read=None; Write=None | ReadSafe | - |
| Property | `Torso` | `Torso: int64` | Body Parts | Read=None; Write=None | ReadSafe | - |
| Property | `TorsoColor` | `TorsoColor: Color3` | Body Colors | Read=None; Write=None | ReadSafe | - |
| Property | `WaistAccessory` | `WaistAccessory: string` | Accessories | Read=None; Write=None | ReadSafe | - |
| Property | `WalkAnimation` | `WalkAnimation: int64` | Animation | Read=None; Write=None | ReadSafe | - |
| Property | `WidthScale` | `WidthScale: float` | Scale | Read=None; Write=None | ReadSafe | - |
| Function | `AddEmote` | `AddEmote(name: string, assetId: int64): null` | - | None | Unsafe | - |
| Function | `GetAccessories` | `GetAccessories(includeRigidAccessories: bool): Array` | - | None | Unsafe | - |
| Function | `GetEmotes` | `GetEmotes(): Dictionary` | - | None | Unsafe | - |
| Function | `GetEquippedEmotes` | `GetEquippedEmotes(): Array` | - | None | Unsafe | - |
| Function | `RemoveEmote` | `RemoveEmote(name: string): null` | - | None | Unsafe | - |
| Function | `SetAccessories` | `SetAccessories(accessories: Array, includeRigidAccessories: bool): null` | - | None | Unsafe | - |
| Function | `SetEmotes` | `SetEmotes(emotes: Dictionary): null` | - | None | Unsafe | - |
| Function | `SetEquippedEmotes` | `SetEquippedEmotes(equippedEmotes: Array): null` | - | None | Unsafe | - |
| Event | `EmotesChanged` | `EmotesChanged(newEmotes: Dictionary)` | - | None | Unsafe | - |
| Event | `EquippedEmotesChanged` | `EquippedEmotesChanged(newEquippedEmotes: Array)` | - | None | Unsafe | - |

### IKControl

- Superclass: `Instance`
- MemoryCategory: `Animation`
- Tags: `-`
- Member count: 17

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ChainRoot` | `ChainRoot: Instance` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `Enabled` | `Enabled: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `EndEffector` | `EndEffector: Instance` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `EndEffectorOffset` | `EndEffectorOffset: CFrame` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `Offset` | `Offset: CFrame` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `Pole` | `Pole: Instance` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `Priority` | `Priority: int` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `SmoothTime` | `SmoothTime: float` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `Target` | `Target: Instance` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `Type` | `Type: IKControlType` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `Weight` | `Weight: float` | Behavior | Read=None; Write=None | ReadSafe | - |
| Function | `GetChainCount` | `GetChainCount(): int` | - | None | Unsafe | - |
| Function | `GetChainLength` | `GetChainLength(): float` | - | None | Unsafe | - |
| Function | `GetNodeLocalCFrame` | `GetNodeLocalCFrame(index: int): CFrame` | - | None | Unsafe | - |
| Function | `GetNodeWorldCFrame` | `GetNodeWorldCFrame(index: int): CFrame` | - | None | Unsafe | - |
| Function | `GetRawFinalTarget` | `GetRawFinalTarget(): CFrame` | - | None | Unsafe | - |
| Function | `GetSmoothedFinalTarget` | `GetSmoothedFinalTarget(): CFrame` | - | None | Unsafe | - |

### ILegacyStudioBridge

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### ImageButton

- Superclass: `GuiButton`
- MemoryCategory: `Gui`
- Tags: `-`
- Member count: 15

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ContentImageSize` | `ContentImageSize: Vector2` | Image | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `HoverImage` | `HoverImage: Content` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `Image` | `Image: Content` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `ImageColor3` | `ImageColor3: Color3` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `ImageRectOffset` | `ImageRectOffset: Vector2` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `ImageRectSize` | `ImageRectSize: Vector2` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `ImageTransparency` | `ImageTransparency: float` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `IsLoaded` | `IsLoaded: bool` | Image | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `PressedImage` | `PressedImage: Content` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `ResampleMode` | `ResampleMode: ResamplerMode` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `ScaleType` | `ScaleType: ScaleType` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `SliceCenter` | `SliceCenter: Rect` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `SliceScale` | `SliceScale: float` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `TileSize` | `TileSize: UDim2` | Image | Read=None; Write=None | ReadSafe | - |
| Function | `SetEnableContentImageSizeChangedEvents` | `SetEnableContentImageSizeChangedEvents(enabled: bool): null` | - | RobloxScriptSecurity | Unsafe | - |

### ImageHandleAdornment

- Superclass: `HandleAdornment`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Image` | `Image: Content` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Size` | `Size: Vector2` | Data | Read=None; Write=None | ReadSafe | - |

### ImageLabel

- Superclass: `GuiLabel`
- MemoryCategory: `Gui`
- Tags: `-`
- Member count: 13

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ContentImageSize` | `ContentImageSize: Vector2` | Image | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Image` | `Image: Content` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `ImageColor3` | `ImageColor3: Color3` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `ImageRectOffset` | `ImageRectOffset: Vector2` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `ImageRectSize` | `ImageRectSize: Vector2` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `ImageTransparency` | `ImageTransparency: float` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `IsLoaded` | `IsLoaded: bool` | Image | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `ResampleMode` | `ResampleMode: ResamplerMode` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `ScaleType` | `ScaleType: ScaleType` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `SliceCenter` | `SliceCenter: Rect` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `SliceScale` | `SliceScale: float` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `TileSize` | `TileSize: UDim2` | Image | Read=None; Write=None | ReadSafe | - |
| Function | `SetEnableContentImageSizeChangedEvents` | `SetEnableContentImageSizeChangedEvents(enabled: bool): null` | - | RobloxScriptSecurity | Unsafe | - |

### IncrementalPatchBuilder

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AddPathsToBundle` | `AddPathsToBundle: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `BuildDebouncePeriod` | `BuildDebouncePeriod: double` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `HighCompression` | `HighCompression: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `SerializePatch` | `SerializePatch: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ZstdCompression` | `ZstdCompression: bool` | Data | Read=None; Write=None | ReadSafe | - |

### InputObject

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Delta` | `Delta: Vector3` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `KeyCode` | `KeyCode: KeyCode` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Position` | `Position: Vector3` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `UserInputState` | `UserInputState: UserInputState` | State | Read=None; Write=None | ReadSafe | - |
| Property | `UserInputType` | `UserInputType: UserInputType` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `IsModifierKeyDown` | `IsModifierKeyDown(modifierKey: ModifierKey): bool` | - | None | Unsafe | - |

### InsertService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 22

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AllowClientInsertModels` | `AllowClientInsertModels: bool` | Behavior | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `AllowInsertFreeModels` | `AllowInsertFreeModels: bool` | Behavior | Read=None; Write=None | ReadSafe | NotReplicated, NotBrowsable, Deprecated |
| Function | `ApproveAssetId` | `ApproveAssetId(assetId: int64): null` | - | None | Unsafe | Deprecated |
| Function | `ApproveAssetVersionId` | `ApproveAssetVersionId(assetVersionId: int64): null` | - | None | Unsafe | Deprecated |
| Function | `GetLocalFileContents` | `GetLocalFileContents(contentId: string): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Insert` | `Insert(instance: Instance): null` | - | None | Unsafe | Deprecated |
| Function | `LoadLocalAsset` | `LoadLocalAsset(assetPath: string): Instance` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `LoadPackageAsset` | `LoadPackageAsset(url: Content): Objects` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `CreateMeshPartAsync` | `CreateMeshPartAsync(meshId: Content, collisionFidelity: CollisionFidelity, renderFidelity: RenderFidelity): MeshPart` | - | PluginSecurity | Unsafe | Yields |
| Function | `GetBaseCategories` | `GetBaseCategories(): Array` | - | None | Unsafe | Yields, Deprecated |
| Function | `GetBaseSets` | `GetBaseSets(): Array` | - | None | Unsafe | Yields |
| Function | `GetCollection` | `GetCollection(categoryId: int64): Array` | - | None | Unsafe | Yields |
| Function | `GetFreeDecals` | `GetFreeDecals(searchText: string, pageNum: int): Array` | - | None | Unsafe | Yields |
| Function | `GetFreeModels` | `GetFreeModels(searchText: string, pageNum: int): Array` | - | None | Unsafe | Yields |
| Function | `GetLatestAssetVersionAsync` | `GetLatestAssetVersionAsync(assetId: int64): int64` | - | None | Unsafe | Yields |
| Function | `GetUserCategories` | `GetUserCategories(userId: int64): Array` | - | None | Unsafe | Yields, Deprecated |
| Function | `GetUserSets` | `GetUserSets(userId: int64): Array` | - | None | Unsafe | Yields |
| Function | `LoadAsset` | `LoadAsset(assetId: int64): Instance` | - | None | Unsafe | Yields |
| Function | `LoadAssetVersion` | `LoadAssetVersion(assetVersionId: int64): Instance` | - | None | Unsafe | Yields |
| Function | `LoadAssetWithFormat` | `LoadAssetWithFormat(assetId: int64, format: string): Objects` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `LoadPackageAssetAsync` | `LoadPackageAssetAsync(url: Content): Objects` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `loadAsset` | `loadAsset(assetId: int64): Instance` | - | None | Unsafe | Yields, Deprecated |

### Instance

- Superclass: `<<<ROOT>>>`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotBrowsable`
- Member count: 57

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Archivable` | `Archivable: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `ClassName` | `ClassName: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `DataCost` | `DataCost: int` | Data | Read=LocalUserSecurity; Write=LocalUserSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated, Deprecated |
| Property | `Name` | `Name: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Parent` | `Parent: Instance` | Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `RobloxLocked` | `RobloxLocked: bool` | Data | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | Hidden |
| Property | `SourceAssetId` | `SourceAssetId: int64` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `archivable` | `archivable: bool` | Behavior | Read=None; Write=None | ReadSafe | Hidden, NotReplicated, Deprecated |
| Property | `className` | `className: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated, Deprecated |
| Function | `AddTag` | `AddTag(tag: string): null` | - | None | Unsafe | - |
| Function | `ClearAllChildren` | `ClearAllChildren(): null` | - | None | Unsafe | - |
| Function | `Clone` | `Clone(): Instance` | - | None | Unsafe | - |
| Function | `Destroy` | `Destroy(): null` | - | None | Unsafe | - |
| Function | `FindFirstAncestor` | `FindFirstAncestor(name: string): Instance` | - | None | Safe | - |
| Function | `FindFirstAncestorOfClass` | `FindFirstAncestorOfClass(className: string): Instance` | - | None | Safe | - |
| Function | `FindFirstAncestorWhichIsA` | `FindFirstAncestorWhichIsA(className: string): Instance` | - | None | Safe | - |
| Function | `FindFirstChild` | `FindFirstChild(name: string, recursive: bool = false): Instance` | - | None | Safe | - |
| Function | `FindFirstChildOfClass` | `FindFirstChildOfClass(className: string): Instance` | - | None | Safe | - |
| Function | `FindFirstChildWhichIsA` | `FindFirstChildWhichIsA(className: string, recursive: bool = false): Instance` | - | None | Safe | - |
| Function | `FindFirstDescendant` | `FindFirstDescendant(name: string): Instance` | - | None | Safe | - |
| Function | `GetActor` | `GetActor(): Actor` | - | None | Safe | - |
| Function | `GetAttribute` | `GetAttribute(attribute: string): Variant` | - | None | Safe | - |
| Function | `GetAttributeChangedSignal` | `GetAttributeChangedSignal(attribute: string): RBXScriptSignal` | - | None | Unsafe | - |
| Function | `GetAttributes` | `GetAttributes(): Dictionary` | - | None | Safe | - |
| Function | `GetChildren` | `GetChildren(): Objects` | - | None | Safe | - |
| Function | `GetDebugId` | `GetDebugId(scopeLength: int = 4): string` | - | PluginSecurity | Unsafe | NotBrowsable |
| Function | `GetDescendants` | `GetDescendants(): Array` | - | None | Safe | CustomLuaState |
| Function | `GetFullName` | `GetFullName(): string` | - | None | Safe | - |
| Function | `GetPropertyChangedSignal` | `GetPropertyChangedSignal(property: string): RBXScriptSignal` | - | None | Unsafe | - |
| Function | `GetTags` | `GetTags(): Array` | - | None | Safe | - |
| Function | `HasTag` | `HasTag(tag: string): bool` | - | None | Safe | - |
| Function | `IsA` | `IsA(className: string): bool` | - | None | Safe | CustomLuaState |
| Function | `IsAncestorOf` | `IsAncestorOf(descendant: Instance): bool` | - | None | Safe | - |
| Function | `IsDescendantOf` | `IsDescendantOf(ancestor: Instance): bool` | - | None | Safe | - |
| Function | `IsPropertyModified` | `IsPropertyModified(name: string): bool` | - | None | Unsafe | - |
| Function | `Remove` | `Remove(): null` | - | None | Unsafe | Deprecated |
| Function | `RemoveTag` | `RemoveTag(tag: string): null` | - | None | Unsafe | - |
| Function | `ResetPropertyToDefault` | `ResetPropertyToDefault(name: string): null` | - | None | Unsafe | - |
| Function | `SetAttribute` | `SetAttribute(attribute: string, value: Variant): null` | - | None | Unsafe | - |
| Function | `WaitForChild` | `WaitForChild(childName: string, timeOut: double): Instance` | - | None | Unsafe | CustomLuaState, CanYield |
| Function | `children` | `children(): Objects` | - | None | Unsafe | Deprecated |
| Function | `clone` | `clone(): Instance` | - | None | Unsafe | Deprecated |
| Function | `destroy` | `destroy(): null` | - | None | Unsafe | Deprecated |
| Function | `findFirstChild` | `findFirstChild(name: string, recursive: bool = false): Instance` | - | None | Unsafe | Deprecated |
| Function | `getChildren` | `getChildren(): Objects` | - | None | Unsafe | Deprecated |
| Function | `isA` | `isA(className: string): bool` | - | None | Unsafe | Deprecated, CustomLuaState |
| Function | `isDescendantOf` | `isDescendantOf(ancestor: Instance): bool` | - | None | Unsafe | Deprecated |
| Function | `remove` | `remove(): null` | - | None | Unsafe | Deprecated |
| Event | `AncestryChanged` | `AncestryChanged(child: Instance, parent: Instance)` | - | None | Unsafe | - |
| Event | `AttributeChanged` | `AttributeChanged(attribute: string)` | - | None | Unsafe | - |
| Event | `Changed` | `Changed(property: string)` | - | None | Unsafe | - |
| Event | `ChildAdded` | `ChildAdded(child: Instance)` | - | None | Unsafe | - |
| Event | `ChildRemoved` | `ChildRemoved(child: Instance)` | - | None | Unsafe | - |
| Event | `DescendantAdded` | `DescendantAdded(descendant: Instance)` | - | None | Unsafe | - |
| Event | `DescendantRemoving` | `DescendantRemoving(descendant: Instance)` | - | None | Unsafe | - |
| Event | `Destroying` | `Destroying()` | - | None | Unsafe | - |
| Event | `childAdded` | `childAdded(child: Instance)` | - | None | Unsafe | Deprecated |

### InstanceAdornment

- Superclass: `GuiBase3d`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Adornee` | `Adornee: Instance` | Data | Read=None; Write=None | ReadSafe | - |

### IntConstrainedValue

- Superclass: `ValueBase`
- MemoryCategory: `Instances`
- Tags: `Deprecated`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ConstrainedValue` | `ConstrainedValue: int64` | Data | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `MaxValue` | `MaxValue: int64` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `MinValue` | `MinValue: int64` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Value` | `Value: int64` | Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Event | `Changed` | `Changed(value: int64)` | - | None | Unsafe | - |
| Event | `changed` | `changed(value: int64)` | - | None | Unsafe | Deprecated |

### IntersectOperation

- Superclass: `PartOperation`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### IntValue

- Superclass: `ValueBase`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Value` | `Value: int64` | Data | Read=None; Write=None | ReadSafe | - |
| Event | `Changed` | `Changed(value: int64)` | - | None | Unsafe | - |
| Event | `changed` | `changed(value: int64)` | - | None | Unsafe | Deprecated |

### InventoryPages

- Superclass: `Pages`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 0


### IXPService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 14

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `ClearUserLayers` | `ClearUserLayers(): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `GetBrowserTrackerLayerLoadingStatus` | `GetBrowserTrackerLayerLoadingStatus(): IXPLoadingStatus` | - | LocalUserSecurity | Unsafe | - |
| Function | `GetBrowserTrackerLayerVariables` | `GetBrowserTrackerLayerVariables(layerName: string): Dictionary` | - | LocalUserSecurity | Unsafe | - |
| Function | `GetBrowserTrackerStatusForLayer` | `GetBrowserTrackerStatusForLayer(layerName: string): IXPLoadingStatus?` | - | LocalUserSecurity | Unsafe | - |
| Function | `GetRegisteredUserLayersToStatus` | `GetRegisteredUserLayersToStatus(): Dictionary` | - | LocalUserSecurity | Unsafe | - |
| Function | `GetUserLayerLoadingStatus` | `GetUserLayerLoadingStatus(): IXPLoadingStatus` | - | LocalUserSecurity | Unsafe | - |
| Function | `GetUserLayerVariables` | `GetUserLayerVariables(layerName: string): Dictionary` | - | LocalUserSecurity | Unsafe | - |
| Function | `GetUserStatusForLayer` | `GetUserStatusForLayer(layerName: string): IXPLoadingStatus?` | - | LocalUserSecurity | Unsafe | - |
| Function | `InitializeUserLayers` | `InitializeUserLayers(userId: int64): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `LogBrowserTrackerLayerExposure` | `LogBrowserTrackerLayerExposure(layerName: string): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `LogUserLayerExposure` | `LogUserLayerExposure(layerName: string): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `RegisterUserLayers` | `RegisterUserLayers(userLayers: Variant): null` | - | LocalUserSecurity | Unsafe | - |
| Event | `OnBrowserTrackerLayerLoadingStatusChanged` | `OnBrowserTrackerLayerLoadingStatusChanged(status: IXPLoadingStatus)` | - | LocalUserSecurity | Unsafe | - |
| Event | `OnUserLayerLoadingStatusChanged` | `OnUserLayerLoadingStatusChanged(status: IXPLoadingStatus)` | - | LocalUserSecurity | Unsafe | - |

### JointImportData

- Superclass: `BaseImportData`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 0


### JointInstance

- Superclass: `Instance`
- MemoryCategory: `PhysicsParts`
- Tags: `NotCreatable`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Active` | `Active: bool` | Behavior | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `C0` | `C0: CFrame` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `C1` | `C1: CFrame` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Enabled` | `Enabled: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `Part0` | `Part0: BasePart` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Part1` | `Part1: BasePart` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `part1` | `part1: BasePart` | Data | Read=None; Write=None | ReadSafe | Hidden, NotReplicated, Deprecated |

### JointsService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, Deprecated`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `ClearJoinAfterMoveJoints` | `ClearJoinAfterMoveJoints(): null` | - | None | Unsafe | - |
| Function | `CreateJoinAfterMoveJoints` | `CreateJoinAfterMoveJoints(): null` | - | None | Unsafe | - |
| Function | `SetJoinAfterMoveInstance` | `SetJoinAfterMoveInstance(joinInstance: Instance): null` | - | None | Unsafe | - |
| Function | `SetJoinAfterMoveTarget` | `SetJoinAfterMoveTarget(joinTarget: Instance): null` | - | None | Unsafe | - |
| Function | `ShowPermissibleJoints` | `ShowPermissibleJoints(): null` | - | None | Unsafe | - |

### KeyboardService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### Keyframe

- Superclass: `Instance`
- MemoryCategory: `Animation`
- Tags: `-`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Time` | `Time: float` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `AddMarker` | `AddMarker(marker: Instance): null` | - | None | Unsafe | - |
| Function | `AddPose` | `AddPose(pose: Instance): null` | - | None | Unsafe | - |
| Function | `GetMarkers` | `GetMarkers(): Objects` | - | None | Unsafe | - |
| Function | `GetPoses` | `GetPoses(): Objects` | - | None | Unsafe | - |
| Function | `RemoveMarker` | `RemoveMarker(marker: Instance): null` | - | None | Unsafe | - |
| Function | `RemovePose` | `RemovePose(pose: Instance): null` | - | None | Unsafe | - |

### KeyframeMarker

- Superclass: `Instance`
- MemoryCategory: `Animation`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Value` | `Value: string` | Data | Read=None; Write=None | ReadSafe | - |

### KeyframeSequence

- Superclass: `AnimationClip`
- MemoryCategory: `Animation`
- Tags: `-`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AuthoredHipHeight` | `AuthoredHipHeight: float` | Data | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | Hidden |
| Function | `AddKeyframe` | `AddKeyframe(keyframe: Instance): null` | - | None | Unsafe | - |
| Function | `GetKeyframes` | `GetKeyframes(): Objects` | - | None | Unsafe | - |
| Function | `RemoveKeyframe` | `RemoveKeyframe(keyframe: Instance): null` | - | None | Unsafe | - |

### KeyframeSequenceProvider

- Superclass: `Instance`
- MemoryCategory: `Animation`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetKeyframeSequence` | `GetKeyframeSequence(assetId: Content): Instance` | - | PluginSecurity | Unsafe | Deprecated |
| Function | `GetKeyframeSequenceById` | `GetKeyframeSequenceById(assetId: int64, useCache: bool): Instance` | - | PluginSecurity | Unsafe | Deprecated |
| Function | `GetMemStats` | `GetMemStats(): Dictionary` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RegisterActiveKeyframeSequence` | `RegisterActiveKeyframeSequence(keyframeSequence: Instance): Content` | - | None | Unsafe | - |
| Function | `RegisterKeyframeSequence` | `RegisterKeyframeSequence(keyframeSequence: Instance): Content` | - | None | Unsafe | - |
| Function | `GetAnimations` | `GetAnimations(userId: int64): Instance` | - | None | Unsafe | Yields |
| Function | `GetKeyframeSequenceAsync` | `GetKeyframeSequenceAsync(assetId: Content): Instance` | - | None | Unsafe | Yields |

### LanguageService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### LayerCollector

- Superclass: `GuiBase2d`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotBrowsable`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Enabled` | `Enabled: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ResetOnSpawn` | `ResetOnSpawn: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ZIndexBehavior` | `ZIndexBehavior: ZIndexBehavior` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `GetLayoutNodeTree` | `GetLayoutNodeTree(): Dictionary` | - | None | Unsafe | Deprecated |

### LegacyStudioBridge

- Superclass: `ILegacyStudioBridge`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### Light

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Brightness` | `Brightness: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Color` | `Color: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Enabled` | `Enabled: bool` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Shadows` | `Shadows: bool` | Appearance | Read=None; Write=None | ReadSafe | - |

### Lighting

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 28

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Ambient` | `Ambient: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Brightness` | `Brightness: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `ClockTime` | `ClockTime: float` | Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `ColorShift_Bottom` | `ColorShift_Bottom: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `ColorShift_Top` | `ColorShift_Top: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `EnvironmentDiffuseScale` | `EnvironmentDiffuseScale: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `EnvironmentSpecularScale` | `EnvironmentSpecularScale: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `ExposureCompensation` | `ExposureCompensation: float` | Exposure | Read=None; Write=None | ReadSafe | - |
| Property | `FogColor` | `FogColor: Color3` | Fog | Read=None; Write=None | ReadSafe | - |
| Property | `FogEnd` | `FogEnd: float` | Fog | Read=None; Write=None | ReadSafe | - |
| Property | `FogStart` | `FogStart: float` | Fog | Read=None; Write=None | ReadSafe | - |
| Property | `GeographicLatitude` | `GeographicLatitude: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `GlobalShadows` | `GlobalShadows: bool` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `OutdoorAmbient` | `OutdoorAmbient: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Outlines` | `Outlines: bool` | Appearance | Read=None; Write=None | ReadSafe | Deprecated |
| Property | `ShadowColor` | `ShadowColor: Color3` | Appearance | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Property | `ShadowSoftness` | `ShadowSoftness: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Technology` | `Technology: Technology` | Appearance | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `TempUseNewSkyRemovalBehaviour` | `TempUseNewSkyRemovalBehaviour: bool` | Appearance | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `TimeOfDay` | `TimeOfDay: string` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `GetMinutesAfterMidnight` | `GetMinutesAfterMidnight(): double` | - | None | Unsafe | - |
| Function | `GetMoonDirection` | `GetMoonDirection(): Vector3` | - | None | Unsafe | - |
| Function | `GetMoonPhase` | `GetMoonPhase(): float` | - | None | Unsafe | - |
| Function | `GetSunDirection` | `GetSunDirection(): Vector3` | - | None | Unsafe | - |
| Function | `SetMinutesAfterMidnight` | `SetMinutesAfterMidnight(minutes: double): null` | - | None | Unsafe | - |
| Function | `getMinutesAfterMidnight` | `getMinutesAfterMidnight(): double` | - | None | Unsafe | Deprecated |
| Function | `setMinutesAfterMidnight` | `setMinutesAfterMidnight(minutes: double): null` | - | None | Unsafe | Deprecated |
| Event | `LightingChanged` | `LightingChanged(skyChanged: bool)` | - | None | Unsafe | - |

### LinearVelocity

- Superclass: `Constraint`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 12

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ForceLimitMode` | `ForceLimitMode: ForceLimitMode` | Limits | Read=None; Write=None | ReadSafe | - |
| Property | `LineDirection` | `LineDirection: Vector3` | Line | Read=None; Write=None | ReadSafe | - |
| Property | `LineVelocity` | `LineVelocity: float` | Line | Read=None; Write=None | ReadSafe | - |
| Property | `MaxAxesForce` | `MaxAxesForce: Vector3` | Limits | Read=None; Write=None | ReadSafe | - |
| Property | `MaxForce` | `MaxForce: float` | Limits | Read=None; Write=None | ReadSafe | - |
| Property | `MaxPlanarAxesForce` | `MaxPlanarAxesForce: Vector2` | Limits | Read=None; Write=None | ReadSafe | - |
| Property | `PlaneVelocity` | `PlaneVelocity: Vector2` | Plane | Read=None; Write=None | ReadSafe | - |
| Property | `PrimaryTangentAxis` | `PrimaryTangentAxis: Vector3` | Plane | Read=None; Write=None | ReadSafe | - |
| Property | `RelativeTo` | `RelativeTo: ActuatorRelativeTo` | Mode | Read=None; Write=None | ReadSafe | - |
| Property | `SecondaryTangentAxis` | `SecondaryTangentAxis: Vector3` | Plane | Read=None; Write=None | ReadSafe | - |
| Property | `VectorVelocity` | `VectorVelocity: Vector3` | Vector | Read=None; Write=None | ReadSafe | - |
| Property | `VelocityConstraintMode` | `VelocityConstraintMode: VelocityConstraintMode` | Mode | Read=None; Write=None | ReadSafe | - |

### LineForce

- Superclass: `Constraint`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ApplyAtCenterOfMass` | `ApplyAtCenterOfMass: bool` | LineForce | Read=None; Write=None | ReadSafe | - |
| Property | `InverseSquareLaw` | `InverseSquareLaw: bool` | LineForce | Read=None; Write=None | ReadSafe | - |
| Property | `Magnitude` | `Magnitude: float` | LineForce | Read=None; Write=None | ReadSafe | - |
| Property | `MaxForce` | `MaxForce: float` | LineForce | Read=None; Write=None | ReadSafe | - |
| Property | `ReactionForceEnabled` | `ReactionForceEnabled: bool` | LineForce | Read=None; Write=None | ReadSafe | - |

### LineHandleAdornment

- Superclass: `HandleAdornment`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Length` | `Length: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Thickness` | `Thickness: float` | Data | Read=None; Write=None | ReadSafe | - |

### LiveScriptingService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### LocalDebuggerConnection

- Superclass: `DebuggerConnection`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 0


### LocalizationService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 21

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ForcePlayModeGameLocaleId` | `ForcePlayModeGameLocaleId: string` | Behavior | Read=LocalUserSecurity; Write=LocalUserSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `ForcePlayModeRobloxLocaleId` | `ForcePlayModeRobloxLocaleId: string` | Behavior | Read=LocalUserSecurity; Write=LocalUserSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `IsTextScraperRunning` | `IsTextScraperRunning: bool` | Localization | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `RobloxForcePlayModeGameLocaleId` | `RobloxForcePlayModeGameLocaleId: string` | Behavior | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `RobloxForcePlayModeRobloxLocaleId` | `RobloxForcePlayModeRobloxLocaleId: string` | Behavior | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `RobloxLocaleId` | `RobloxLocaleId: string` | Localization | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `SystemLocaleId` | `SystemLocaleId: string` | Localization | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `GetCorescriptLocalizations` | `GetCorescriptLocalizations(): Objects` | - | None | Unsafe | - |
| Function | `GetTableEntries` | `GetTableEntries(instance: Instance = nil): Array` | - | None | Unsafe | - |
| Function | `GetTranslatorForPlayer` | `GetTranslatorForPlayer(player: Instance): Instance` | - | None | Unsafe | - |
| Function | `SetRobloxLocaleId` | `SetRobloxLocaleId(locale: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `StartTextScraper` | `StartTextScraper(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `StopTextScraper` | `StopTextScraper(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetCountryRegionForPlayerAsync` | `GetCountryRegionForPlayerAsync(player: Instance): string` | - | None | Unsafe | Yields |
| Function | `GetTranslatorForLocaleAsync` | `GetTranslatorForLocaleAsync(locale: string): Instance` | - | None | Unsafe | Yields |
| Function | `GetTranslatorForPlayerAsync` | `GetTranslatorForPlayerAsync(player: Instance): Instance` | - | None | Unsafe | Yields |
| Function | `PromptDownloadGameTableToCSV` | `PromptDownloadGameTableToCSV(table: Instance): null` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `PromptExportToCSVs` | `PromptExportToCSVs(): null` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `PromptImportFromCSVs` | `PromptImportFromCSVs(): null` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `PromptUploadCSVToGameTable` | `PromptUploadCSVToGameTable(): Instance` | - | RobloxScriptSecurity | Unsafe | Yields |
| Event | `AutoTranslateWillRun` | `AutoTranslateWillRun()` | - | RobloxScriptSecurity | Unsafe | - |

### LocalizationTable

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 20

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `DevelopmentLanguage` | `DevelopmentLanguage: string` | Localization | Read=None; Write=None | ReadSafe | Hidden, NotReplicated, Deprecated |
| Property | `Root` | `Root: Instance` | Behavior | Read=None; Write=None | ReadSafe | Hidden, NotReplicated, Deprecated |
| Property | `SourceLocaleId` | `SourceLocaleId: string` | Localization | Read=None; Write=None | ReadSafe | - |
| Function | `GetContents` | `GetContents(): string` | - | None | Unsafe | Deprecated |
| Function | `GetEntries` | `GetEntries(): Array` | - | None | Unsafe | - |
| Function | `GetString` | `GetString(targetLocaleId: string, key: string): string` | - | None | Unsafe | Deprecated |
| Function | `GetTranslator` | `GetTranslator(localeId: string): Instance` | - | None | Unsafe | - |
| Function | `RemoveEntry` | `RemoveEntry(key: string, source: string, context: string): null` | - | None | Unsafe | - |
| Function | `RemoveEntryValue` | `RemoveEntryValue(key: string, source: string, context: string, localeId: string): null` | - | None | Unsafe | - |
| Function | `RemoveKey` | `RemoveKey(key: string): null` | - | None | Unsafe | Deprecated |
| Function | `RemoveTargetLocale` | `RemoveTargetLocale(localeId: string): null` | - | None | Unsafe | - |
| Function | `SetContents` | `SetContents(contents: string): null` | - | None | Unsafe | Deprecated |
| Function | `SetEntries` | `SetEntries(entries: Variant): null` | - | None | Unsafe | - |
| Function | `SetEntry` | `SetEntry(key: string, targetLocaleId: string, text: string): null` | - | None | Unsafe | Deprecated |
| Function | `SetEntryContext` | `SetEntryContext(key: string, source: string, context: string, newContext: string): null` | - | None | Unsafe | - |
| Function | `SetEntryExample` | `SetEntryExample(key: string, source: string, context: string, example: string): null` | - | None | Unsafe | - |
| Function | `SetEntryKey` | `SetEntryKey(key: string, source: string, context: string, newKey: string): null` | - | None | Unsafe | - |
| Function | `SetEntrySource` | `SetEntrySource(key: string, source: string, context: string, newSource: string): null` | - | None | Unsafe | - |
| Function | `SetEntryValue` | `SetEntryValue(key: string, source: string, context: string, localeId: string, text: string): null` | - | None | Unsafe | - |
| Function | `SetIsExemptFromUGCAnalytics` | `SetIsExemptFromUGCAnalytics(value: bool): null` | - | RobloxScriptSecurity | Unsafe | - |

### LocalScript

- Superclass: `Script`
- MemoryCategory: `Script`
- Tags: `-`
- Member count: 0


### LocalStorageService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `Flush` | `Flush(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetItem` | `GetItem(key: string): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetItem` | `SetItem(key: string, value: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `WhenLoaded` | `WhenLoaded(callback: Function): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ItemWasSet` | `ItemWasSet(key: string, value: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `StoreWasCleared` | `StoreWasCleared()` | - | RobloxScriptSecurity | Unsafe | - |

### LodDataEntity

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `EntityLodEnabled` | `EntityLodEnabled: bool` | Data | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |

### LodDataService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### LoginService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `Logout` | `Logout(): null` | - | RobloxSecurity | Unsafe | - |
| Function | `PromptLogin` | `PromptLogin(): null` | - | RobloxSecurity | Unsafe | - |
| Event | `LoginFailed` | `LoginFailed(loginError: string)` | - | RobloxSecurity | Unsafe | - |
| Event | `LoginSucceeded` | `LoginSucceeded(username: string)` | - | RobloxSecurity | Unsafe | - |

### LogService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 12

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `ClearOutput` | `ClearOutput(): null` | - | None | Unsafe | - |
| Function | `ExecuteScript` | `ExecuteScript(source: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetHttpResultHistory` | `GetHttpResultHistory(): Array` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetLogHistory` | `GetLogHistory(): Array` | - | None | Unsafe | - |
| Function | `RequestHttpResultApproved` | `RequestHttpResultApproved(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RequestServerHttpResult` | `RequestServerHttpResult(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RequestServerOutput` | `RequestServerOutput(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `HttpResultOut` | `HttpResultOut(httpResult: Dictionary)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `MessageOut` | `MessageOut(message: string, messageType: MessageType)` | - | None | Unsafe | - |
| Event | `OnHttpResultApproved` | `OnHttpResultApproved(isApproved: bool)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ServerHttpResultOut` | `ServerHttpResultOut(httpResult: Dictionary)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ServerMessageOut` | `ServerMessageOut(message: string, messageType: MessageType, timestamp: double)` | - | RobloxScriptSecurity | Unsafe | - |

### LSPFileSyncService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### LuaSettings

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Settings`
- Member count: 0


### LuaSourceContainer

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotBrowsable`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CurrentEditor` | `CurrentEditor: Instance` | Data | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `RuntimeSource` | `RuntimeSource: string` | Data | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | NotReplicated |

### LuauScriptAnalyzerService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### LuaWebService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### ManualGlue

- Superclass: `ManualSurfaceJointInstance`
- MemoryCategory: `PhysicsParts`
- Tags: `Deprecated`
- Member count: 0


### ManualSurfaceJointInstance

- Superclass: `JointInstance`
- MemoryCategory: `PhysicsParts`
- Tags: `NotCreatable, Deprecated`
- Member count: 0


### ManualWeld

- Superclass: `ManualSurfaceJointInstance`
- MemoryCategory: `PhysicsParts`
- Tags: `Deprecated`
- Member count: 0


### MarkerCurve

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Length` | `Length: int` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `GetMarkerAtIndex` | `GetMarkerAtIndex(index: int): Dictionary` | - | None | Unsafe | - |
| Function | `GetMarkers` | `GetMarkers(): Array` | - | None | Unsafe | - |
| Function | `InsertMarkerAtTime` | `InsertMarkerAtTime(time: float, marker: string): Array` | - | None | Unsafe | - |
| Function | `RemoveMarkerAtIndex` | `RemoveMarkerAtIndex(startingIndex: int, count: int = 1): int` | - | None | Unsafe | - |

### MarketplaceService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 61

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `PlayerCanMakePurchases` | `PlayerCanMakePurchases(player: Instance): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PrepareCollectiblesPurchase` | `PrepareCollectiblesPurchase(player: Instance, assetId: int64, collectibleItemId: string, collectibleItemInstanceId: string, collectibleProductId: string, expectedPrice: int): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PromptBundlePurchase` | `PromptBundlePurchase(player: Instance, bundleId: int64): null` | - | None | Unsafe | - |
| Function | `PromptCollectiblesPurchase` | `PromptCollectiblesPurchase(player: Instance, assetId: int64, collectibleItemId: string, collectibleItemInstanceId: string, collectibleProductId: string, expectedPrice: int): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PromptGamePassPurchase` | `PromptGamePassPurchase(player: Instance, gamePassId: int64): null` | - | None | Unsafe | - |
| Function | `PromptNativePurchase` | `PromptNativePurchase(player: Instance, productId: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PromptNativePurchaseWithLocalPlayer` | `PromptNativePurchaseWithLocalPlayer(productId: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PromptPremiumPurchase` | `PromptPremiumPurchase(player: Instance): null` | - | None | Unsafe | - |
| Function | `PromptProductPurchase` | `PromptProductPurchase(player: Instance, productId: int64, equipIfPurchased: bool = true, currencyType: CurrencyType = Default): null` | - | None | Unsafe | - |
| Function | `PromptPurchase` | `PromptPurchase(player: Instance, assetId: int64, equipIfPurchased: bool = true, currencyType: CurrencyType = Default): null` | - | None | Unsafe | - |
| Function | `PromptRobloxPurchase` | `PromptRobloxPurchase(assetId: int64, equipIfPurchased: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PromptSubscriptionCancellation` | `PromptSubscriptionCancellation(player: Instance, subscriptionId: int64): null` | - | None | Unsafe | Deprecated |
| Function | `PromptSubscriptionPurchase` | `PromptSubscriptionPurchase(player: Instance, subscriptionId: int64): null` | - | None | Unsafe | Deprecated |
| Function | `PromptThirdPartyPurchase` | `PromptThirdPartyPurchase(player: Instance, productId: string): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `ReportAssetSale` | `ReportAssetSale(assetId: string, robuxAmount: int): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ReportRobuxUpsellStarted` | `ReportRobuxUpsellStarted(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalAssetTypePurchased` | `SignalAssetTypePurchased(player: Instance, assetType: AssetType): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalClientPurchaseSuccess` | `SignalClientPurchaseSuccess(ticket: string, playerId: int64, productId: int64): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalMockPurchasePremium` | `SignalMockPurchasePremium(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalPromptBundlePurchaseFinished` | `SignalPromptBundlePurchaseFinished(player: Instance, bundleId: int64, success: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalPromptGamePassPurchaseFinished` | `SignalPromptGamePassPurchaseFinished(player: Instance, gamePassId: int64, success: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalPromptPremiumPurchaseFinished` | `SignalPromptPremiumPurchaseFinished(didTryPurchasing: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalPromptProductPurchaseFinished` | `SignalPromptProductPurchaseFinished(userId: int64, productId: int64, success: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalPromptPurchaseFinished` | `SignalPromptPurchaseFinished(player: Instance, assetId: int64, success: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalPromptSubscriptionCancellationFinished` | `SignalPromptSubscriptionCancellationFinished(player: Instance, subscriptionId: int64, wasCanceled: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalPromptSubscriptionPurchaseFinished` | `SignalPromptSubscriptionPurchaseFinished(player: Instance, subscriptionId: int64, wasPurchased: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SignalServerLuaDialogClosed` | `SignalServerLuaDialogClosed(value: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetDeveloperProductsAsync` | `GetDeveloperProductsAsync(): Instance` | - | None | Unsafe | Yields |
| Function | `GetProductInfo` | `GetProductInfo(assetId: int64, infoType: InfoType = Asset): Dictionary` | - | None | Unsafe | Yields |
| Function | `GetRobuxBalance` | `GetRobuxBalance(): int` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `IsPlayerSubscribed` | `IsPlayerSubscribed(player: Instance, subscriptionId: int64): bool` | - | None | Unsafe | Yields, Deprecated |
| Function | `PerformPurchase` | `PerformPurchase(infoType: InfoType, productId: int64, expectedPrice: int, requestId: string, isRobloxPurchase: bool, collectibleItemId: string = , collectibleProductId: string = , idempotencyKey: string = , purchaseAuthToken: string = ): Dictionary` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `PerformPurchaseV2` | `PerformPurchaseV2(infoType: InfoType, productId: int64, expectedPrice: int, requestId: string, isRobloxPurchase: bool, collectiblesProductDetails: Dictionary): Dictionary` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `PlayerOwnsAsset` | `PlayerOwnsAsset(player: Instance, assetId: int64): bool` | - | None | Unsafe | Yields |
| Function | `PlayerOwnsBundle` | `PlayerOwnsBundle(player: Player, bundleId: int64): bool` | - | None | Unsafe | Yields |
| Function | `UserOwnsGamePassAsync` | `UserOwnsGamePassAsync(userId: int64, gamePassId: int64): bool` | - | None | Unsafe | Yields |
| Event | `ClientLuaDialogRequested` | `ClientLuaDialogRequested(arguments: Tuple)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ClientPurchaseSuccess` | `ClientPurchaseSuccess(ticket: string, playerId: int64, productId: int64)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `NativePurchaseFinished` | `NativePurchaseFinished(player: Instance, productId: string, wasPurchased: bool)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `NativePurchaseFinishedWithLocalPlayer` | `NativePurchaseFinishedWithLocalPlayer(productId: string, wasPurchased: bool)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `PrepareCollectiblesPurchaseRequested` | `PrepareCollectiblesPurchaseRequested(player: Instance, assetId: int64, collectibleItemId: string, collectibleItemInstanceId: string, collectibleProductId: string, expectedPrice: int)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `PromptBundlePurchaseFinished` | `PromptBundlePurchaseFinished(player: Instance, bundleId: int64, wasPurchased: bool)` | - | None | Unsafe | - |
| Event | `PromptBundlePurchaseRequested` | `PromptBundlePurchaseRequested(player: Instance, bundleId: int64)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `PromptCollectiblesPurchaseRequested` | `PromptCollectiblesPurchaseRequested(player: Instance, assetId: int64, collectibleItemId: string, collectibleItemInstanceId: string, collectibleProductId: string, expectedPrice: int, idempotencyKey: string, purchaseAuthToken: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `PromptGamePassPurchaseFinished` | `PromptGamePassPurchaseFinished(player: Instance, gamePassId: int64, wasPurchased: bool)` | - | None | Unsafe | - |
| Event | `PromptGamePassPurchaseRequested` | `PromptGamePassPurchaseRequested(player: Instance, gamePassId: int64)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `PromptPremiumPurchaseFinished` | `PromptPremiumPurchaseFinished()` | - | None | Unsafe | - |
| Event | `PromptPremiumPurchaseRequested` | `PromptPremiumPurchaseRequested(player: Instance)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `PromptProductPurchaseFinished` | `PromptProductPurchaseFinished(userId: int64, productId: int64, isPurchased: bool)` | - | None | Unsafe | - |
| Event | `PromptProductPurchaseRequested` | `PromptProductPurchaseRequested(player: Instance, productId: int64, equipIfPurchased: bool, currencyType: CurrencyType)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `PromptPurchaseFinished` | `PromptPurchaseFinished(player: Instance, assetId: int64, isPurchased: bool)` | - | None | Unsafe | - |
| Event | `PromptPurchaseRequested` | `PromptPurchaseRequested(player: Instance, assetId: int64, equipIfPurchased: bool, currencyType: CurrencyType)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `PromptPurchaseRequestedV2` | `PromptPurchaseRequestedV2(player: Instance, assetId: int64, equipIfPurchased: bool, currencyType: CurrencyType, idempotencyKey: string, purchaseAuthToken: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `PromptRobloxPurchaseRequested` | `PromptRobloxPurchaseRequested(assetId: int64, equipIfPurchased: bool)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `PromptSubscriptionCancellationFinished` | `PromptSubscriptionCancellationFinished(player: Instance, subscriptionId: int64, wasCanceled: bool)` | - | None | Unsafe | Deprecated |
| Event | `PromptSubscriptionCancellationRequested` | `PromptSubscriptionCancellationRequested(player: Instance, subscriptionId: int64)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `PromptSubscriptionPurchaseFinished` | `PromptSubscriptionPurchaseFinished(player: Instance, subscriptionId: int64, wasPurchased: bool)` | - | None | Unsafe | Deprecated |
| Event | `PromptSubscriptionPurchaseRequested` | `PromptSubscriptionPurchaseRequested(player: Instance, subscriptionId: int64)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ServerPurchaseVerification` | `ServerPurchaseVerification(serverResponseTable: Dictionary)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ThirdPartyPurchaseFinished` | `ThirdPartyPurchaseFinished(player: Instance, productId: string, receipt: string, wasPurchased: bool)` | - | LocalUserSecurity | Unsafe | - |
| Callback | `ProcessReceipt` | `ProcessReceipt(receiptInfo: Dictionary): ProductPurchaseDecision` | - | None | Unsafe | - |

### MaterialGenerationService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `StartSession` | `StartSession(): MaterialGenerationSession` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetAccountingBalanceAsync` | `GetAccountingBalanceAsync(): double` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `RefillAccountingBalanceAsync` | `RefillAccountingBalanceAsync(): double` | - | RobloxScriptSecurity | Unsafe | Yields |

### MaterialGenerationSession

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GenerateImagesAsync` | `GenerateImagesAsync(prompt: string, options: Dictionary): Tuple` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `GenerateMaterialMapsAsync` | `GenerateMaterialMapsAsync(imageId: string): Dictionary` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `UploadMaterialAsync` | `UploadMaterialAsync(imageId: string): Dictionary` | - | RobloxScriptSecurity | Unsafe | Yields |

### MaterialImportData

- Superclass: `BaseImportData`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `DiffuseFilePath` | `DiffuseFilePath: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `IsPbr` | `IsPbr: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `MetalnessFilePath` | `MetalnessFilePath: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `NormalFilePath` | `NormalFilePath: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `RoughnessFilePath` | `RoughnessFilePath: string` | Data | Read=None; Write=None | ReadSafe | - |

### MaterialService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 47

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AsphaltName` | `AsphaltName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `BasaltName` | `BasaltName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `BrickName` | `BrickName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `CardboardName` | `CardboardName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `CarpetName` | `CarpetName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `CeramicTilesName` | `CeramicTilesName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `ClayRoofTilesName` | `ClayRoofTilesName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `CobblestoneName` | `CobblestoneName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `ConcreteName` | `ConcreteName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `CorrodedMetalName` | `CorrodedMetalName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `CrackedLavaName` | `CrackedLavaName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `DiamondPlateName` | `DiamondPlateName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `FabricName` | `FabricName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `FoilName` | `FoilName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `GlacierName` | `GlacierName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `GraniteName` | `GraniteName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `GrassName` | `GrassName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `GroundName` | `GroundName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `IceName` | `IceName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `LeafyGrassName` | `LeafyGrassName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `LeatherName` | `LeatherName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `LimestoneName` | `LimestoneName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `MarbleName` | `MarbleName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `MetalName` | `MetalName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `MudName` | `MudName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `PavementName` | `PavementName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `PebbleName` | `PebbleName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `PlasterName` | `PlasterName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `PlasticName` | `PlasticName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `RockName` | `RockName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `RoofShinglesName` | `RoofShinglesName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `RubberName` | `RubberName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `SaltName` | `SaltName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `SandName` | `SandName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `SandstoneName` | `SandstoneName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `SlateName` | `SlateName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `SmoothPlasticName` | `SmoothPlasticName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `SnowName` | `SnowName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `Use2022Materials` | `Use2022Materials: bool` | Material Pack | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | NotReplicated |
| Property | `WoodName` | `WoodName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Property | `WoodPlanksName` | `WoodPlanksName: string` | Material Overrides | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | NotScriptable |
| Function | `GetBaseMaterialOverride` | `GetBaseMaterialOverride(material: Material): string` | - | None | Unsafe | - |
| Function | `GetMaterialOverrideChanged` | `GetMaterialOverrideChanged(material: Material): RBXScriptSignal` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetMaterialVariant` | `GetMaterialVariant(material: Material, name: string): MaterialVariant` | - | None | Unsafe | - |
| Function | `GetOverrideStatus` | `GetOverrideStatus(material: Material): PropertyStatus` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetBaseMaterialOverride` | `SetBaseMaterialOverride(material: Material, name: string): null` | - | None | Unsafe | - |
| Event | `OverrideStatusChanged` | `OverrideStatusChanged(material: Material)` | - | RobloxScriptSecurity | Unsafe | - |

### MaterialVariant

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `BaseMaterial` | `BaseMaterial: Material` | Appearance | Read=None; Write=PluginSecurity | ReadSafe | - |
| Property | `ColorMap` | `ColorMap: Content` | Appearance | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | - |
| Property | `CustomPhysicalProperties` | `CustomPhysicalProperties: PhysicalProperties` | Material | Read=None; Write=None | ReadSafe | - |
| Property | `MaterialPattern` | `MaterialPattern: MaterialPattern` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `MetalnessMap` | `MetalnessMap: Content` | Appearance | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | - |
| Property | `NormalMap` | `NormalMap: Content` | Appearance | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | - |
| Property | `RoughnessMap` | `RoughnessMap: Content` | Appearance | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | - |
| Property | `StudsPerTile` | `StudsPerTile: float` | Appearance | Read=None; Write=None | ReadSafe | - |

### MemoryStoreQueue

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `AddAsync` | `AddAsync(value: Variant, expiration: int64, priority: double = 0): null` | - | None | Unsafe | Yields |
| Function | `ReadAsync` | `ReadAsync(count: int, allOrNothing: bool = false, waitTimeout: double = -1): Tuple` | - | None | Unsafe | Yields |
| Function | `RemoveAsync` | `RemoveAsync(id: string): null` | - | None | Unsafe | Yields |

### MemoryStoreService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `Service`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetQueue` | `GetQueue(name: string, invisibilityTimeout: int = 30): MemoryStoreQueue` | - | None | Unsafe | - |
| Function | `GetSortedMap` | `GetSortedMap(name: string): MemoryStoreSortedMap` | - | None | Unsafe | - |

### MemoryStoreSortedMap

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetAsync` | `GetAsync(key: string): Variant` | - | None | Unsafe | Yields |
| Function | `GetRangeAsync` | `GetRangeAsync(direction: SortDirection, count: int, exclusiveLowerBound: string = , exclusiveUpperBound: string = ): Array` | - | None | Unsafe | Yields |
| Function | `RemoveAsync` | `RemoveAsync(key: string): null` | - | None | Unsafe | Yields |
| Function | `SetAsync` | `SetAsync(key: string, value: Variant, expiration: int64): bool` | - | None | Unsafe | Yields |
| Function | `UpdateAsync` | `UpdateAsync(key: string, transformFunction: Function, expiration: int64): Variant` | - | None | Unsafe | Yields |

### MemStorageConnection

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `Disconnect` | `Disconnect(): null` | - | PluginSecurity | Unsafe | - |

### MemStorageService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `Bind` | `Bind(key: string, callback: Function): MemStorageConnection` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `BindAndFire` | `BindAndFire(key: string, callback: Function): MemStorageConnection` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Call` | `Call(key: string, input: Variant): Variant` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Fire` | `Fire(key: string, value: string = ): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetItem` | `GetItem(key: string, defaultValue: string = ): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `HasItem` | `HasItem(key: string): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RemoveItem` | `RemoveItem(key: string): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetItem` | `SetItem(key: string, value: string = ): null` | - | RobloxScriptSecurity | Unsafe | - |

### MeshContentProvider

- Superclass: `CacheableContentProvider`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetContentMemoryData` | `GetContentMemoryData(): Dictionary` | - | RobloxScriptSecurity | Unsafe | - |

### MeshImportData

- Superclass: `BaseImportData`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 20

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Anchored` | `Anchored: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `CageManifold` | `CageManifold: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `CageMeshIntersectedPreview` | `CageMeshIntersectedPreview: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `CageMeshNotIntersected` | `CageMeshNotIntersected: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `CageNoOverlappingVertices` | `CageNoOverlappingVertices: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `CageNonManifoldPreview` | `CageNonManifoldPreview: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `CageOverlappingVerticesPreview` | `CageOverlappingVerticesPreview: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `CageUVMatched` | `CageUVMatched: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `CageUVMisMatchedPreview` | `CageUVMisMatchedPreview: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Dimensions` | `Dimensions: Vector3` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `DoubleSided` | `DoubleSided: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `IgnoreVertexColors` | `IgnoreVertexColors: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `IrrelevantCageModifiedPreview` | `IrrelevantCageModifiedPreview: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `MeshHoleDetectedPreview` | `MeshHoleDetectedPreview: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `MeshNoHoleDetected` | `MeshNoHoleDetected: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `NoIrrelevantCageModified` | `NoIrrelevantCageModified: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `NoOuterCageFarExtendedFromMesh` | `NoOuterCageFarExtendedFromMesh: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `OuterCageFarExtendedFromMeshPreview` | `OuterCageFarExtendedFromMeshPreview: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `PolygonCount` | `PolygonCount: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `UseImportedPivot` | `UseImportedPivot: bool` | Data | Read=None; Write=None | ReadSafe | - |

### MeshPart

- Superclass: `TriangleMeshPart`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `DoubleSided` | `DoubleSided: bool` | Appearance | Read=None; Write=PluginSecurity | ReadSafe | - |
| Property | `HasJointOffset` | `HasJointOffset: bool` | Appearance | Read=None; Write=NotAccessibleSecurity | ReadSafe | Hidden |
| Property | `HasSkinnedMesh` | `HasSkinnedMesh: bool` | Appearance | Read=None; Write=NotAccessibleSecurity | ReadSafe | Hidden |
| Property | `JointOffset` | `JointOffset: Vector3` | Data | Read=None; Write=NotAccessibleSecurity | ReadSafe | Hidden |
| Property | `MeshId` | `MeshId: Content` | Appearance | Read=None; Write=NotAccessibleSecurity | ReadSafe | - |
| Property | `RenderFidelity` | `RenderFidelity: RenderFidelity` | Appearance | Read=None; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `TextureID` | `TextureID: Content` | Appearance | Read=None; Write=None | ReadSafe | - |
| Function | `ApplyMesh` | `ApplyMesh(meshPart: Instance): null` | - | None | Unsafe | - |

### Message

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `Deprecated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Text` | `Text: string` | Appearance | Read=None; Write=None | ReadSafe | - |

### MessageBusConnection

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `Disconnect` | `Disconnect(): null` | - | RobloxScriptSecurity | Unsafe | - |

### MessageBusService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 13

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `Call` | `Call(key: string, input: Variant): Variant` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetLast` | `GetLast(mid: string): Variant` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetMessageId` | `GetMessageId(domainName: string, messageName: string): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetProtocolMethodRequestMessageId` | `GetProtocolMethodRequestMessageId(protocolName: string, methodName: string): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetProtocolMethodResponseMessageId` | `GetProtocolMethodResponseMessageId(protocolName: string, methodName: string): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `MakeRequest` | `MakeRequest(protocolName: string, methodName: string, message: Variant, callback: Function, customTelemetryData: Variant): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Publish` | `Publish(mid: string, params: Variant): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PublishProtocolMethodRequest` | `PublishProtocolMethodRequest(protocolName: string, methodName: string, message: Variant, customTelemetryData: Variant): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PublishProtocolMethodResponse` | `PublishProtocolMethodResponse(protocolName: string, methodName: string, message: Variant, responseCode: int, customTelemetryData: Variant): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetRequestHandler` | `SetRequestHandler(protocolName: string, methodName: string, callback: Function): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Subscribe` | `Subscribe(mid: string, callback: Function, once: bool, sticky: bool): Instance` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SubscribeToProtocolMethodRequest` | `SubscribeToProtocolMethodRequest(protocolName: string, methodName: string, callback: Function, once: bool, sticky: bool): Instance` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SubscribeToProtocolMethodResponse` | `SubscribeToProtocolMethodResponse(protocolName: string, methodName: string, callback: Function, once: bool, sticky: bool): Instance` | - | RobloxScriptSecurity | Unsafe | - |

### MessagingService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `PublishAsync` | `PublishAsync(topic: string, message: Variant): null` | - | None | Unsafe | Yields |
| Function | `SubscribeAsync` | `SubscribeAsync(topic: string, callback: Function): RBXScriptConnection` | - | None | Unsafe | Yields |

### MetaBreakpoint

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 18

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Condition` | `Condition: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `ContinueExecution` | `ContinueExecution: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `Enabled` | `Enabled: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `Id` | `Id: int` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `IsLogpoint` | `IsLogpoint: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Line` | `Line: int` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `LogMessage` | `LogMessage: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `RemoveOnHit` | `RemoveOnHit: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `Script` | `Script: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `Valid` | `Valid: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Function | `GetContextBreakpoints` | `GetContextBreakpoints(): Dictionary` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Remove` | `Remove(status: Function): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetChildBreakpointEnabledByScriptAndContext` | `SetChildBreakpointEnabledByScriptAndContext(script: string, contextGST: int, enabled: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetContextEnabled` | `SetContextEnabled(context: int, enabled: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetContinueExecution` | `SetContinueExecution(enabled: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetEnabled` | `SetEnabled(enabled: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetLine` | `SetLine(line: int, status: Function): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetRemoveOnHit` | `SetRemoveOnHit(enabled: bool): null` | - | RobloxScriptSecurity | Unsafe | - |

### MetaBreakpointContext

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 0


### MetaBreakpointManager

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `AddBreakpoint` | `AddBreakpoint(script: Instance, line: int, condition: Instance): Instance` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetBreakpointById` | `GetBreakpointById(metaBreakpointId: int): MetaBreakpoint` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RemoveBreakpointById` | `RemoveBreakpointById(metaBreakpointId: int): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `MetaBreakpointAdded` | `MetaBreakpointAdded(breakpoint: MetaBreakpoint)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `MetaBreakpointChanged` | `MetaBreakpointChanged(breakpoint: MetaBreakpoint)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `MetaBreakpointRemoved` | `MetaBreakpointRemoved(breakpoint: MetaBreakpoint)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `MetaBreakpointSetChanged` | `MetaBreakpointSetChanged(breakpoint: MetaBreakpoint, detail: Dictionary)` | - | RobloxScriptSecurity | Unsafe | - |

### Model

- Superclass: `PVInstance`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 26

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `LevelOfDetail` | `LevelOfDetail: ModelLevelOfDetail` | Appearance | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | - |
| Property | `ModelStreamingMode` | `ModelStreamingMode: ModelStreamingMode` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `PrimaryPart` | `PrimaryPart: BasePart` | Pivot | Read=None; Write=None | ReadSafe | - |
| Property | `Scale` | `Scale: float` | Pivot | Read=None; Write=None | ReadSafe | NotReplicated, NotScriptable |
| Property | `WorldPivot` | `WorldPivot: CFrame` | Pivot | Read=None; Write=None | ReadSafe | NotReplicated |
| Function | `AddPersistentPlayer` | `AddPersistentPlayer(playerInstance: Player = nil): null` | - | None | Unsafe | - |
| Function | `BreakJoints` | `BreakJoints(): null` | - | None | Unsafe | Deprecated |
| Function | `GetBoundingBox` | `GetBoundingBox(): Tuple` | - | None | Unsafe | - |
| Function | `GetExtentsSize` | `GetExtentsSize(): Vector3` | - | None | Unsafe | - |
| Function | `GetModelCFrame` | `GetModelCFrame(): CFrame` | - | None | Unsafe | Deprecated |
| Function | `GetModelSize` | `GetModelSize(): Vector3` | - | None | Unsafe | Deprecated |
| Function | `GetPersistentPlayers` | `GetPersistentPlayers(): Objects` | - | None | Unsafe | - |
| Function | `GetPrimaryPartCFrame` | `GetPrimaryPartCFrame(): CFrame` | - | None | Unsafe | Deprecated |
| Function | `GetScale` | `GetScale(): float` | - | None | Unsafe | - |
| Function | `MakeJoints` | `MakeJoints(): null` | - | None | Unsafe | Deprecated |
| Function | `MoveTo` | `MoveTo(position: Vector3): null` | - | None | Unsafe | - |
| Function | `RemovePersistentPlayer` | `RemovePersistentPlayer(playerInstance: Player = nil): null` | - | None | Unsafe | - |
| Function | `ResetOrientationToIdentity` | `ResetOrientationToIdentity(): null` | - | None | Unsafe | Deprecated |
| Function | `ScaleTo` | `ScaleTo(newScaleFactor: float): null` | - | None | Unsafe | - |
| Function | `SetIdentityOrientation` | `SetIdentityOrientation(): null` | - | None | Unsafe | Deprecated |
| Function | `SetPrimaryPartCFrame` | `SetPrimaryPartCFrame(cframe: CFrame): null` | - | None | Unsafe | Deprecated |
| Function | `TranslateBy` | `TranslateBy(delta: Vector3): null` | - | None | Unsafe | - |
| Function | `breakJoints` | `breakJoints(): null` | - | None | Unsafe | Deprecated |
| Function | `makeJoints` | `makeJoints(): null` | - | None | Unsafe | Deprecated |
| Function | `move` | `move(location: Vector3): null` | - | None | Unsafe | Deprecated |
| Function | `moveTo` | `moveTo(location: Vector3): null` | - | None | Unsafe | Deprecated |

### ModuleScript

- Superclass: `LuaSourceContainer`
- MemoryCategory: `Script`
- Tags: `-`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `LinkedSource` | `LinkedSource: Content` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Source` | `Source: ProtectedString` | Data | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | - |

### Motor

- Superclass: `JointInstance`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CurrentAngle` | `CurrentAngle: float` | Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `DesiredAngle` | `DesiredAngle: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `MaxVelocity` | `MaxVelocity: float` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `SetDesiredAngle` | `SetDesiredAngle(value: float): null` | - | None | Unsafe | - |

### Motor6D

- Superclass: `Motor`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ChildName` | `ChildName: string` | Animatable | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated, NotScriptable |
| Property | `ParentName` | `ParentName: string` | Animatable | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated, NotScriptable |
| Property | `Transform` | `Transform: CFrame` | Data | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |

### MotorFeature

- Superclass: `Feature`
- MemoryCategory: `Instances`
- Tags: `Deprecated`
- Member count: 0


### Mouse

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 24

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Hit` | `Hit: CFrame` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Icon` | `Icon: Content` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Origin` | `Origin: CFrame` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Target` | `Target: BasePart` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `TargetFilter` | `TargetFilter: Instance` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `TargetSurface` | `TargetSurface: NormalId` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `UnitRay` | `UnitRay: Ray` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `ViewSizeX` | `ViewSizeX: int` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `ViewSizeY` | `ViewSizeY: int` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `X` | `X: int` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Y` | `Y: int` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `hit` | `hit: CFrame` | Data | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated, Deprecated |
| Property | `target` | `target: BasePart` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated, Deprecated |
| Event | `Button1Down` | `Button1Down()` | - | None | Unsafe | - |
| Event | `Button1Up` | `Button1Up()` | - | None | Unsafe | - |
| Event | `Button2Down` | `Button2Down()` | - | None | Unsafe | - |
| Event | `Button2Up` | `Button2Up()` | - | None | Unsafe | - |
| Event | `Idle` | `Idle()` | - | None | Unsafe | - |
| Event | `KeyDown` | `KeyDown(key: string)` | - | None | Unsafe | Deprecated |
| Event | `KeyUp` | `KeyUp(key: string)` | - | None | Unsafe | Deprecated |
| Event | `Move` | `Move()` | - | None | Unsafe | - |
| Event | `WheelBackward` | `WheelBackward()` | - | None | Unsafe | - |
| Event | `WheelForward` | `WheelForward()` | - | None | Unsafe | - |
| Event | `keyDown` | `keyDown(key: string)` | - | None | Unsafe | Deprecated |

### MouseService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Event | `MouseEnterStudioViewport` | `MouseEnterStudioViewport()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `MouseLeaveStudioViewport` | `MouseLeaveStudioViewport()` | - | RobloxScriptSecurity | Unsafe | - |

### MultipleDocumentInterfaceInstance

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `FocusedDataModelSession` | `FocusedDataModelSession: Instance` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Event | `DataModelSessionEnded` | `DataModelSessionEnded(dataModelSession: Instance)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `DataModelSessionStarted` | `DataModelSessionStarted(dataModelSession: Instance)` | - | RobloxScriptSecurity | Unsafe | - |

### NegateOperation

- Superclass: `PartOperation`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### NetworkClient

- Superclass: `NetworkPeer`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Event | `ConnectionAccepted` | `ConnectionAccepted(peer: string, replicator: Instance)` | - | None | Unsafe | - |
| Event | `ConnectionFailed` | `ConnectionFailed(peer: string, code: int, reason: string)` | - | None | Unsafe | - |

### NetworkMarker

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotBrowsable`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Event | `Received` | `Received()` | - | None | Unsafe | - |

### NetworkPeer

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotBrowsable`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `SetOutgoingKBPSLimit` | `SetOutgoingKBPSLimit(limit: int): null` | - | PluginSecurity | Unsafe | - |

### NetworkReplicator

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetPlayer` | `GetPlayer(): Instance` | - | None | Unsafe | - |

### NetworkServer

- Superclass: `NetworkPeer`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `EncryptStringForPlayerId` | `EncryptStringForPlayerId(toEncrypt: string, playerId: int64): string` | - | None | Unsafe | - |

### NetworkSettings

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotBrowsable`
- Member count: 11

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `EmulatedTotalMemoryInMB` | `EmulatedTotalMemoryInMB: int` | Data | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `FreeMemoryMBytes` | `FreeMemoryMBytes: float` | Data | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `HttpProxyEnabled` | `HttpProxyEnabled: bool` | Proxy Settings | Read=None; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `HttpProxyURL` | `HttpProxyURL: string` | Proxy Settings | Read=None; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `IncomingReplicationLag` | `IncomingReplicationLag: double` | Diagnostics | Read=None; Write=None | ReadSafe | - |
| Property | `PrintJoinSizeBreakdown` | `PrintJoinSizeBreakdown: bool` | Diagnostics | Read=None; Write=None | ReadSafe | - |
| Property | `PrintPhysicsErrors` | `PrintPhysicsErrors: bool` | Diagnostics | Read=None; Write=None | ReadSafe | - |
| Property | `PrintStreamInstanceQuota` | `PrintStreamInstanceQuota: bool` | Diagnostics | Read=None; Write=None | ReadSafe | - |
| Property | `RandomizeJoinInstanceOrder` | `RandomizeJoinInstanceOrder: bool` | Advanced | Read=None; Write=None | ReadSafe | - |
| Property | `RenderStreamedRegions` | `RenderStreamedRegions: bool` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `ShowActiveAnimationAsset` | `ShowActiveAnimationAsset: bool` | Appearance | Read=None; Write=None | ReadSafe | - |

### NoCollisionConstraint

- Superclass: `Instance`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Enabled` | `Enabled: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `Part0` | `Part0: BasePart` | Parts | Read=None; Write=None | ReadSafe | - |
| Property | `Part1` | `Part1: BasePart` | Parts | Read=None; Write=None | ReadSafe | - |

### NonReplicatedCSGDictionaryService

- Superclass: `FlyweightService`
- MemoryCategory: `Instances`
- Tags: `Service`
- Member count: 0


### NotificationService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 15

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `IsConnected` | `IsConnected: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `IsLuaChatEnabled` | `IsLuaChatEnabled: bool` | Behavior | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `IsLuaGameDetailsEnabled` | `IsLuaGameDetailsEnabled: bool` | Behavior | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | ReadOnly, NotReplicated |
| Property | `SelectedTheme` | `SelectedTheme: string` | Behavior | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | NotReplicated |
| Function | `ActionEnabled` | `ActionEnabled(actionType: AppShellActionType): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ActionTaken` | `ActionTaken(actionType: AppShellActionType): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `CancelAllNotification` | `CancelAllNotification(userId: int64): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `CancelNotification` | `CancelNotification(userId: int64, alertId: int): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `ScheduleNotification` | `ScheduleNotification(userId: int64, alertId: int, alertMsg: string, minutesToFire: int): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `SwitchedToAppShellFeature` | `SwitchedToAppShellFeature(appShellFeature: AppShellFeature): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetScheduledNotifications` | `GetScheduledNotifications(userId: int64): Array` | - | LocalUserSecurity | Unsafe | Yields |
| Event | `Roblox17sConnectionChanged` | `Roblox17sConnectionChanged(connectionName: string, connectionState: ConnectionState, namespaceSequenceNumbers: string)` | - | None | Unsafe | - |
| Event | `Roblox17sEventReceived` | `Roblox17sEventReceived(eventData: Map)` | - | None | Unsafe | - |
| Event | `RobloxConnectionChanged` | `RobloxConnectionChanged(connectionName: string, connectionState: ConnectionState, sequenceNumber: string, namespaceSequenceNumbers: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `RobloxEventReceived` | `RobloxEventReceived(eventData: Map)` | - | RobloxScriptSecurity | Unsafe | - |

### NumberPose

- Superclass: `PoseBase`
- MemoryCategory: `Animation`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Value` | `Value: double` | Data | Read=None; Write=None | ReadSafe | - |

### NumberValue

- Superclass: `ValueBase`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Value` | `Value: double` | Data | Read=None; Write=None | ReadSafe | - |
| Event | `Changed` | `Changed(value: double)` | - | None | Unsafe | - |
| Event | `changed` | `changed(value: double)` | - | None | Unsafe | Deprecated |

### ObjectValue

- Superclass: `ValueBase`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Value` | `Value: Instance` | Data | Read=None; Write=None | ReadSafe | - |
| Event | `Changed` | `Changed(value: Instance)` | - | None | Unsafe | - |
| Event | `changed` | `changed(value: Instance)` | - | None | Unsafe | Deprecated |

### OmniRecommendationsService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `ClearSessionId` | `ClearSessionId(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetSessionId` | `GetSessionId(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `MakeRequest` | `MakeRequest(nextPageToken: string): HttpRequest` | - | RobloxScriptSecurity | Unsafe | - |

### OpenCloudApiV1

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `CreateModel` | `CreateModel(name: string): OpenCloudModel` | - | None | Unsafe | CustomLuaState |
| Function | `CreateUserNotificationAsync` | `CreateUserNotificationAsync(user: string, userNotification: OpenCloudModel): OpenCloudModel` | - | None | Unsafe | Yields |

### OpenCloudService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetApiV1` | `GetApiV1(): OpenCloudApiV1` | - | None | Unsafe | - |

### OrderedDataStore

- Superclass: `GlobalDataStore`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetSortedAsync` | `GetSortedAsync(ascending: bool, pagesize: int, minValue: Variant, maxValue: Variant): Instance` | - | None | Unsafe | Yields |

### OutfitPages

- Superclass: `Pages`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 0


### PackageLink

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotBrowsable`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AutoUpdate` | `AutoUpdate: bool` | Link | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `Creator` | `Creator: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated, NotScriptable |
| Property | `PackageAssetName` | `PackageAssetName: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated, NotScriptable |
| Property | `PackageId` | `PackageId: Content` | Link | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `PermissionLevel` | `PermissionLevel: PackagePermission` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated, NotScriptable |
| Property | `Status` | `Status: string` | Link | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | ReadOnly, NotReplicated |
| Property | `VersionNumber` | `VersionNumber: int64` | Link | Read=None; Write=NotAccessibleSecurity | ReadSafe | NotReplicated |

### PackageService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### PackageUIService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `ConvertToPackageUpload` | `ConvertToPackageUpload(uploadUrl: string, cloneInstances: Objects, originalInstances: Objects): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetPackageInfo` | `GetPackageInfo(packageAssetId: int64): Dictionary` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `PublishPackage` | `PublishPackage(packageInstance: Instance): null` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `SetPackageVersion` | `SetPackageVersion(packageInstance: Instance, versionNumber: int64): Instance` | - | RobloxScriptSecurity | Unsafe | Yields |
| Event | `OnConvertToPackageResult` | `OnConvertToPackageResult(isSuccessful: bool, errorMessage: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `OnOpenConvertToPackagePlugin` | `OnOpenConvertToPackagePlugin(instances: Objects, name: string, cloneInstances: Objects)` | - | RobloxScriptSecurity | Unsafe | - |

### Pages

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `IsFinished` | `IsFinished: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `GetCurrentPage` | `GetCurrentPage(): Array` | - | None | Unsafe | - |
| Function | `AdvanceToNextPageAsync` | `AdvanceToNextPageAsync(): null` | - | None | Unsafe | Yields |

### Pants

- Superclass: `Clothing`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `PantsTemplate` | `PantsTemplate: Content` | Appearance | Read=None; Write=None | ReadSafe | - |

### ParabolaAdornment

- Superclass: `PVAdornment`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `A` | `A: float` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `B` | `B: float` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `C` | `C: float` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `Range` | `Range: float` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `Thickness` | `Thickness: float` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Function | `FindPartOnParabola` | `FindPartOnParabola(ignoreDescendentsTable: Objects): Tuple` | - | RobloxScriptSecurity | Unsafe | - |

### Part

- Superclass: `FormFactorPart`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Shape` | `Shape: PartType` | Part | Read=None; Write=None | ReadSafe | NotReplicated |

### PartAdornment

- Superclass: `GuiBase3d`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Adornee` | `Adornee: BasePart` | Data | Read=None; Write=None | ReadSafe | - |

### ParticleEmitter

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 37

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Acceleration` | `Acceleration: Vector3` | Motion | Read=None; Write=None | ReadSafe | - |
| Property | `Brightness` | `Brightness: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Color` | `Color: ColorSequence` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Drag` | `Drag: float` | Particles | Read=None; Write=None | ReadSafe | - |
| Property | `EmissionDirection` | `EmissionDirection: NormalId` | Emission | Read=None; Write=None | ReadSafe | - |
| Property | `Enabled` | `Enabled: bool` | Emission | Read=None; Write=None | ReadSafe | - |
| Property | `FlipbookFramerate` | `FlipbookFramerate: NumberRange` | Flipbook | Read=None; Write=None | ReadSafe | - |
| Property | `FlipbookIncompatible` | `FlipbookIncompatible: string` | Flipbook | Read=None; Write=None | ReadSafe | - |
| Property | `FlipbookLayout` | `FlipbookLayout: ParticleFlipbookLayout` | Flipbook | Read=None; Write=None | ReadSafe | - |
| Property | `FlipbookMode` | `FlipbookMode: ParticleFlipbookMode` | Flipbook | Read=None; Write=None | ReadSafe | - |
| Property | `FlipbookStartRandom` | `FlipbookStartRandom: bool` | Flipbook | Read=None; Write=None | ReadSafe | - |
| Property | `Lifetime` | `Lifetime: NumberRange` | Emission | Read=None; Write=None | ReadSafe | - |
| Property | `LightEmission` | `LightEmission: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `LightInfluence` | `LightInfluence: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `LockedToPart` | `LockedToPart: bool` | Particles | Read=None; Write=None | ReadSafe | - |
| Property | `Orientation` | `Orientation: ParticleOrientation` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Rate` | `Rate: float` | Emission | Read=None; Write=None | ReadSafe | - |
| Property | `RotSpeed` | `RotSpeed: NumberRange` | Emission | Read=None; Write=None | ReadSafe | - |
| Property | `Rotation` | `Rotation: NumberRange` | Emission | Read=None; Write=None | ReadSafe | - |
| Property | `Shape` | `Shape: ParticleEmitterShape` | EmitterShape | Read=None; Write=None | ReadSafe | - |
| Property | `ShapeInOut` | `ShapeInOut: ParticleEmitterShapeInOut` | EmitterShape | Read=None; Write=None | ReadSafe | - |
| Property | `ShapePartial` | `ShapePartial: float` | EmitterShape | Read=None; Write=None | ReadSafe | - |
| Property | `ShapeStyle` | `ShapeStyle: ParticleEmitterShapeStyle` | EmitterShape | Read=None; Write=None | ReadSafe | - |
| Property | `Size` | `Size: NumberSequence` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Speed` | `Speed: NumberRange` | Emission | Read=None; Write=None | ReadSafe | - |
| Property | `SpreadAngle` | `SpreadAngle: Vector2` | Emission | Read=None; Write=None | ReadSafe | - |
| Property | `Squash` | `Squash: NumberSequence` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Texture` | `Texture: Content` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `TimeScale` | `TimeScale: float` | Particles | Read=None; Write=None | ReadSafe | - |
| Property | `Transparency` | `Transparency: NumberSequence` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `VelocityInheritance` | `VelocityInheritance: float` | Particles | Read=None; Write=None | ReadSafe | - |
| Property | `VelocitySpread` | `VelocitySpread: float` | Emission | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Property | `WindAffectsDrag` | `WindAffectsDrag: bool` | Particles | Read=None; Write=None | ReadSafe | - |
| Property | `ZOffset` | `ZOffset: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Function | `Clear` | `Clear(): null` | - | None | Unsafe | - |
| Function | `Emit` | `Emit(particleCount: int = 16): null` | - | None | Unsafe | - |
| Function | `FastForward` | `FastForward(numFrames: int): null` | - | RobloxScriptSecurity | Unsafe | - |

### PartOperation

- Superclass: `TriangleMeshPart`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `RenderFidelity` | `RenderFidelity: RenderFidelity` | Appearance | Read=None; Write=PluginSecurity | ReadSafe | - |
| Property | `SmoothingAngle` | `SmoothingAngle: float` | Appearance | Read=None; Write=PluginSecurity | ReadSafe | - |
| Property | `TriangleCount` | `TriangleCount: int` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `UsePartColor` | `UsePartColor: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `SubstituteGeometry` | `SubstituteGeometry(source: Instance): null` | - | None | Unsafe | - |

### PartOperationAsset

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### PatchBundlerFileWatch

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### PatchMapping

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `FlattenTree` | `FlattenTree: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `PatchId` | `PatchId: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `TargetPath` | `TargetPath: string` | Data | Read=None; Write=None | ReadSafe | - |

### Path

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Status` | `Status: PathStatus` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `GetPointCoordinates` | `GetPointCoordinates(): Array` | - | None | Unsafe | Deprecated |
| Function | `GetWaypoints` | `GetWaypoints(): Array` | - | None | Unsafe | - |
| Function | `CheckOcclusionAsync` | `CheckOcclusionAsync(start: int): int` | - | None | Unsafe | Yields |
| Function | `ComputeAsync` | `ComputeAsync(start: Vector3, finish: Vector3): null` | - | None | Unsafe | Yields |
| Event | `Blocked` | `Blocked(blockedWaypointIdx: int)` | - | None | Unsafe | - |
| Event | `Unblocked` | `Unblocked(unblockedWaypointIdx: int)` | - | None | Unsafe | - |

### PathfindingLink

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Attachment0` | `Attachment0: Attachment` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Attachment1` | `Attachment1: Attachment` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `IsBidirectional` | `IsBidirectional: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Label` | `Label: string` | Data | Read=None; Write=None | ReadSafe | - |

### PathfindingModifier

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Label` | `Label: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `PassThrough` | `PassThrough: bool` | Data | Read=None; Write=None | ReadSafe | - |

### PathfindingService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `EmptyCutoff` | `EmptyCutoff: float` | Data | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Function | `CreatePath` | `CreatePath(agentParameters: Dictionary = nil): Instance` | - | None | Unsafe | - |
| Function | `ComputeRawPathAsync` | `ComputeRawPathAsync(start: Vector3, finish: Vector3, maxDistance: float): Instance` | - | None | Unsafe | Yields, Deprecated |
| Function | `ComputeSmoothPathAsync` | `ComputeSmoothPathAsync(start: Vector3, finish: Vector3, maxDistance: float): Instance` | - | None | Unsafe | Yields, Deprecated |
| Function | `FindPathAsync` | `FindPathAsync(start: Vector3, finish: Vector3): Instance` | - | None | Unsafe | Yields |

### PausedState

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AllThreadsPaused` | `AllThreadsPaused: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Reason` | `Reason: DebuggerPauseReason` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `ThreadId` | `ThreadId: int` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |

### PausedStateBreakpoint

- Superclass: `PausedState`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Breakpoint` | `Breakpoint: Breakpoint` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |

### PausedStateException

- Superclass: `PausedState`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ExceptionText` | `ExceptionText: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |

### PermissionsService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetIsThirdPartyAssetAllowed` | `GetIsThirdPartyAssetAllowed(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetIsThirdPartyPurchaseAllowed` | `GetIsThirdPartyPurchaseAllowed(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetIsThirdPartyTeleportAllowed` | `GetIsThirdPartyTeleportAllowed(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetPermissions` | `GetPermissions(assetId: string): Array` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetPermissions` | `SetPermissions(assetId: string, permissions: Array): null` | - | RobloxScriptSecurity | Unsafe | - |

### PhysicsService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 17

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `CollisionGroupContainsPart` | `CollisionGroupContainsPart(name: string, part: BasePart): bool` | - | None | Unsafe | Deprecated |
| Function | `CollisionGroupSetCollidable` | `CollisionGroupSetCollidable(name1: string, name2: string, collidable: bool): null` | - | None | Unsafe | - |
| Function | `CollisionGroupsAreCollidable` | `CollisionGroupsAreCollidable(name1: string, name2: string): bool` | - | None | Unsafe | - |
| Function | `CreateCollisionGroup` | `CreateCollisionGroup(name: string): int` | - | None | Unsafe | Deprecated |
| Function | `GetCollisionGroupId` | `GetCollisionGroupId(name: string): int` | - | None | Unsafe | Deprecated |
| Function | `GetCollisionGroupName` | `GetCollisionGroupName(name: int): string` | - | None | Unsafe | Deprecated |
| Function | `GetCollisionGroups` | `GetCollisionGroups(): Array` | - | None | Unsafe | Deprecated |
| Function | `GetMaxCollisionGroups` | `GetMaxCollisionGroups(): int` | - | None | Unsafe | - |
| Function | `GetRegisteredCollisionGroups` | `GetRegisteredCollisionGroups(): Array` | - | None | Unsafe | - |
| Function | `IkSolve` | `IkSolve(part: BasePart, target: CFrame, translateStiffness: float, rotateStiffness: float): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsCollisionGroupRegistered` | `IsCollisionGroupRegistered(name: string): bool` | - | None | Unsafe | - |
| Function | `LocalIkSolve` | `LocalIkSolve(part: BasePart, target: CFrame, translateStiffness: float, rotateStiffness: float): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `RegisterCollisionGroup` | `RegisterCollisionGroup(name: string): null` | - | None | Unsafe | - |
| Function | `RemoveCollisionGroup` | `RemoveCollisionGroup(name: string): null` | - | None | Unsafe | Deprecated |
| Function | `RenameCollisionGroup` | `RenameCollisionGroup(from: string, to: string): null` | - | None | Unsafe | - |
| Function | `SetPartCollisionGroup` | `SetPartCollisionGroup(part: BasePart, name: string): null` | - | None | Unsafe | Deprecated |
| Function | `UnregisterCollisionGroup` | `UnregisterCollisionGroup(name: string): null` | - | None | Unsafe | - |

### PhysicsSettings

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Settings`
- Member count: 36

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AllowSleep` | `AllowSleep: bool` | Performance | Read=None; Write=None | ReadSafe | - |
| Property | `AreAnchorsShown` | `AreAnchorsShown: bool` | Display | Read=None; Write=None | ReadSafe | - |
| Property | `AreAssembliesShown` | `AreAssembliesShown: bool` | Display | Read=None; Write=None | ReadSafe | - |
| Property | `AreAssemblyCentersOfMassShown` | `AreAssemblyCentersOfMassShown: bool` | Display | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `AreAwakePartsHighlighted` | `AreAwakePartsHighlighted: bool` | Display | Read=None; Write=None | ReadSafe | - |
| Property | `AreBodyTypesShown` | `AreBodyTypesShown: bool` | Display | Read=None; Write=None | ReadSafe | - |
| Property | `AreCollisionCostsShown` | `AreCollisionCostsShown: bool` | Display | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `AreConstraintForcesShownForSelectedOrHoveredInstances` | `AreConstraintForcesShownForSelectedOrHoveredInstances: bool` | Display | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `AreConstraintTorquesShownForSelectedOrHoveredInstances` | `AreConstraintTorquesShownForSelectedOrHoveredInstances: bool` | Display | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `AreContactForcesShownForSelectedOrHoveredAssemblies` | `AreContactForcesShownForSelectedOrHoveredAssemblies: bool` | Display | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `AreContactIslandsShown` | `AreContactIslandsShown: bool` | Display | Read=None; Write=None | ReadSafe | - |
| Property | `AreContactPointsShown` | `AreContactPointsShown: bool` | Display | Read=None; Write=None | ReadSafe | - |
| Property | `AreJointCoordinatesShown` | `AreJointCoordinatesShown: bool` | Display | Read=None; Write=None | ReadSafe | - |
| Property | `AreMagnitudesShownForDrawnForcesAndTorques` | `AreMagnitudesShownForDrawnForcesAndTorques: bool` | Display | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `AreMechanismsShown` | `AreMechanismsShown: bool` | Display | Read=None; Write=None | ReadSafe | - |
| Property | `AreModelCoordsShown` | `AreModelCoordsShown: bool` | Display | Read=None; Write=None | ReadSafe | - |
| Property | `AreOwnersShown` | `AreOwnersShown: bool` | Display | Read=None; Write=None | ReadSafe | - |
| Property | `ArePartCoordsShown` | `ArePartCoordsShown: bool` | Display | Read=None; Write=None | ReadSafe | - |
| Property | `AreRegionsShown` | `AreRegionsShown: bool` | Display | Read=None; Write=None | ReadSafe | - |
| Property | `AreSolverIslandsShown` | `AreSolverIslandsShown: bool` | Display | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `AreTerrainReplicationRegionsShown` | `AreTerrainReplicationRegionsShown: bool` | Display | Read=None; Write=None | ReadSafe | - |
| Property | `AreTimestepsShown` | `AreTimestepsShown: bool` | Display | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `AreUnalignedPartsShown` | `AreUnalignedPartsShown: bool` | Display | Read=None; Write=None | ReadSafe | - |
| Property | `AreWorldCoordsShown` | `AreWorldCoordsShown: bool` | Display | Read=None; Write=None | ReadSafe | - |
| Property | `DisableCSGv2` | `DisableCSGv2: bool` | Display | Read=None; Write=None | ReadSafe | - |
| Property | `DisableCSGv3ForPlugins` | `DisableCSGv3ForPlugins: bool` | Display | Read=None; Write=None | ReadSafe | - |
| Property | `ForceCSGv2` | `ForceCSGv2: bool` | Display | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `ForceDrawScale` | `ForceDrawScale: float` | Display | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `IsInterpolationThrottleShown` | `IsInterpolationThrottleShown: bool` | Display | Read=None; Write=None | ReadSafe | - |
| Property | `IsReceiveAgeShown` | `IsReceiveAgeShown: bool` | Display | Read=None; Write=None | ReadSafe | - |
| Property | `IsTreeShown` | `IsTreeShown: bool` | Display | Read=None; Write=None | ReadSafe | - |
| Property | `PhysicsEnvironmentalThrottle` | `PhysicsEnvironmentalThrottle: EnviromentalPhysicsThrottle` | Performance | Read=None; Write=None | ReadSafe | - |
| Property | `ShowDecompositionGeometry` | `ShowDecompositionGeometry: bool` | Display | Read=None; Write=None | ReadSafe | - |
| Property | `SolverConvergenceVisualizationMode` | `SolverConvergenceVisualizationMode: SolverConvergenceVisualizationMode` | Display | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `ThrottleAdjustTime` | `ThrottleAdjustTime: double` | Performance | Read=None; Write=None | ReadSafe | - |
| Property | `UseCSGv2` | `UseCSGv2: bool` | Display | Read=None; Write=None | ReadSafe | - |

### PitchShiftSoundEffect

- Superclass: `SoundEffect`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Octave` | `Octave: float` | State | Read=None; Write=None | ReadSafe | - |

### PlacesService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `StartPlaySolo` | `StartPlaySolo(): null` | - | RobloxScriptSecurity | Unsafe | - |

### PlaceStatsService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### Plane

- Superclass: `PlaneConstraint`
- MemoryCategory: `PhysicsParts`
- Tags: `Deprecated`
- Member count: 0


### PlaneConstraint

- Superclass: `Constraint`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 0


### Platform

- Superclass: `Part`
- MemoryCategory: `PhysicsParts`
- Tags: `NotCreatable`
- Member count: 0


### Player

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 109

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AccountAge` | `AccountAge: int` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `AppearanceDidLoad` | `AppearanceDidLoad: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated, Deprecated |
| Property | `AutoJumpEnabled` | `AutoJumpEnabled: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `CameraMaxZoomDistance` | `CameraMaxZoomDistance: float` | Camera | Read=None; Write=None | ReadSafe | - |
| Property | `CameraMinZoomDistance` | `CameraMinZoomDistance: float` | Camera | Read=None; Write=None | ReadSafe | - |
| Property | `CameraMode` | `CameraMode: CameraMode` | Camera | Read=None; Write=None | ReadSafe | - |
| Property | `CanLoadCharacterAppearance` | `CanLoadCharacterAppearance: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `Character` | `Character: Model` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `CharacterAppearance` | `CharacterAppearance: string` | Data | Read=None; Write=None | ReadSafe | NotBrowsable, Deprecated |
| Property | `CharacterAppearanceId` | `CharacterAppearanceId: int64` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ChatMode` | `ChatMode: ChatMode` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `DataComplexity` | `DataComplexity: int` | Data | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated, Deprecated |
| Property | `DataComplexityLimit` | `DataComplexityLimit: int` | Data | Read=LocalUserSecurity; Write=LocalUserSecurity | ReadSafe | Hidden, NotReplicated, Deprecated |
| Property | `DataReady` | `DataReady: bool` | Data | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated, Deprecated |
| Property | `DevCameraOcclusionMode` | `DevCameraOcclusionMode: DevCameraOcclusionMode` | Camera | Read=None; Write=None | ReadSafe | - |
| Property | `DevComputerCameraMode` | `DevComputerCameraMode: DevComputerCameraMovementMode` | Camera | Read=None; Write=None | ReadSafe | - |
| Property | `DevComputerMovementMode` | `DevComputerMovementMode: DevComputerMovementMode` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `DevEnableMouseLock` | `DevEnableMouseLock: bool` | Camera | Read=None; Write=None | ReadSafe | - |
| Property | `DevTouchCameraMode` | `DevTouchCameraMode: DevTouchCameraMovementMode` | Camera | Read=None; Write=None | ReadSafe | - |
| Property | `DevTouchMovementMode` | `DevTouchMovementMode: DevTouchMovementMode` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `DisplayName` | `DisplayName: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `FollowUserId` | `FollowUserId: int64` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `GameplayPaused` | `GameplayPaused: bool` | Behavior | Read=None; Write=NotAccessibleSecurity | ReadSafe | - |
| Property | `Guest` | `Guest: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `HasVerifiedBadge` | `HasVerifiedBadge: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `HealthDisplayDistance` | `HealthDisplayDistance: float` | Camera | Read=None; Write=None | ReadSafe | - |
| Property | `LocaleId` | `LocaleId: string` | Data | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `MaximumSimulationRadius` | `MaximumSimulationRadius: float` | Data | Read=LocalUserSecurity; Write=LocalUserSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `MembershipType` | `MembershipType: MembershipType` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `NameDisplayDistance` | `NameDisplayDistance: float` | Camera | Read=None; Write=None | ReadSafe | - |
| Property | `Neutral` | `Neutral: bool` | Team | Read=None; Write=None | ReadSafe | - |
| Property | `OsPlatform` | `OsPlatform: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `PlatformName` | `PlatformName: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `ReplicationFocus` | `ReplicationFocus: Instance` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `RespawnLocation` | `RespawnLocation: SpawnLocation` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `SimulationRadius` | `SimulationRadius: float` | Data | Read=LocalUserSecurity; Write=LocalUserSecurity | ReadSafe | Hidden |
| Property | `Team` | `Team: Team` | Team | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `TeamColor` | `TeamColor: BrickColor` | Team | Read=None; Write=None | ReadSafe | - |
| Property | `Teleported` | `Teleported: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `TeleportedIn` | `TeleportedIn: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `UnfilteredChat` | `UnfilteredChat: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `UserId` | `UserId: int64` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `VRDevice` | `VRDevice: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `VREnabled` | `VREnabled: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `userId` | `userId: int64` | Data | Read=None; Write=None | ReadSafe | Deprecated |
| Function | `AddToBlockList` | `AddToBlockList(userIds: Array): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ClearCharacterAppearance` | `ClearCharacterAppearance(): null` | - | None | Unsafe | - |
| Function | `DistanceFromCharacter` | `DistanceFromCharacter(point: Vector3): float` | - | None | Unsafe | - |
| Function | `GetFriendStatus` | `GetFriendStatus(player: Player): FriendStatus` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetGameSessionID` | `GetGameSessionID(): string` | - | RobloxSecurity | Unsafe | - |
| Function | `GetJoinData` | `GetJoinData(): Dictionary` | - | None | Unsafe | - |
| Function | `GetMouse` | `GetMouse(): Mouse` | - | None | Unsafe | - |
| Function | `GetNetworkPing` | `GetNetworkPing(): float` | - | None | Safe | - |
| Function | `GetUnder13` | `GetUnder13(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `HasAppearanceLoaded` | `HasAppearanceLoaded(): bool` | - | None | Unsafe | - |
| Function | `IsVerified` | `IsVerified(): bool` | - | None | Unsafe | - |
| Function | `Kick` | `Kick(message: string = ): null` | - | None | Unsafe | - |
| Function | `LoadBoolean` | `LoadBoolean(key: string): bool` | - | None | Unsafe | Deprecated |
| Function | `LoadCharacterAppearance` | `LoadCharacterAppearance(assetInstance: Instance): null` | - | None | Unsafe | Deprecated |
| Function | `LoadData` | `LoadData(): null` | - | LocalUserSecurity | Unsafe | Deprecated |
| Function | `LoadInstance` | `LoadInstance(key: string): Instance` | - | None | Unsafe | Deprecated |
| Function | `LoadNumber` | `LoadNumber(key: string): double` | - | None | Unsafe | Deprecated |
| Function | `LoadString` | `LoadString(key: string): string` | - | None | Unsafe | Deprecated |
| Function | `Move` | `Move(walkDirection: Vector3, relativeToCamera: bool = false): null` | - | None | Unsafe | - |
| Function | `RemoveCharacter` | `RemoveCharacter(): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `RequestFriendship` | `RequestFriendship(player: Player): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RevokeFriendship` | `RevokeFriendship(player: Player): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SaveBoolean` | `SaveBoolean(key: string, value: bool): null` | - | None | Unsafe | Deprecated |
| Function | `SaveData` | `SaveData(): null` | - | LocalUserSecurity | Unsafe | Deprecated |
| Function | `SaveInstance` | `SaveInstance(key: string, value: Instance): null` | - | None | Unsafe | Deprecated |
| Function | `SaveNumber` | `SaveNumber(key: string, value: double): null` | - | None | Unsafe | Deprecated |
| Function | `SaveString` | `SaveString(key: string, value: string): null` | - | None | Unsafe | Deprecated |
| Function | `SetAccountAge` | `SetAccountAge(accountAge: int): null` | - | PluginSecurity | Unsafe | - |
| Function | `SetCharacterAppearanceJson` | `SetCharacterAppearanceJson(jsonBlob: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetExperienceSettingsLocaleId` | `SetExperienceSettingsLocaleId(locale: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetMembershipType` | `SetMembershipType(membershipType: MembershipType): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetModerationAccessKey` | `SetModerationAccessKey(moderationAccessKey: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetSuperSafeChat` | `SetSuperSafeChat(value: bool): null` | - | PluginSecurity | Unsafe | - |
| Function | `SetUnder13` | `SetUnder13(value: bool): null` | - | RobloxSecurity | Unsafe | Deprecated |
| Function | `UpdatePlayerBlocked` | `UpdatePlayerBlocked(userId: int64, blocked: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `loadBoolean` | `loadBoolean(key: string): bool` | - | None | Unsafe | Deprecated |
| Function | `loadInstance` | `loadInstance(key: string): Instance` | - | None | Unsafe | Deprecated |
| Function | `loadNumber` | `loadNumber(key: string): double` | - | None | Unsafe | Deprecated |
| Function | `loadString` | `loadString(key: string): string` | - | None | Unsafe | Deprecated |
| Function | `saveBoolean` | `saveBoolean(key: string, value: bool): null` | - | None | Unsafe | Deprecated |
| Function | `saveInstance` | `saveInstance(key: string, value: Instance): null` | - | None | Unsafe | Deprecated |
| Function | `saveNumber` | `saveNumber(key: string, value: double): null` | - | None | Unsafe | Deprecated |
| Function | `saveString` | `saveString(key: string, value: string): null` | - | None | Unsafe | Deprecated |
| Function | `GetFriendsOnline` | `GetFriendsOnline(maxFriends: int = 200): Array` | - | None | Unsafe | Yields |
| Function | `GetRankInGroup` | `GetRankInGroup(groupId: int64): int` | - | None | Unsafe | Yields |
| Function | `GetRoleInGroup` | `GetRoleInGroup(groupId: int64): string` | - | None | Unsafe | Yields |
| Function | `IsBestFriendsWith` | `IsBestFriendsWith(userId: int64): bool` | - | None | Unsafe | Yields, Deprecated |
| Function | `IsFriendsWith` | `IsFriendsWith(userId: int64): bool` | - | None | Unsafe | Yields |
| Function | `IsInGroup` | `IsInGroup(groupId: int64): bool` | - | None | Unsafe | Yields |
| Function | `LoadCharacter` | `LoadCharacter(): null` | - | None | Unsafe | Yields |
| Function | `LoadCharacterBlocking` | `LoadCharacterBlocking(): null` | - | LocalUserSecurity | Unsafe | Yields |
| Function | `LoadCharacterWithHumanoidDescription` | `LoadCharacterWithHumanoidDescription(humanoidDescription: HumanoidDescription): null` | - | None | Unsafe | Yields |
| Function | `RequestStreamAroundAsync` | `RequestStreamAroundAsync(position: Vector3, timeOut: double = 0): null` | - | None | Unsafe | Yields |
| Function | `WaitForDataReady` | `WaitForDataReady(): bool` | - | None | Unsafe | Yields, Deprecated |
| Function | `isFriendsWith` | `isFriendsWith(userId: int64): bool` | - | None | Unsafe | Yields, Deprecated |
| Function | `waitForDataReady` | `waitForDataReady(): bool` | - | None | Unsafe | Yields, Deprecated |
| Event | `CharacterAdded` | `CharacterAdded(character: Model)` | - | None | Unsafe | - |
| Event | `CharacterAppearanceLoaded` | `CharacterAppearanceLoaded(character: Model)` | - | None | Unsafe | - |
| Event | `CharacterRemoving` | `CharacterRemoving(character: Model)` | - | None | Unsafe | - |
| Event | `Chatted` | `Chatted(message: string, recipient: Player)` | - | None | Unsafe | - |
| Event | `FriendStatusChanged` | `FriendStatusChanged(player: Player, friendStatus: FriendStatus)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `Idled` | `Idled(time: double)` | - | None | Unsafe | - |
| Event | `OnTeleport` | `OnTeleport(teleportState: TeleportState, placeId: int64, spawnName: string)` | - | None | Unsafe | - |
| Event | `SimulationRadiusChanged` | `SimulationRadiusChanged(radius: float)` | - | LocalUserSecurity | Unsafe | - |

### PlayerEmulatorService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CustomPoliciesEnabled` | `CustomPoliciesEnabled: bool` | Behavior | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `EmulatedCountryCode` | `EmulatedCountryCode: string` | Behavior | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `EmulatedGameLocale` | `EmulatedGameLocale: string` | Behavior | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `PlayerEmulationEnabled` | `PlayerEmulationEnabled: bool` | Behavior | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `SerializedEmulatedPolicyInfo` | `SerializedEmulatedPolicyInfo: BinaryString` | Behavior | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | Hidden, NotReplicated |
| Function | `GetEmulatedPolicyInfo` | `GetEmulatedPolicyInfo(): Dictionary` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RegionCodeWillHaveAutomaticNonCustomPolicies` | `RegionCodeWillHaveAutomaticNonCustomPolicies(regionCode: string): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetEmulatedPolicyInfo` | `SetEmulatedPolicyInfo(emulatedPolicyInfo: Dictionary): null` | - | RobloxScriptSecurity | Unsafe | - |

### PlayerGui

- Superclass: `BasePlayerGui`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, PlayerReplicated`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CurrentScreenOrientation` | `CurrentScreenOrientation: ScreenOrientation` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `ScreenOrientation` | `ScreenOrientation: ScreenOrientation` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `SelectionImageObject` | `SelectionImageObject: GuiObject` | Appearance | Read=None; Write=None | ReadSafe | - |
| Function | `GetTopbarTransparency` | `GetTopbarTransparency(): float` | - | None | Unsafe | Deprecated |
| Function | `SetTopbarTransparency` | `SetTopbarTransparency(transparency: float): null` | - | None | Unsafe | Deprecated |
| Event | `TopbarTransparencyChangedSignal` | `TopbarTransparencyChangedSignal(transparency: float)` | - | None | Unsafe | Deprecated |

### PlayerMouse

- Superclass: `Mouse`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 0


### Players

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 47

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `BubbleChat` | `BubbleChat: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `CharacterAutoLoads` | `CharacterAutoLoads: bool` | Behavior | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `ClassicChat` | `ClassicChat: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `LocalPlayer` | `LocalPlayer: Player` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `MaxPlayers` | `MaxPlayers: int` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `MaxPlayersInternal` | `MaxPlayersInternal: int` | Data | Read=LocalUserSecurity; Write=LocalUserSecurity | ReadSafe | Hidden |
| Property | `NumPlayers` | `NumPlayers: int` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated, Deprecated |
| Property | `PreferredPlayers` | `PreferredPlayers: int` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `PreferredPlayersInternal` | `PreferredPlayersInternal: int` | Data | Read=LocalUserSecurity; Write=LocalUserSecurity | ReadSafe | Hidden |
| Property | `RespawnTime` | `RespawnTime: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `UseStrafingAnimations` | `UseStrafingAnimations: bool` | Behavior | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `localPlayer` | `localPlayer: Player` | Data | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated, Deprecated |
| Property | `numPlayers` | `numPlayers: int` | Data | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated, Deprecated |
| Function | `Chat` | `Chat(message: string): null` | - | PluginSecurity | Unsafe | - |
| Function | `CreateLocalPlayer` | `CreateLocalPlayer(): Player` | - | LocalUserSecurity | Unsafe | - |
| Function | `GetPlayerByUserId` | `GetPlayerByUserId(userId: int64): Player` | - | None | Safe | - |
| Function | `GetPlayerFromCharacter` | `GetPlayerFromCharacter(character: Model): Player` | - | None | Unsafe | - |
| Function | `GetPlayers` | `GetPlayers(): Objects` | - | None | Safe | - |
| Function | `ReportAbuse` | `ReportAbuse(player: Player, reason: string, optionalMessage: string): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `ReportAbuseV3` | `ReportAbuseV3(player: Player, jsonTags: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ResetLocalPlayer` | `ResetLocalPlayer(): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `SetChatStyle` | `SetChatStyle(style: ChatStyle = Classic): null` | - | PluginSecurity | Unsafe | - |
| Function | `SetLocalPlayerInfo` | `SetLocalPlayerInfo(userId: int64, userName: string, displayName: string, membershipType: MembershipType, isUnder13: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `TeamChat` | `TeamChat(message: string): null` | - | PluginSecurity | Unsafe | - |
| Function | `WhisperChat` | `WhisperChat(message: string, player: Instance): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `getPlayers` | `getPlayers(): Objects` | - | None | Unsafe | Deprecated |
| Function | `playerFromCharacter` | `playerFromCharacter(character: Model): Player` | - | None | Unsafe | Deprecated |
| Function | `players` | `players(): Objects` | - | None | Unsafe | Deprecated |
| Function | `CreateHumanoidModelFromDescription` | `CreateHumanoidModelFromDescription(description: HumanoidDescription, rigType: HumanoidRigType, assetTypeVerification: AssetTypeVerification = Default): Model` | - | None | Unsafe | Yields |
| Function | `CreateHumanoidModelFromUserId` | `CreateHumanoidModelFromUserId(userId: int64): Model` | - | None | Unsafe | Yields |
| Function | `GetCharacterAppearanceAsync` | `GetCharacterAppearanceAsync(userId: int64): Model` | - | None | Unsafe | Yields, Deprecated |
| Function | `GetCharacterAppearanceInfoAsync` | `GetCharacterAppearanceInfoAsync(userId: int64): Dictionary` | - | None | Unsafe | Yields |
| Function | `GetFriendsAsync` | `GetFriendsAsync(userId: int64): FriendPages` | - | None | Unsafe | Yields |
| Function | `GetHumanoidDescriptionFromOutfitId` | `GetHumanoidDescriptionFromOutfitId(outfitId: int64): HumanoidDescription` | - | None | Unsafe | Yields |
| Function | `GetHumanoidDescriptionFromUserId` | `GetHumanoidDescriptionFromUserId(userId: int64): HumanoidDescription` | - | None | Unsafe | Yields |
| Function | `GetNameFromUserIdAsync` | `GetNameFromUserIdAsync(userId: int64): string` | - | None | Unsafe | Yields |
| Function | `GetUserIdFromNameAsync` | `GetUserIdFromNameAsync(userName: string): int64` | - | None | Unsafe | Yields |
| Function | `GetUserThumbnailAsync` | `GetUserThumbnailAsync(userId: int64, thumbnailType: ThumbnailType, thumbnailSize: ThumbnailSize): Tuple` | - | None | Unsafe | Yields |
| Event | `FriendRequestEvent` | `FriendRequestEvent(player: Player, player: Player, friendRequestEvent: FriendRequestEvent)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `GameAnnounce` | `GameAnnounce(message: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `PlayerAdded` | `PlayerAdded(player: Player)` | - | None | Unsafe | - |
| Event | `PlayerChatted` | `PlayerChatted(chatType: PlayerChatType, player: Player, message: string, targetPlayer: Player)` | - | LocalUserSecurity | Unsafe | - |
| Event | `PlayerConnecting` | `PlayerConnecting(player: Player)` | - | LocalUserSecurity | Unsafe | - |
| Event | `PlayerDisconnecting` | `PlayerDisconnecting(player: Player)` | - | LocalUserSecurity | Unsafe | - |
| Event | `PlayerMembershipChanged` | `PlayerMembershipChanged(player: Player)` | - | None | Unsafe | - |
| Event | `PlayerRejoining` | `PlayerRejoining(player: Player)` | - | LocalUserSecurity | Unsafe | - |
| Event | `PlayerRemoving` | `PlayerRemoving(player: Player)` | - | None | Unsafe | - |

### PlayerScripts

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 16

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `ClearComputerCameraMovementModes` | `ClearComputerCameraMovementModes(): null` | - | None | Unsafe | - |
| Function | `ClearComputerMovementModes` | `ClearComputerMovementModes(): null` | - | None | Unsafe | - |
| Function | `ClearTouchCameraMovementModes` | `ClearTouchCameraMovementModes(): null` | - | None | Unsafe | - |
| Function | `ClearTouchMovementModes` | `ClearTouchMovementModes(): null` | - | None | Unsafe | - |
| Function | `GetRegisteredComputerCameraMovementModes` | `GetRegisteredComputerCameraMovementModes(): Array` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetRegisteredComputerMovementModes` | `GetRegisteredComputerMovementModes(): Array` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetRegisteredTouchCameraMovementModes` | `GetRegisteredTouchCameraMovementModes(): Array` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetRegisteredTouchMovementModes` | `GetRegisteredTouchMovementModes(): Array` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RegisterComputerCameraMovementMode` | `RegisterComputerCameraMovementMode(cameraMovementMode: ComputerCameraMovementMode): null` | - | None | Unsafe | - |
| Function | `RegisterComputerMovementMode` | `RegisterComputerMovementMode(movementMode: ComputerMovementMode): null` | - | None | Unsafe | - |
| Function | `RegisterTouchCameraMovementMode` | `RegisterTouchCameraMovementMode(cameraMovementMode: TouchCameraMovementMode): null` | - | None | Unsafe | - |
| Function | `RegisterTouchMovementMode` | `RegisterTouchMovementMode(movementMode: TouchMovementMode): null` | - | None | Unsafe | - |
| Event | `ComputerCameraMovementModeRegistered` | `ComputerCameraMovementModeRegistered()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ComputerMovementModeRegistered` | `ComputerMovementModeRegistered()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `TouchCameraMovementModeRegistered` | `TouchCameraMovementModeRegistered()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `TouchMovementModeRegistered` | `TouchMovementModeRegistered()` | - | RobloxScriptSecurity | Unsafe | - |

### Plugin

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 50

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CollisionEnabled` | `CollisionEnabled: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `GridSize` | `GridSize: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `HostDataModelType` | `HostDataModelType: StudioDataModelType` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `HostDataModelTypeIsCurrent` | `HostDataModelTypeIsCurrent: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `MultipleDocumentInterfaceInstance` | `MultipleDocumentInterfaceInstance: MultipleDocumentInterfaceInstance` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `UsesAssetInsertionDrag` | `UsesAssetInsertionDrag: bool` | Behavior | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Function | `Activate` | `Activate(exclusiveMouse: bool): null` | - | PluginSecurity | Unsafe | - |
| Function | `CreatePluginAction` | `CreatePluginAction(actionId: string, text: string, statusTip: string, iconName: string = , allowBinding: bool = true): PluginAction` | - | PluginSecurity | Unsafe | - |
| Function | `CreatePluginMenu` | `CreatePluginMenu(id: string, title: string = , icon: string = ): PluginMenu` | - | PluginSecurity | Unsafe | - |
| Function | `CreateToolbar` | `CreateToolbar(name: string): PluginToolbar` | - | PluginSecurity | Unsafe | - |
| Function | `Deactivate` | `Deactivate(): null` | - | PluginSecurity | Unsafe | - |
| Function | `GetItem` | `GetItem(key: string, defaultValue: Variant): Variant` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetJoinMode` | `GetJoinMode(): JointCreationMode` | - | PluginSecurity | Unsafe | - |
| Function | `GetMouse` | `GetMouse(): PluginMouse` | - | PluginSecurity | Unsafe | - |
| Function | `GetSelectedRibbonTool` | `GetSelectedRibbonTool(): RibbonTool` | - | PluginSecurity | Unsafe | - |
| Function | `GetSetting` | `GetSetting(key: string): Variant` | - | PluginSecurity | Unsafe | - |
| Function | `GetStudioUserId` | `GetStudioUserId(): int64` | - | PluginSecurity | Unsafe | Deprecated |
| Function | `Intersect` | `Intersect(objects: Objects): Instance` | - | PluginSecurity | Unsafe | - |
| Function | `Invoke` | `Invoke(key: string, arguments: Tuple): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsActivated` | `IsActivated(): bool` | - | PluginSecurity | Unsafe | - |
| Function | `IsActivatedWithExclusiveMouse` | `IsActivatedWithExclusiveMouse(): bool` | - | PluginSecurity | Unsafe | - |
| Function | `Negate` | `Negate(objects: Objects): Objects` | - | PluginSecurity | Unsafe | - |
| Function | `OnInvoke` | `OnInvoke(key: string, callback: Function): Instance` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `OnSetItem` | `OnSetItem(key: string, callback: Function): Instance` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `OpenScript` | `OpenScript(script: LuaSourceContainer, lineNumber: int = 1): null` | - | PluginSecurity | Unsafe | - |
| Function | `OpenWikiPage` | `OpenWikiPage(url: string): null` | - | PluginSecurity | Unsafe | - |
| Function | `PauseSound` | `PauseSound(sound: Instance): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PlaySound` | `PlaySound(sound: Instance, normalizedTimePosition: double = 0): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ResumeSound` | `ResumeSound(sound: Instance): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SaveSelectedToRoblox` | `SaveSelectedToRoblox(): null` | - | PluginSecurity | Unsafe | - |
| Function | `SelectRibbonTool` | `SelectRibbonTool(tool: RibbonTool, position: UDim2): null` | - | PluginSecurity | Unsafe | - |
| Function | `Separate` | `Separate(objects: Objects): Objects` | - | PluginSecurity | Unsafe | - |
| Function | `SetItem` | `SetItem(key: string, value: Variant): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetReady` | `SetReady(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetSetting` | `SetSetting(key: string, value: Variant): null` | - | PluginSecurity | Unsafe | - |
| Function | `StartDecalDrag` | `StartDecalDrag(decal: Instance): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `StartDrag` | `StartDrag(dragData: Dictionary): null` | - | PluginSecurity | Unsafe | - |
| Function | `StopAllSounds` | `StopAllSounds(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Union` | `Union(objects: Objects): Instance` | - | PluginSecurity | Unsafe | - |
| Function | `CreateDockWidgetPluginGui` | `CreateDockWidgetPluginGui(pluginGuiId: string, dockWidgetPluginGuiInfo: DockWidgetPluginGuiInfo): DockWidgetPluginGui` | - | PluginSecurity | Unsafe | Yields |
| Function | `CreateQWidgetPluginGui` | `CreateQWidgetPluginGui(pluginGuiId: string, pluginGuiOptions: Dictionary): QWidgetPluginGui` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `ImportFbxAnimation` | `ImportFbxAnimation(rigModel: Instance, isR15: bool = true): Instance` | - | PluginSecurity | Unsafe | Yields |
| Function | `ImportFbxRig` | `ImportFbxRig(isR15: bool = true): Instance` | - | PluginSecurity | Unsafe | Yields |
| Function | `PromptForExistingAssetId` | `PromptForExistingAssetId(assetType: string): int64` | - | PluginSecurity | Unsafe | Yields |
| Function | `PromptSaveSelection` | `PromptSaveSelection(suggestedFileName: string = ): bool` | - | PluginSecurity | Unsafe | Yields |
| Event | `Deactivation` | `Deactivation()` | - | PluginSecurity | Unsafe | - |
| Event | `Ready` | `Ready()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `Unloading` | `Unloading()` | - | PluginSecurity | Unsafe | - |
| Callback | `ProcessAssetInsertionDrag` | `ProcessAssetInsertionDrag(assetId: string, assetTypeId: int, instances: Objects): Objects` | - | RobloxScriptSecurity | Unsafe | NoYield |
| Callback | `ProcessAssetInsertionDrop` | `ProcessAssetInsertionDrop(): null` | - | RobloxScriptSecurity | Unsafe | NoYield |

### PluginAction

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotReplicated`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ActionId` | `ActionId: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `AllowBinding` | `AllowBinding: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Checked` | `Checked: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `DefaultShortcut` | `DefaultShortcut: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `Enabled` | `Enabled: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `StatusTip` | `StatusTip: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Text` | `Text: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Event | `Triggered` | `Triggered()` | - | PluginSecurity | Unsafe | - |

### PluginCapabilities

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Manifest` | `Manifest: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |

### PluginDebugService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### PluginDragEvent

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Data` | `Data: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `MimeType` | `MimeType: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Position` | `Position: Vector2` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Sender` | `Sender: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |

### PluginGui

- Superclass: `LayerCollector`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 9

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Title` | `Title: string` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `BindToClose` | `BindToClose(function: Function = nil): null` | - | None | Unsafe | - |
| Function | `GetRelativeMousePosition` | `GetRelativeMousePosition(): Vector2` | - | PluginSecurity | Unsafe | - |
| Event | `PluginDragDropped` | `PluginDragDropped(dragData: Dictionary)` | - | PluginSecurity | Unsafe | - |
| Event | `PluginDragEntered` | `PluginDragEntered(dragData: Dictionary)` | - | PluginSecurity | Unsafe | - |
| Event | `PluginDragLeft` | `PluginDragLeft(dragData: Dictionary)` | - | PluginSecurity | Unsafe | - |
| Event | `PluginDragMoved` | `PluginDragMoved(dragData: Dictionary)` | - | PluginSecurity | Unsafe | - |
| Event | `WindowFocusReleased` | `WindowFocusReleased()` | - | PluginSecurity | Unsafe | - |
| Event | `WindowFocused` | `WindowFocused()` | - | PluginSecurity | Unsafe | - |

### PluginGuiService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### PluginManagementService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `SetAutoUpdate` | `SetAutoUpdate(pluginId: int64, state: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetOTAPluginVersion` | `GetOTAPluginVersion(pluginName: string = ): int64` | - | RobloxScriptSecurity | Unsafe | Yields |

### PluginManager

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `CreatePlugin` | `CreatePlugin(): Instance` | - | PluginSecurity | Unsafe | Deprecated, CustomLuaState |
| Function | `ExportPlace` | `ExportPlace(filePath: string = ): null` | - | PluginSecurity | Unsafe | - |
| Function | `ExportSelection` | `ExportSelection(filePath: string = ): null` | - | PluginSecurity | Unsafe | - |

### PluginManagerInterface

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `CreatePlugin` | `CreatePlugin(): Instance` | - | PluginSecurity | Unsafe | Deprecated, CustomLuaState |
| Function | `ExportPlace` | `ExportPlace(filePath: string = ): null` | - | PluginSecurity | Unsafe | - |
| Function | `ExportSelection` | `ExportSelection(filePath: string = ): null` | - | PluginSecurity | Unsafe | - |

### PluginMenu

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Icon` | `Icon: string` | Appearance | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Title` | `Title: string` | Appearance | Read=None; Write=None | ReadSafe | NotReplicated |
| Function | `AddAction` | `AddAction(action: Instance): null` | - | PluginSecurity | Unsafe | - |
| Function | `AddMenu` | `AddMenu(menu: Instance): null` | - | PluginSecurity | Unsafe | - |
| Function | `AddNewAction` | `AddNewAction(actionId: string, text: string, icon: string = ): Instance` | - | PluginSecurity | Unsafe | - |
| Function | `AddSeparator` | `AddSeparator(): null` | - | PluginSecurity | Unsafe | - |
| Function | `Clear` | `Clear(): null` | - | PluginSecurity | Unsafe | - |
| Function | `ShowAsync` | `ShowAsync(): Instance` | - | PluginSecurity | Unsafe | Yields |

### PluginMouse

- Superclass: `Mouse`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Event | `DragEnter` | `DragEnter(instances: Objects)` | - | PluginSecurity | Unsafe | - |

### PluginPolicyService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetPluginPolicy` | `GetPluginPolicy(pluginName: string): Dictionary` | - | RobloxScriptSecurity | Unsafe | - |

### PluginToolbar

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `CreateButton` | `CreateButton(buttonId: string, tooltip: string, iconname: string, text: string = ): Instance` | - | PluginSecurity | Unsafe | - |

### PluginToolbarButton

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ClickableWhenViewportHidden` | `ClickableWhenViewportHidden: bool` | Appearance | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Enabled` | `Enabled: bool` | Appearance | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Icon` | `Icon: Content` | Appearance | Read=None; Write=None | ReadSafe | NotReplicated |
| Function | `SetActive` | `SetActive(active: bool): null` | - | PluginSecurity | Unsafe | - |
| Event | `Click` | `Click()` | - | PluginSecurity | Unsafe | - |

### PointLight

- Superclass: `Light`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Range` | `Range: float` | Appearance | Read=None; Write=None | ReadSafe | - |

### PointsService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, Deprecated`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetAwardablePoints` | `GetAwardablePoints(): int` | - | None | Unsafe | Deprecated |
| Function | `AwardPoints` | `AwardPoints(userId: int64, amount: int): Tuple` | - | None | Unsafe | Yields, Deprecated |
| Function | `GetGamePointBalance` | `GetGamePointBalance(userId: int64): int` | - | None | Unsafe | Yields, Deprecated |
| Function | `GetPointBalance` | `GetPointBalance(userId: int64): int` | - | None | Unsafe | Yields, Deprecated |
| Event | `PointsAwarded` | `PointsAwarded(userId: int64, pointsAwarded: int, userBalanceInGame: int, userTotalBalance: int)` | - | None | Unsafe | - |

### PolicyService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `IsLuobuServer` | `IsLuobuServer: TriStateBoolean` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `LuobuWhitelisted` | `LuobuWhitelisted: TriStateBoolean` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Function | `GetPolicyInfoForPlayerAsync` | `GetPolicyInfoForPlayerAsync(player: Instance): Dictionary` | - | None | Unsafe | Yields |
| Function | `GetPolicyInfoForServerRobloxOnlyAsync` | `GetPolicyInfoForServerRobloxOnlyAsync(): Dictionary` | - | RobloxScriptSecurity | Unsafe | Yields |

### Pose

- Superclass: `PoseBase`
- MemoryCategory: `Animation`
- Tags: `-`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CFrame` | `CFrame: CFrame` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `MaskWeight` | `MaskWeight: float` | Data | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Function | `AddSubPose` | `AddSubPose(pose: Instance): null` | - | None | Unsafe | - |
| Function | `GetSubPoses` | `GetSubPoses(): Objects` | - | None | Unsafe | - |
| Function | `RemoveSubPose` | `RemoveSubPose(pose: Instance): null` | - | None | Unsafe | - |

### PoseBase

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `EasingDirection` | `EasingDirection: PoseEasingDirection` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `EasingStyle` | `EasingStyle: PoseEasingStyle` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Weight` | `Weight: float` | Data | Read=None; Write=None | ReadSafe | - |

### PostEffect

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Enabled` | `Enabled: bool` | State | Read=None; Write=None | ReadSafe | - |

### PrismaticConstraint

- Superclass: `SlidingBallConstraint`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 0


### ProcessInstancePhysicsService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### ProximityPrompt

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 22

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ActionText` | `ActionText: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `AutoLocalize` | `AutoLocalize: bool` | Localization | Read=None; Write=None | ReadSafe | - |
| Property | `ClickablePrompt` | `ClickablePrompt: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Enabled` | `Enabled: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Exclusivity` | `Exclusivity: ProximityPromptExclusivity` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `GamepadKeyCode` | `GamepadKeyCode: KeyCode` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `HoldDuration` | `HoldDuration: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `KeyboardKeyCode` | `KeyboardKeyCode: KeyCode` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `MaxActivationDistance` | `MaxActivationDistance: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ObjectText` | `ObjectText: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `RequiresLineOfSight` | `RequiresLineOfSight: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `RootLocalizationTable` | `RootLocalizationTable: LocalizationTable` | Localization | Read=None; Write=None | ReadSafe | - |
| Property | `Style` | `Style: ProximityPromptStyle` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `UIOffset` | `UIOffset: Vector2` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `InputHoldBegin` | `InputHoldBegin(): null` | - | None | Unsafe | - |
| Function | `InputHoldEnd` | `InputHoldEnd(): null` | - | None | Unsafe | - |
| Event | `PromptButtonHoldBegan` | `PromptButtonHoldBegan(playerWhoTriggered: Player)` | - | None | Unsafe | - |
| Event | `PromptButtonHoldEnded` | `PromptButtonHoldEnded(playerWhoTriggered: Player)` | - | None | Unsafe | - |
| Event | `PromptHidden` | `PromptHidden()` | - | None | Unsafe | - |
| Event | `PromptShown` | `PromptShown(inputType: ProximityPromptInputType)` | - | None | Unsafe | - |
| Event | `TriggerEnded` | `TriggerEnded(playerWhoTriggered: Player)` | - | None | Unsafe | - |
| Event | `Triggered` | `Triggered(playerWhoTriggered: Player)` | - | None | Unsafe | - |

### ProximityPromptService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `Service, NotBrowsable`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Enabled` | `Enabled: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `MaxPromptsVisible` | `MaxPromptsVisible: int` | Data | Read=None; Write=None | ReadSafe | - |
| Event | `PromptButtonHoldBegan` | `PromptButtonHoldBegan(prompt: ProximityPrompt, playerWhoTriggered: Player)` | - | None | Unsafe | - |
| Event | `PromptButtonHoldEnded` | `PromptButtonHoldEnded(prompt: ProximityPrompt, playerWhoTriggered: Player)` | - | None | Unsafe | - |
| Event | `PromptHidden` | `PromptHidden(prompt: ProximityPrompt)` | - | None | Unsafe | - |
| Event | `PromptShown` | `PromptShown(prompt: ProximityPrompt, inputType: ProximityPromptInputType)` | - | None | Unsafe | - |
| Event | `PromptTriggerEnded` | `PromptTriggerEnded(prompt: ProximityPrompt, playerWhoTriggered: Player)` | - | None | Unsafe | - |
| Event | `PromptTriggered` | `PromptTriggered(prompt: ProximityPrompt, playerWhoTriggered: Player)` | - | None | Unsafe | - |

### PublishService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `PublishDescendantAssets` | `PublishDescendantAssets(instance: Instance): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `CreateAssetAndWaitForAssetId` | `CreateAssetAndWaitForAssetId(instances: Objects, operationId: string, creatorId: int64, assetType: string, name: string, description: string): int64` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `PublishCageMeshAsync` | `PublishCageMeshAsync(wrap: Instance, cageType: CageType): Content` | - | RobloxScriptSecurity | Unsafe | Yields |

### PVAdornment

- Superclass: `GuiBase3d`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Adornee` | `Adornee: PVInstance` | Data | Read=None; Write=None | ReadSafe | - |

### PVInstance

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotBrowsable`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Origin` | `Origin: CFrame` | Transform | Read=None; Write=None | ReadSafe | NotReplicated, NotScriptable |
| Property | `Pivot Offset` | `Pivot Offset: CFrame` | Pivot | Read=None; Write=None | ReadSafe | NotReplicated, NotScriptable |
| Function | `GetPivot` | `GetPivot(): CFrame` | - | None | Safe | - |
| Function | `PivotTo` | `PivotTo(targetCFrame: CFrame): null` | - | None | Unsafe | - |

### QWidgetPluginGui

- Superclass: `PluginGui`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 0


### RayValue

- Superclass: `ValueBase`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Value` | `Value: Ray` | Data | Read=None; Write=None | ReadSafe | - |
| Event | `Changed` | `Changed(value: Ray)` | - | None | Unsafe | - |
| Event | `changed` | `changed(value: Ray)` | - | None | Unsafe | Deprecated |

### RbxAnalyticsService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 21

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `AddGlobalPointsField` | `AddGlobalPointsField(key: string, value: int): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `AddGlobalPointsTag` | `AddGlobalPointsTag(key: string, value: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `DEPRECATED_TrackEvent` | `DEPRECATED_TrackEvent(category: string, action: string, label: string, value: int64 = 0): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `DEPRECATED_TrackEventWithArgs` | `DEPRECATED_TrackEventWithArgs(category: string, action: string, label: string, args: Dictionary, value: int64 = 0): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetClientId` | `GetClientId(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetPlaySessionId` | `GetPlaySessionId(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetSessionId` | `GetSessionId(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ReleaseRBXEventStream` | `ReleaseRBXEventStream(target: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RemoveGlobalPointsField` | `RemoveGlobalPointsField(key: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RemoveGlobalPointsTag` | `RemoveGlobalPointsTag(key: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ReportCounter` | `ReportCounter(counterName: string, amount: int = 1): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ReportInfluxSeries` | `ReportInfluxSeries(seriesName: string, points: Dictionary, throttlingPercentage: int): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ReportStats` | `ReportStats(category: string, value: float): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ReportToDiagByCountryCode` | `ReportToDiagByCountryCode(featureName: string, measureName: string, seconds: double): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SendEventDeferred` | `SendEventDeferred(target: string, eventContext: string, eventName: string, additionalArgs: Dictionary): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SendEventImmediately` | `SendEventImmediately(target: string, eventContext: string, eventName: string, additionalArgs: Dictionary): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetRBXEvent` | `SetRBXEvent(target: string, eventContext: string, eventName: string, additionalArgs: Dictionary): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetRBXEventStream` | `SetRBXEventStream(target: string, eventContext: string, eventName: string, additionalArgs: Dictionary): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `TrackEvent` | `TrackEvent(category: string, action: string, label: string, value: int64 = 0): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `TrackEventWithArgs` | `TrackEventWithArgs(category: string, action: string, label: string, args: Dictionary, value: int64 = 0): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `UpdateHeartbeatObject` | `UpdateHeartbeatObject(args: Dictionary): null` | - | RobloxScriptSecurity | Unsafe | - |

### ReflectionMetadata

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### ReflectionMetadataCallbacks

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### ReflectionMetadataClass

- Superclass: `ReflectionMetadataItem`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ExplorerImageIndex` | `ExplorerImageIndex: int` | Reflection | Read=None; Write=None | ReadSafe | - |
| Property | `ExplorerOrder` | `ExplorerOrder: int` | Reflection | Read=None; Write=None | ReadSafe | - |
| Property | `Insertable` | `Insertable: bool` | Reflection | Read=None; Write=None | ReadSafe | - |
| Property | `PreferredParent` | `PreferredParent: string` | Reflection | Read=None; Write=None | ReadSafe | - |
| Property | `ServiceVisibility` | `ServiceVisibility: ServiceVisibility` | Reflection | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | Hidden, NotReplicated |

### ReflectionMetadataClasses

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### ReflectionMetadataEnum

- Superclass: `ReflectionMetadataItem`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### ReflectionMetadataEnumItem

- Superclass: `ReflectionMetadataItem`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### ReflectionMetadataEnums

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### ReflectionMetadataEvents

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### ReflectionMetadataFunctions

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### ReflectionMetadataItem

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 16

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Browsable` | `Browsable: bool` | Reflection | Read=None; Write=None | ReadSafe | - |
| Property | `ClassCategory` | `ClassCategory: string` | Reflection | Read=None; Write=None | ReadSafe | - |
| Property | `ClientOnly` | `ClientOnly: bool` | Reflection | Read=None; Write=None | ReadSafe | - |
| Property | `Constraint` | `Constraint: string` | Reflection | Read=None; Write=None | ReadSafe | - |
| Property | `Deprecated` | `Deprecated: bool` | Reflection | Read=None; Write=None | ReadSafe | - |
| Property | `EditingDisabled` | `EditingDisabled: bool` | Reflection | Read=None; Write=None | ReadSafe | - |
| Property | `EditorType` | `EditorType: string` | Reflection | Read=None; Write=None | ReadSafe | - |
| Property | `FFlag` | `FFlag: string` | Reflection | Read=None; Write=None | ReadSafe | - |
| Property | `IsBackend` | `IsBackend: bool` | Reflection | Read=None; Write=None | ReadSafe | - |
| Property | `PropertyOrder` | `PropertyOrder: int` | Reflection | Read=None; Write=None | ReadSafe | - |
| Property | `ScriptContext` | `ScriptContext: string` | Reflection | Read=None; Write=None | ReadSafe | - |
| Property | `ServerOnly` | `ServerOnly: bool` | Reflection | Read=None; Write=None | ReadSafe | - |
| Property | `SliderScaling` | `SliderScaling: string` | Reflection | Read=None; Write=None | ReadSafe | - |
| Property | `UIMaximum` | `UIMaximum: double` | Reflection | Read=None; Write=None | ReadSafe | - |
| Property | `UIMinimum` | `UIMinimum: double` | Reflection | Read=None; Write=None | ReadSafe | - |
| Property | `UINumTicks` | `UINumTicks: double` | Reflection | Read=None; Write=None | ReadSafe | - |

### ReflectionMetadataMember

- Superclass: `ReflectionMetadataItem`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### ReflectionMetadataProperties

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### ReflectionMetadataYieldFunctions

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### RemoteCursorService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### RemoteDebuggerServer

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### RemoteEvent

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `FireAllClients` | `FireAllClients(arguments: Tuple): null` | - | None | Unsafe | - |
| Function | `FireClient` | `FireClient(player: Player, arguments: Tuple): null` | - | None | Unsafe | - |
| Function | `FireServer` | `FireServer(arguments: Tuple): null` | - | None | Unsafe | - |
| Event | `OnClientEvent` | `OnClientEvent(arguments: Tuple)` | - | None | Unsafe | - |
| Event | `OnServerEvent` | `OnServerEvent(player: Player, arguments: Tuple)` | - | None | Unsafe | - |

### RemoteFunction

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `InvokeClient` | `InvokeClient(player: Player, arguments: Tuple): Tuple` | - | None | Unsafe | Yields |
| Function | `InvokeServer` | `InvokeServer(arguments: Tuple): Tuple` | - | None | Unsafe | Yields |
| Callback | `OnClientInvoke` | `OnClientInvoke(arguments: Tuple): Tuple` | - | None | Unsafe | - |
| Callback | `OnServerInvoke` | `OnServerInvoke(player: Player, arguments: Tuple): Tuple` | - | None | Unsafe | - |

### RenderingTest

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 14

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CFrame` | `CFrame: CFrame` | RenderingTest | Read=None; Write=None | ReadSafe | - |
| Property | `ComparisonDiffThreshold` | `ComparisonDiffThreshold: int` | RenderingTest | Read=None; Write=None | ReadSafe | - |
| Property | `ComparisonMethod` | `ComparisonMethod: RenderingTestComparisonMethod` | RenderingTest | Read=None; Write=None | ReadSafe | - |
| Property | `ComparisonPsnrThreshold` | `ComparisonPsnrThreshold: float` | RenderingTest | Read=None; Write=None | ReadSafe | - |
| Property | `Description` | `Description: string` | RenderingTest | Read=None; Write=None | ReadSafe | - |
| Property | `FieldOfView` | `FieldOfView: float` | RenderingTest | Read=None; Write=None | ReadSafe | - |
| Property | `Orientation` | `Orientation: Vector3` | RenderingTest | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `PerfTest` | `PerfTest: bool` | RenderingTest | Read=None; Write=None | ReadSafe | - |
| Property | `Position` | `Position: Vector3` | RenderingTest | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `QualityLevel` | `QualityLevel: int` | RenderingTest | Read=None; Write=None | ReadSafe | - |
| Property | `ShouldSkip` | `ShouldSkip: bool` | RenderingTest | Read=None; Write=None | ReadSafe | - |
| Property | `Ticket` | `Ticket: string` | RenderingTest | Read=None; Write=None | ReadSafe | - |
| Property | `Timeout` | `Timeout: int` | RenderingTest | Read=None; Write=None | ReadSafe | - |
| Function | `RenderdocTriggerCapture` | `RenderdocTriggerCapture(): null` | - | None | Unsafe | - |

### RenderSettings

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotBrowsable`
- Member count: 16

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AutoFRMLevel` | `AutoFRMLevel: int` | Debug | Read=None; Write=None | ReadSafe | - |
| Property | `EagerBulkExecution` | `EagerBulkExecution: bool` | Performance | Read=None; Write=None | ReadSafe | - |
| Property | `EditQualityLevel` | `EditQualityLevel: QualityLevel` | Performance | Read=None; Write=None | ReadSafe | - |
| Property | `Enable VR Mode` | `Enable VR Mode: bool` | General | Read=None; Write=None | ReadSafe | - |
| Property | `EnableFRM` | `EnableFRM: bool` | Debug | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `ExportMergeByMaterial` | `ExportMergeByMaterial: bool` | General | Read=None; Write=None | ReadSafe | - |
| Property | `FrameRateManager` | `FrameRateManager: FramerateManagerMode` | General | Read=None; Write=None | ReadSafe | - |
| Property | `GraphicsMode` | `GraphicsMode: GraphicsMode` | General | Read=None; Write=None | ReadSafe | - |
| Property | `MeshCacheSize` | `MeshCacheSize: int` | Cache | Read=None; Write=None | ReadSafe | - |
| Property | `MeshPartDetailLevel` | `MeshPartDetailLevel: MeshPartDetailLevel` | Debug | Read=None; Write=None | ReadSafe | - |
| Property | `QualityLevel` | `QualityLevel: QualityLevel` | Performance | Read=None; Write=None | ReadSafe | - |
| Property | `ReloadAssets` | `ReloadAssets: bool` | Debug | Read=None; Write=None | ReadSafe | - |
| Property | `RenderCSGTrianglesDebug` | `RenderCSGTrianglesDebug: bool` | Debug | Read=None; Write=None | ReadSafe | - |
| Property | `ShowBoundingBoxes` | `ShowBoundingBoxes: bool` | Debug | Read=None; Write=None | ReadSafe | - |
| Property | `ViewMode` | `ViewMode: ViewMode` | Debug | Read=None; Write=None | ReadSafe | - |
| Function | `GetMaxQualityLevel` | `GetMaxQualityLevel(): int` | - | None | Unsafe | - |

### ReplicatedFirst

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `IsDefaultLoadingGuiRemoved` | `IsDefaultLoadingGuiRemoved(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsFinishedReplicating` | `IsFinishedReplicating(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RemoveDefaultLoadingScreen` | `RemoveDefaultLoadingScreen(): null` | - | None | Unsafe | - |
| Function | `SetDefaultLoadingGuiRemoved` | `SetDefaultLoadingGuiRemoved(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `DefaultLoadingGuiRemoved` | `DefaultLoadingGuiRemoved()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `FinishedReplicating` | `FinishedReplicating()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `RemoveDefaultLoadingGuiSignal` | `RemoveDefaultLoadingGuiSignal()` | - | RobloxScriptSecurity | Unsafe | - |

### ReplicatedStorage

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### ReverbSoundEffect

- Superclass: `SoundEffect`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `DecayTime` | `DecayTime: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Density` | `Density: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Diffusion` | `Diffusion: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `DryLevel` | `DryLevel: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `WetLevel` | `WetLevel: float` | State | Read=None; Write=None | ReadSafe | - |

### RigidConstraint

- Superclass: `Constraint`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 0


### RobloxPluginGuiService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### RobloxReplicatedStorage

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotBrowsable`
- Member count: 0


### RobloxServerStorage

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### RocketPropulsion

- Superclass: `BodyMover`
- MemoryCategory: `Instances`
- Tags: `Deprecated`
- Member count: 15

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CartoonFactor` | `CartoonFactor: float` | Goals | Read=None; Write=None | ReadSafe | - |
| Property | `MaxSpeed` | `MaxSpeed: float` | Thrust | Read=None; Write=None | ReadSafe | - |
| Property | `MaxThrust` | `MaxThrust: float` | Thrust | Read=None; Write=None | ReadSafe | - |
| Property | `MaxTorque` | `MaxTorque: Vector3` | Turn | Read=None; Write=None | ReadSafe | - |
| Property | `Target` | `Target: BasePart` | Goals | Read=None; Write=None | ReadSafe | - |
| Property | `TargetOffset` | `TargetOffset: Vector3` | Goals | Read=None; Write=None | ReadSafe | - |
| Property | `TargetRadius` | `TargetRadius: float` | Goals | Read=None; Write=None | ReadSafe | - |
| Property | `ThrustD` | `ThrustD: float` | Thrust | Read=None; Write=None | ReadSafe | - |
| Property | `ThrustP` | `ThrustP: float` | Thrust | Read=None; Write=None | ReadSafe | - |
| Property | `TurnD` | `TurnD: float` | Turn | Read=None; Write=None | ReadSafe | - |
| Property | `TurnP` | `TurnP: float` | Turn | Read=None; Write=None | ReadSafe | - |
| Function | `Abort` | `Abort(): null` | - | None | Unsafe | - |
| Function | `Fire` | `Fire(): null` | - | None | Unsafe | - |
| Function | `fire` | `fire(): null` | - | None | Unsafe | Deprecated |
| Event | `ReachedTarget` | `ReachedTarget()` | - | None | Unsafe | - |

### RodConstraint

- Superclass: `Constraint`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CurrentDistance` | `CurrentDistance: float` | Derived | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Length` | `Length: float` | Rod | Read=None; Write=None | ReadSafe | - |
| Property | `LimitAngle0` | `LimitAngle0: float` | Limits | Read=None; Write=None | ReadSafe | - |
| Property | `LimitAngle1` | `LimitAngle1: float` | Limits | Read=None; Write=None | ReadSafe | - |
| Property | `LimitsEnabled` | `LimitsEnabled: bool` | Rod | Read=None; Write=None | ReadSafe | - |
| Property | `Thickness` | `Thickness: float` | Appearance | Read=None; Write=None | ReadSafe | - |

### RomarkService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `EndRemoteRomarkTest` | `EndRemoteRomarkTest(): null` | - | RobloxScriptSecurity | Unsafe | - |

### RootImportData

- Superclass: `BaseImportData`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 22

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AddModelToInventory` | `AddModelToInventory: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Anchored` | `Anchored: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `AnimationIdForRestPose` | `AnimationIdForRestPose: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ExistingPackageId` | `ExistingPackageId: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `FileDimensions` | `FileDimensions: Vector3` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `ImportAsModelAsset` | `ImportAsModelAsset: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ImportAsPackage` | `ImportAsPackage: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `InsertInWorkspace` | `InsertInWorkspace: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `InsertWithScenePosition` | `InsertWithScenePosition: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `InvertNegativeFaces` | `InvertNegativeFaces: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `MergeMeshes` | `MergeMeshes: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `PolygonCount` | `PolygonCount: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `RestPose` | `RestPose: RestPose` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `RigScale` | `RigScale: RigScale` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `RigType` | `RigType: RigType` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `RigVisualization` | `RigVisualization: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ScaleUnit` | `ScaleUnit: MeshScaleUnit` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `UseSceneOriginAsCFrame` | `UseSceneOriginAsCFrame: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `UseSceneOriginAsPivot` | `UseSceneOriginAsPivot: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `UsesCages` | `UsesCages: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `WorldForward` | `WorldForward: NormalId` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `WorldUp` | `WorldUp: NormalId` | Data | Read=None; Write=None | ReadSafe | - |

### RopeConstraint

- Superclass: `Constraint`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 9

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CurrentDistance` | `CurrentDistance: float` | Derived | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Length` | `Length: float` | Rope | Read=None; Write=None | ReadSafe | - |
| Property | `Restitution` | `Restitution: float` | Rope | Read=None; Write=None | ReadSafe | - |
| Property | `Thickness` | `Thickness: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `WinchEnabled` | `WinchEnabled: bool` | Rope | Read=None; Write=None | ReadSafe | - |
| Property | `WinchForce` | `WinchForce: float` | Winch | Read=None; Write=None | ReadSafe | - |
| Property | `WinchResponsiveness` | `WinchResponsiveness: float` | Winch | Read=None; Write=None | ReadSafe | - |
| Property | `WinchSpeed` | `WinchSpeed: float` | Winch | Read=None; Write=None | ReadSafe | - |
| Property | `WinchTarget` | `WinchTarget: float` | Winch | Read=None; Write=None | ReadSafe | - |

### Rotate

- Superclass: `JointInstance`
- MemoryCategory: `PhysicsParts`
- Tags: `Deprecated`
- Member count: 0


### RotateP

- Superclass: `DynamicRotate`
- MemoryCategory: `PhysicsParts`
- Tags: `Deprecated`
- Member count: 0


### RotateV

- Superclass: `DynamicRotate`
- MemoryCategory: `PhysicsParts`
- Tags: `Deprecated`
- Member count: 0


### RotationCurve

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Length` | `Length: int` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `GetKeyAtIndex` | `GetKeyAtIndex(index: int): RotationCurveKey` | - | None | Unsafe | - |
| Function | `GetKeyIndicesAtTime` | `GetKeyIndicesAtTime(time: float): Array` | - | None | Unsafe | - |
| Function | `GetKeys` | `GetKeys(): Array` | - | None | Unsafe | - |
| Function | `GetValueAtTime` | `GetValueAtTime(time: float): CoordinateFrame?` | - | None | Unsafe | - |
| Function | `InsertKey` | `InsertKey(key: RotationCurveKey): Array` | - | None | Unsafe | - |
| Function | `RemoveKeyAtIndex` | `RemoveKeyAtIndex(startingIndex: int, count: int = 1): int` | - | None | Unsafe | - |
| Function | `SetKeys` | `SetKeys(keys: Array): int` | - | None | Unsafe | - |

### RtMessagingService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### RunningAverageItemDouble

- Superclass: `StatsItem`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 0


### RunningAverageItemInt

- Superclass: `StatsItem`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 0


### RunningAverageTimeIntervalItem

- Superclass: `StatsItem`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 0


### RunService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 26

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ClientGitHash` | `ClientGitHash: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | ReadOnly, NotReplicated |
| Function | `BindToRenderStep` | `BindToRenderStep(name: string, priority: int, function: Function): null` | - | None | Unsafe | - |
| Function | `GetCoreScriptVersion` | `GetCoreScriptVersion(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetRobloxClientChannel` | `GetRobloxClientChannel(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetRobloxVersion` | `GetRobloxVersion(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsClient` | `IsClient(): bool` | - | None | Safe | - |
| Function | `IsEdit` | `IsEdit(): bool` | - | PluginSecurity | Safe | - |
| Function | `IsRunMode` | `IsRunMode(): bool` | - | None | Safe | - |
| Function | `IsRunning` | `IsRunning(): bool` | - | None | Unsafe | - |
| Function | `IsServer` | `IsServer(): bool` | - | None | Safe | - |
| Function | `IsStudio` | `IsStudio(): bool` | - | None | Safe | - |
| Function | `Pause` | `Pause(): null` | - | PluginSecurity | Unsafe | - |
| Function | `Reset` | `Reset(): null` | - | PluginSecurity | Unsafe | Deprecated |
| Function | `Run` | `Run(): null` | - | PluginSecurity | Unsafe | - |
| Function | `Set3dRenderingEnabled` | `Set3dRenderingEnabled(enable: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetRobloxGuiFocused` | `SetRobloxGuiFocused(focus: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Stop` | `Stop(): null` | - | PluginSecurity | Unsafe | - |
| Function | `UnbindFromRenderStep` | `UnbindFromRenderStep(name: string): null` | - | None | Unsafe | - |
| Function | `setThrottleFramerateEnabled` | `setThrottleFramerateEnabled(enable: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `Heartbeat` | `Heartbeat(deltaTime: double)` | - | None | Unsafe | - |
| Event | `PostSimulation` | `PostSimulation(deltaTimeSim: double)` | - | None | Unsafe | - |
| Event | `PreAnimation` | `PreAnimation(deltaTimeSim: double)` | - | None | Unsafe | - |
| Event | `PreRender` | `PreRender(deltaTimeRender: double)` | - | None | Unsafe | - |
| Event | `PreSimulation` | `PreSimulation(deltaTimeSim: double)` | - | None | Unsafe | - |
| Event | `RenderStepped` | `RenderStepped(deltaTime: double)` | - | None | Unsafe | - |
| Event | `Stepped` | `Stepped(time: double, deltaTime: double)` | - | None | Unsafe | - |

### RuntimeScriptService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### SafetyService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `TakeScreenshot` | `TakeScreenshot(screenshotOptions: Dictionary): int64` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ScreenshotContentReady` | `ScreenshotContentReady(screenshotJobId: int64, contentId: Content)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ScreenshotUploaded` | `ScreenshotUploaded(screenshotJobId: int64, screenshotId: string)` | - | RobloxScriptSecurity | Unsafe | - |

### ScreenGui

- Superclass: `LayerCollector`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ClipToDeviceSafeArea` | `ClipToDeviceSafeArea: bool` | Appearance | Read=None; Write=None | ReadSafe | NotBrowsable |
| Property | `DisplayOrder` | `DisplayOrder: int` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `IgnoreGuiInset` | `IgnoreGuiInset: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `OnTopOfCoreBlur` | `OnTopOfCoreBlur: bool` | Behavior | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `SafeAreaCompatibility` | `SafeAreaCompatibility: SafeAreaCompatibility` | Appearance | Read=None; Write=None | ReadSafe | NotBrowsable |
| Property | `ScreenInsets` | `ScreenInsets: ScreenInsets` | Appearance | Read=None; Write=None | ReadSafe | NotBrowsable |

### ScreenshotHud

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CameraButtonIcon` | `CameraButtonIcon: Content` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `CameraButtonPosition` | `CameraButtonPosition: UDim2` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `CloseButtonPosition` | `CloseButtonPosition: UDim2` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `CloseWhenScreenshotTaken` | `CloseWhenScreenshotTaken: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ExperienceNameOverlayEnabled` | `ExperienceNameOverlayEnabled: bool` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `OverlayFont` | `OverlayFont: Font` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `UsernameOverlayEnabled` | `UsernameOverlayEnabled: bool` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Visible` | `Visible: bool` | State | Read=None; Write=None | ReadSafe | - |

### Script

- Superclass: `BaseScript`
- MemoryCategory: `Script`
- Tags: `-`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Source` | `Source: ProtectedString` | Data | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | - |
| Function | `GetHash` | `GetHash(): string` | - | LocalUserSecurity | Unsafe | - |

### ScriptBuilder

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 0


### ScriptChangeService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Event | `ScriptAdded` | `ScriptAdded(script: LuaSourceContainer)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ScriptBeingRemoved` | `ScriptBeingRemoved(script: LuaSourceContainer)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ScriptChanged` | `ScriptChanged(script: LuaSourceContainer, property: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ScriptFullNameChanged` | `ScriptFullNameChanged(script: LuaSourceContainer)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ScriptSourceChanged` | `ScriptSourceChanged(script: LuaSourceContainer)` | - | RobloxScriptSecurity | Unsafe | - |

### ScriptCloneWatcher

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### ScriptCloneWatcherHelper

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### ScriptCommitService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### ScriptContext

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 11

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ScriptsDisabled` | `ScriptsDisabled: bool` | State | Read=LocalUserSecurity; Write=LocalUserSecurity | ReadSafe | Hidden |
| Function | `AddCoreScriptLocal` | `AddCoreScriptLocal(name: string, parent: Instance): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ClearScriptProfilingData` | `ClearScriptProfilingData(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `DeserializeScriptProfilerString` | `DeserializeScriptProfilerString(jsonString: string): Dictionary` | - | RobloxScriptSecurity | Unsafe | CustomLuaState |
| Function | `GetCoverageStats` | `GetCoverageStats(): Array` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SaveScriptProfilingData` | `SaveScriptProfilingData(filename: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetTimeout` | `SetTimeout(seconds: double): null` | - | PluginSecurity | Unsafe | - |
| Function | `StartScriptProfiling` | `StartScriptProfiling(frequency: int?): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `StopScriptProfiling` | `StopScriptProfiling(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `Error` | `Error(message: string, stackTrace: string, script: Instance)` | - | None | Unsafe | - |
| Event | `ErrorDetailed` | `ErrorDetailed(message: string, stackTrace: string, script: Instance, details: string, securityLevel: int)` | - | RobloxScriptSecurity | Unsafe | - |

### ScriptDebugger

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 22

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CurrentLine` | `CurrentLine: int` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `IsDebugging` | `IsDebugging: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `IsPaused` | `IsPaused: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Script` | `Script: Instance` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `AddWatch` | `AddWatch(expression: string): Instance` | - | None | Unsafe | - |
| Function | `GetBreakpoints` | `GetBreakpoints(): Objects` | - | None | Unsafe | - |
| Function | `GetGlobals` | `GetGlobals(stackFrame: int = 0): Map` | - | None | Unsafe | - |
| Function | `GetLocals` | `GetLocals(stackFrame: int = 0): Map` | - | None | Unsafe | - |
| Function | `GetStack` | `GetStack(): Array` | - | None | Unsafe | - |
| Function | `GetUpvalues` | `GetUpvalues(stackFrame: int = 0): Map` | - | None | Unsafe | - |
| Function | `GetWatchValue` | `GetWatchValue(watch: Instance): Variant` | - | None | Unsafe | - |
| Function | `GetWatches` | `GetWatches(): Objects` | - | None | Unsafe | - |
| Function | `SetBreakpoint` | `SetBreakpoint(line: int, isContextDependentBreakpoint: bool): Instance` | - | None | Unsafe | - |
| Function | `SetGlobal` | `SetGlobal(name: string, value: Variant, stackFrame: int): null` | - | None | Unsafe | - |
| Function | `SetLocal` | `SetLocal(name: string, value: Variant, stackFrame: int = 0): null` | - | None | Unsafe | - |
| Function | `SetUpvalue` | `SetUpvalue(name: string, value: Variant, stackFrame: int = 0): null` | - | None | Unsafe | - |
| Event | `BreakpointAdded` | `BreakpointAdded(breakpoint: Instance)` | - | None | Unsafe | - |
| Event | `BreakpointRemoved` | `BreakpointRemoved(breakpoint: Instance)` | - | None | Unsafe | - |
| Event | `EncounteredBreak` | `EncounteredBreak(line: int, breakReason: BreakReason)` | - | None | Unsafe | - |
| Event | `Resuming` | `Resuming()` | - | None | Unsafe | - |
| Event | `WatchAdded` | `WatchAdded(watch: Instance)` | - | None | Unsafe | - |
| Event | `WatchRemoved` | `WatchRemoved(watch: Instance)` | - | None | Unsafe | - |

### ScriptDocument

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 18

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetInternalUri` | `GetInternalUri(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetLine` | `GetLine(lineIndex: int? = nil): string` | - | PluginSecurity | Unsafe | - |
| Function | `GetLineCount` | `GetLineCount(): int` | - | PluginSecurity | Unsafe | - |
| Function | `GetScript` | `GetScript(): LuaSourceContainer` | - | PluginSecurity | Unsafe | - |
| Function | `GetSelectedText` | `GetSelectedText(): string` | - | PluginSecurity | Unsafe | - |
| Function | `GetSelection` | `GetSelection(): Tuple` | - | PluginSecurity | Unsafe | - |
| Function | `GetSelectionEnd` | `GetSelectionEnd(): Tuple` | - | PluginSecurity | Unsafe | - |
| Function | `GetSelectionStart` | `GetSelectionStart(): Tuple` | - | PluginSecurity | Unsafe | - |
| Function | `GetText` | `GetText(startLine: int? = nil, startCharacter: int? = nil, endLine: int? = nil, endCharacter: int? = nil): string` | - | PluginSecurity | Unsafe | - |
| Function | `GetViewport` | `GetViewport(): Tuple` | - | PluginSecurity | Unsafe | - |
| Function | `HasSelectedText` | `HasSelectedText(): bool` | - | PluginSecurity | Unsafe | - |
| Function | `IsCommandBar` | `IsCommandBar(): bool` | - | PluginSecurity | Unsafe | - |
| Function | `CloseAsync` | `CloseAsync(): Tuple` | - | PluginSecurity | Unsafe | Yields |
| Function | `EditTextAsync` | `EditTextAsync(newText: string, startLine: int, startCharacter: int, endLine: int, endCharacter: int): Tuple` | - | PluginSecurity | Unsafe | Yields |
| Function | `ForceSetSelectionAsync` | `ForceSetSelectionAsync(cursorLine: int, cursorCharacter: int, anchorLine: int? = nil, anchorCharacter: int? = nil): Tuple` | - | PluginSecurity | Unsafe | Yields |
| Function | `RequestSetSelectionAsync` | `RequestSetSelectionAsync(cursorLine: int, cursorCharacter: int, anchorLine: int? = nil, anchorCharacter: int? = nil): Tuple` | - | PluginSecurity | Unsafe | Yields |
| Event | `SelectionChanged` | `SelectionChanged(positionLine: int64, positionCharacter: int64, anchorLine: int64, anchorCharacter: int64)` | - | PluginSecurity | Unsafe | - |
| Event | `ViewportChanged` | `ViewportChanged(startLine: int64, endLine: int64)` | - | PluginSecurity | Unsafe | - |

### ScriptEditorService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 12

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `DeregisterAutocompleteCallback` | `DeregisterAutocompleteCallback(name: string): null` | - | PluginSecurity | Unsafe | - |
| Function | `DeregisterScriptAnalysisCallback` | `DeregisterScriptAnalysisCallback(name: string): null` | - | PluginSecurity | Unsafe | - |
| Function | `FindScriptDocument` | `FindScriptDocument(script: LuaSourceContainer): ScriptDocument` | - | PluginSecurity | Unsafe | - |
| Function | `ForceReloadSource` | `ForceReloadSource(uri: string, newsrc: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetEditorSource` | `GetEditorSource(script: LuaSourceContainer): string` | - | PluginSecurity | Unsafe | - |
| Function | `GetScriptDocuments` | `GetScriptDocuments(): Objects` | - | PluginSecurity | Unsafe | - |
| Function | `RegisterAutocompleteCallback` | `RegisterAutocompleteCallback(name: string, priority: int, callbackFunction: Function): null` | - | PluginSecurity | Unsafe | - |
| Function | `RegisterScriptAnalysisCallback` | `RegisterScriptAnalysisCallback(name: string, priority: int, callbackFunction: Function): null` | - | PluginSecurity | Unsafe | - |
| Function | `OpenScriptDocumentAsync` | `OpenScriptDocumentAsync(script: LuaSourceContainer): Tuple` | - | PluginSecurity | Unsafe | Yields |
| Event | `TextDocumentDidChange` | `TextDocumentDidChange(document: ScriptDocument, changesArray: Variant)` | - | PluginSecurity | Unsafe | - |
| Event | `TextDocumentDidClose` | `TextDocumentDidClose(oldDocument: ScriptDocument)` | - | PluginSecurity | Unsafe | - |
| Event | `TextDocumentDidOpen` | `TextDocumentDidOpen(newDocument: ScriptDocument)` | - | PluginSecurity | Unsafe | - |

### ScriptRegistrationService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetSourceContainerByScriptGuid` | `GetSourceContainerByScriptGuid(guid: string): LuaSourceContainer` | - | RobloxScriptSecurity | Unsafe | - |

### ScriptRuntime

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 0


### ScriptService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### ScrollingFrame

- Superclass: `GuiObject`
- MemoryCategory: `Gui`
- Tags: `-`
- Member count: 24

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AbsoluteCanvasSize` | `AbsoluteCanvasSize: Vector2` | Scrolling | Read=None; Write=None | Unsafe | ReadOnly, NotReplicated |
| Property | `AbsoluteWindowSize` | `AbsoluteWindowSize: Vector2` | Scrolling | Read=None; Write=None | Unsafe | ReadOnly, NotReplicated |
| Property | `AutomaticCanvasSize` | `AutomaticCanvasSize: AutomaticSize` | Scrolling | Read=None; Write=None | ReadSafe | - |
| Property | `BottomImage` | `BottomImage: Content` | Scrolling | Read=None; Write=None | ReadSafe | - |
| Property | `CanvasPosition` | `CanvasPosition: Vector2` | Scrolling | Read=None; Write=None | ReadSafe | - |
| Property | `CanvasSize` | `CanvasSize: UDim2` | Scrolling | Read=None; Write=None | ReadSafe | - |
| Property | `ElasticBehavior` | `ElasticBehavior: ElasticBehavior` | Scrolling | Read=None; Write=None | ReadSafe | - |
| Property | `HorizontalBarRect` | `HorizontalBarRect: Rect` | Debugging | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `HorizontalScrollBarInset` | `HorizontalScrollBarInset: ScrollBarInset` | Scrolling | Read=None; Write=None | ReadSafe | - |
| Property | `MaxCanvasPosition` | `MaxCanvasPosition: Vector2` | Debugging | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `MidImage` | `MidImage: Content` | Scrolling | Read=None; Write=None | ReadSafe | - |
| Property | `ScrollBarImageColor3` | `ScrollBarImageColor3: Color3` | Scrolling | Read=None; Write=None | ReadSafe | - |
| Property | `ScrollBarImageTransparency` | `ScrollBarImageTransparency: float` | Scrolling | Read=None; Write=None | ReadSafe | - |
| Property | `ScrollBarThickness` | `ScrollBarThickness: int` | Scrolling | Read=None; Write=None | ReadSafe | - |
| Property | `ScrollVelocity` | `ScrollVelocity: Vector2` | Scrolling | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `ScrollingDirection` | `ScrollingDirection: ScrollingDirection` | Scrolling | Read=None; Write=None | ReadSafe | - |
| Property | `ScrollingEnabled` | `ScrollingEnabled: bool` | Scrolling | Read=None; Write=None | ReadSafe | - |
| Property | `TopImage` | `TopImage: Content` | Scrolling | Read=None; Write=None | ReadSafe | - |
| Property | `VerticalBarRect` | `VerticalBarRect: Rect` | Debugging | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `VerticalScrollBarInset` | `VerticalScrollBarInset: ScrollBarInset` | Scrolling | Read=None; Write=None | ReadSafe | - |
| Property | `VerticalScrollBarPosition` | `VerticalScrollBarPosition: VerticalScrollBarPosition` | Scrolling | Read=None; Write=None | ReadSafe | - |
| Function | `ClearInertialScrolling` | `ClearInertialScrolling(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetSampledInertialVelocity` | `GetSampledInertialVelocity(): Vector2` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ScrollToTop` | `ScrollToTop(): null` | - | RobloxScriptSecurity | Unsafe | - |

### Seat

- Superclass: `Part`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Disabled` | `Disabled: bool` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `Occupant` | `Occupant: Humanoid` | Control | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `Sit` | `Sit(humanoid: Instance): null` | - | None | Unsafe | - |

### Selection

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 13

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ActiveInstance` | `ActiveInstance: Instance` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `RenderMode` | `RenderMode: SelectionRenderMode` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `SelectionBoxThickness` | `SelectionBoxThickness: float` | Appearance | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `SelectionLineThickness` | `SelectionLineThickness: int` | Appearance | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `SelectionThickness` | `SelectionThickness: float` | Appearance | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `ShowActiveInstanceHighlight` | `ShowActiveInstanceHighlight: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Function | `Add` | `Add(instancesToAdd: Objects): null` | - | PluginSecurity | Unsafe | - |
| Function | `ClearTerrainSelectionHack` | `ClearTerrainSelectionHack(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Get` | `Get(): Objects` | - | PluginSecurity | Unsafe | - |
| Function | `Remove` | `Remove(instancesToRemove: Objects): null` | - | PluginSecurity | Unsafe | - |
| Function | `Set` | `Set(selection: Objects): null` | - | PluginSecurity | Unsafe | - |
| Function | `SetTerrainSelectionHack` | `SetTerrainSelectionHack(center: Vector3, size: Vector3): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `SelectionChanged` | `SelectionChanged()` | - | None | Unsafe | - |

### SelectionBox

- Superclass: `InstanceAdornment`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `LineThickness` | `LineThickness: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `StudioSelectionBox` | `StudioSelectionBox: bool` | Appearance | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `SurfaceColor` | `SurfaceColor: BrickColor` | Appearance | Read=None; Write=None | ReadSafe | Hidden, NotReplicated, Deprecated |
| Property | `SurfaceColor3` | `SurfaceColor3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `SurfaceTransparency` | `SurfaceTransparency: float` | Appearance | Read=None; Write=None | ReadSafe | - |

### SelectionHighlightManager

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### SelectionLasso

- Superclass: `GuiBase3d`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Humanoid` | `Humanoid: Humanoid` | Data | Read=None; Write=None | ReadSafe | - |

### SelectionPartLasso

- Superclass: `SelectionLasso`
- MemoryCategory: `Instances`
- Tags: `Deprecated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Part` | `Part: BasePart` | Data | Read=None; Write=None | ReadSafe | - |

### SelectionPointLasso

- Superclass: `SelectionLasso`
- MemoryCategory: `Instances`
- Tags: `Deprecated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Point` | `Point: Vector3` | Data | Read=None; Write=None | ReadSafe | - |

### SelectionSphere

- Superclass: `PVAdornment`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `SurfaceColor` | `SurfaceColor: BrickColor` | Appearance | Read=None; Write=None | ReadSafe | Hidden, NotReplicated, Deprecated |
| Property | `SurfaceColor3` | `SurfaceColor3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `SurfaceTransparency` | `SurfaceTransparency: float` | Appearance | Read=None; Write=None | ReadSafe | - |

### SensorBase

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `UpdateType` | `UpdateType: SensorUpdateType` | Settings | Read=None; Write=None | ReadSafe | - |
| Function | `Sense` | `Sense(): null` | - | None | Unsafe | Deprecated |
| Event | `OnSensorOutputChanged` | `OnSensorOutputChanged()` | - | None | Unsafe | - |

### ServerReplicator

- Superclass: `NetworkReplicator`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 0


### ServerScriptService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `LoadStringEnabled` | `LoadStringEnabled: bool` | Behavior | Read=None; Write=None | ReadSafe | NotReplicated, NotScriptable |

### ServerStorage

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### ServiceProvider

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotBrowsable`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `FindService` | `FindService(className: string): Instance` | - | None | Safe | - |
| Function | `GetService` | `GetService(className: string): Instance` | - | None | Unsafe | - |
| Function | `getService` | `getService(className: string): Instance` | - | None | Unsafe | Deprecated |
| Function | `service` | `service(className: string): Instance` | - | None | Unsafe | Deprecated |
| Event | `Close` | `Close()` | - | None | Unsafe | - |
| Event | `CloseLate` | `CloseLate()` | - | LocalUserSecurity | Unsafe | - |
| Event | `ServiceAdded` | `ServiceAdded(service: Instance)` | - | None | Unsafe | - |
| Event | `ServiceRemoving` | `ServiceRemoving(service: Instance)` | - | None | Unsafe | - |

### ServiceVisibilityService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `HiddenServices` | `HiddenServices: BinaryString` | Data | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | - |
| Property | `VisibleServices` | `VisibleServices: BinaryString` | Behavior | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | - |

### SessionService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 10

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetCreatedTimestampUtcMs` | `GetCreatedTimestampUtcMs(sid: string): int64` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetMetadata` | `GetMetadata(sid: string, key: string): Variant` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetRootSID` | `GetRootSID(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RemoveMetadata` | `RemoveMetadata(sid: string, key: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RemoveSession` | `RemoveSession(sid: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RemoveSessionsWithMetadataKey` | `RemoveSessionsWithMetadataKey(key: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ReplaceSession` | `ReplaceSession(sid: string, tag: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SessionExists` | `SessionExists(sid: string): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetMetadata` | `SetMetadata(sid: string, key: string, value: Variant): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetSession` | `SetSession(parentSid: string, childSid: string, tag: string): null` | - | RobloxScriptSecurity | Unsafe | - |

### SharedTableRegistry

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetSharedTable` | `GetSharedTable(name: string): SharedTable` | - | None | Safe | - |
| Function | `SetSharedTable` | `SetSharedTable(name: string, st: SharedTable?): null` | - | None | Safe | - |

### Shirt

- Superclass: `Clothing`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ShirtTemplate` | `ShirtTemplate: Content` | Appearance | Read=None; Write=None | ReadSafe | - |

### ShirtGraphic

- Superclass: `CharacterAppearance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Color3` | `Color3: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Graphic` | `Graphic: Content` | Appearance | Read=None; Write=None | ReadSafe | - |

### ShorelineUpgraderService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `Cancel` | `Cancel(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Start` | `Start(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `Status` | `Status(progressRatio: float)` | - | RobloxScriptSecurity | Unsafe | - |

### SkateboardController

- Superclass: `Controller`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Steer` | `Steer: float` | Axes | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Throttle` | `Throttle: float` | Axes | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Event | `AxisChanged` | `AxisChanged(axis: string)` | - | None | Unsafe | - |

### SkateboardPlatform

- Superclass: `Part`
- MemoryCategory: `PhysicsParts`
- Tags: `Deprecated`
- Member count: 11

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Controller` | `Controller: SkateboardController` | Control | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `ControllingHumanoid` | `ControllingHumanoid: Humanoid` | Control | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Steer` | `Steer: int` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `StickyWheels` | `StickyWheels: bool` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `Throttle` | `Throttle: int` | Control | Read=None; Write=None | ReadSafe | - |
| Function | `ApplySpecificImpulse` | `ApplySpecificImpulse(impulseWorld: Vector3): null` | - | None | Unsafe | - |
| Event | `Equipped` | `Equipped(humanoid: Instance, skateboardController: Instance)` | - | None | Unsafe | - |
| Event | `MoveStateChanged` | `MoveStateChanged(newState: MoveState, oldState: MoveState)` | - | None | Unsafe | - |
| Event | `Unequipped` | `Unequipped(humanoid: Instance)` | - | None | Unsafe | - |
| Event | `equipped` | `equipped(humanoid: Instance, skateboardController: Instance)` | - | None | Unsafe | Deprecated |
| Event | `unequipped` | `unequipped(humanoid: Instance)` | - | None | Unsafe | Deprecated |

### Skin

- Superclass: `CharacterAppearance`
- MemoryCategory: `Instances`
- Tags: `Deprecated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `SkinColor` | `SkinColor: BrickColor` | Appearance | Read=None; Write=None | ReadSafe | - |

### Sky

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 12

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CelestialBodiesShown` | `CelestialBodiesShown: bool` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `MoonAngularSize` | `MoonAngularSize: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `MoonTextureId` | `MoonTextureId: Content` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `SkyboxBk` | `SkyboxBk: Content` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `SkyboxDn` | `SkyboxDn: Content` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `SkyboxFt` | `SkyboxFt: Content` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `SkyboxLf` | `SkyboxLf: Content` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `SkyboxRt` | `SkyboxRt: Content` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `SkyboxUp` | `SkyboxUp: Content` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `StarCount` | `StarCount: int` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `SunAngularSize` | `SunAngularSize: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `SunTextureId` | `SunTextureId: Content` | Appearance | Read=None; Write=None | ReadSafe | - |

### SlidingBallConstraint

- Superclass: `Constraint`
- MemoryCategory: `PhysicsParts`
- Tags: `NotCreatable`
- Member count: 14

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ActuatorType` | `ActuatorType: ActuatorType` | Slider | Read=None; Write=None | ReadSafe | - |
| Property | `CurrentPosition` | `CurrentPosition: float` | Derived | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `LimitsEnabled` | `LimitsEnabled: bool` | Slider | Read=None; Write=None | ReadSafe | - |
| Property | `LinearResponsiveness` | `LinearResponsiveness: float` | Servo | Read=None; Write=None | ReadSafe | - |
| Property | `LowerLimit` | `LowerLimit: float` | Limits | Read=None; Write=None | ReadSafe | - |
| Property | `MotorMaxAcceleration` | `MotorMaxAcceleration: float` | Motor | Read=None; Write=None | ReadSafe | - |
| Property | `MotorMaxForce` | `MotorMaxForce: float` | Motor | Read=None; Write=None | ReadSafe | - |
| Property | `Restitution` | `Restitution: float` | Limits | Read=None; Write=None | ReadSafe | - |
| Property | `ServoMaxForce` | `ServoMaxForce: float` | Servo | Read=None; Write=None | ReadSafe | - |
| Property | `Size` | `Size: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Speed` | `Speed: float` | Servo | Read=None; Write=None | ReadSafe | - |
| Property | `TargetPosition` | `TargetPosition: float` | Servo | Read=None; Write=None | ReadSafe | - |
| Property | `UpperLimit` | `UpperLimit: float` | Limits | Read=None; Write=None | ReadSafe | - |
| Property | `Velocity` | `Velocity: float` | Motor | Read=None; Write=None | ReadSafe | - |

### Smoke

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Color` | `Color: Color3` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Enabled` | `Enabled: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Opacity` | `Opacity: float` | Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `RiseVelocity` | `RiseVelocity: float` | Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Size` | `Size: float` | Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `TimeScale` | `TimeScale: float` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `FastForward` | `FastForward(numFrames: int): null` | - | RobloxScriptSecurity | Unsafe | - |

### SmoothVoxelsUpgraderService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `Cancel` | `Cancel(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Start` | `Start(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `Status` | `Status(progressRatio: float)` | - | RobloxScriptSecurity | Unsafe | - |

### Snap

- Superclass: `JointInstance`
- MemoryCategory: `PhysicsParts`
- Tags: `Deprecated`
- Member count: 0


### SnippetService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### SocialService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 16

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `HideSelfView` | `HideSelfView(): null` | - | None | Unsafe | - |
| Function | `InvokeGameInvitePromptClosed` | `InvokeGameInvitePromptClosed(player: Instance, recipientIds: Array): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `InvokeIrisInvite` | `InvokeIrisInvite(player: Instance, tag: string, irisParticipantIds: Array): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `InvokeIrisInvitePromptClosed` | `InvokeIrisInvitePromptClosed(player: Instance): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PromptGameInvite` | `PromptGameInvite(player: Instance, experienceInviteOptions: Instance = nil): null` | - | None | Unsafe | - |
| Function | `PromptIrisInvite` | `PromptIrisInvite(player: Instance, tag: string): null` | - | None | Unsafe | - |
| Function | `ShowSelfView` | `ShowSelfView(selfViewPosition: SelfViewPosition = LastPosition): null` | - | None | Unsafe | - |
| Function | `CanSendGameInviteAsync` | `CanSendGameInviteAsync(player: Instance, recipientId: int64 = 0): bool` | - | None | Unsafe | Yields |
| Function | `CanSendIrisInviteAsync` | `CanSendIrisInviteAsync(player: Instance): bool` | - | None | Unsafe | Yields |
| Event | `GameInvitePromptClosed` | `GameInvitePromptClosed(player: Instance, recipientIds: Array)` | - | None | Unsafe | - |
| Event | `IrisInvitePromptClosed` | `IrisInvitePromptClosed(player: Instance)` | - | None | Unsafe | - |
| Event | `PromptInviteRequested` | `PromptInviteRequested(player: Instance, experienceInviteOptions: Instance)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `PromptIrisInviteRequested` | `PromptIrisInviteRequested(player: Instance, tag: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `SelfViewHidden` | `SelfViewHidden()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `SelfViewVisible` | `SelfViewVisible(selfViewPosition: SelfViewPosition)` | - | RobloxScriptSecurity | Unsafe | - |
| Callback | `OnIrisInviteInvoked` | `OnIrisInviteInvoked(tag: string, irisParticipantIds: Array): Instance` | - | None | Unsafe | - |

### SolidModelContentProvider

- Superclass: `CacheableContentProvider`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### Sound

- Superclass: `Instance`
- MemoryCategory: `Internal`
- Tags: `-`
- Member count: 42

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ChannelCount` | `ChannelCount: int` | Asset | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | ReadOnly, NotReplicated, NotBrowsable |
| Property | `EmitterSize` | `EmitterSize: float` | Data | Read=None; Write=None | ReadSafe | Deprecated |
| Property | `IsLoaded` | `IsLoaded: bool` | Asset | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `IsPaused` | `IsPaused: bool` | Playback | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `IsPlaying` | `IsPlaying: bool` | Playback | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `IsSpatial` | `IsSpatial: bool` | Behavior | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `LoopRegion` | `LoopRegion: NumberRange` | Regions | Read=None; Write=None | ReadSafe | - |
| Property | `Looped` | `Looped: bool` | Playback | Read=None; Write=None | ReadSafe | - |
| Property | `MaxDistance` | `MaxDistance: float` | Data | Read=None; Write=None | ReadSafe | Deprecated |
| Property | `MinDistance` | `MinDistance: float` | Data | Read=None; Write=None | ReadSafe | Deprecated |
| Property | `Pitch` | `Pitch: float` | Data | Read=None; Write=None | ReadSafe | Deprecated |
| Property | `PlayOnRemove` | `PlayOnRemove: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `PlaybackLoudness` | `PlaybackLoudness: double` | Playback | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `PlaybackRegion` | `PlaybackRegion: NumberRange` | Regions | Read=None; Write=None | ReadSafe | - |
| Property | `PlaybackRegionsEnabled` | `PlaybackRegionsEnabled: bool` | Playback | Read=None; Write=None | ReadSafe | - |
| Property | `PlaybackSpeed` | `PlaybackSpeed: float` | Playback | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Playing` | `Playing: bool` | Playback | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `RollOffGain` | `RollOffGain: float` | Playback | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `RollOffMaxDistance` | `RollOffMaxDistance: float` | Emitter | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `RollOffMinDistance` | `RollOffMinDistance: float` | Emitter | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `RollOffMode` | `RollOffMode: RollOffMode` | Emitter | Read=None; Write=None | ReadSafe | - |
| Property | `SoundGroup` | `SoundGroup: SoundGroup` | Routing | Read=None; Write=None | ReadSafe | - |
| Property | `SoundId` | `SoundId: Content` | Asset | Read=None; Write=None | ReadSafe | - |
| Property | `TimeLength` | `TimeLength: double` | Asset | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `TimePosition` | `TimePosition: double` | Playback | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `UsageContextPermission` | `UsageContextPermission: UsageContext` | Behavior | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `Volume` | `Volume: float` | Playback | Read=None; Write=None | ReadSafe | - |
| Property | `isPlaying` | `isPlaying: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated, Deprecated |
| Function | `Pause` | `Pause(): null` | - | None | Unsafe | - |
| Function | `Play` | `Play(): null` | - | None | Unsafe | - |
| Function | `Resume` | `Resume(): null` | - | None | Unsafe | - |
| Function | `Stop` | `Stop(): null` | - | None | Unsafe | - |
| Function | `pause` | `pause(): null` | - | None | Unsafe | Deprecated |
| Function | `play` | `play(): null` | - | None | Unsafe | Deprecated |
| Function | `stop` | `stop(): null` | - | None | Unsafe | Deprecated |
| Event | `DidLoop` | `DidLoop(soundId: string, numOfTimesLooped: int)` | - | None | Unsafe | - |
| Event | `Ended` | `Ended(soundId: string)` | - | None | Unsafe | - |
| Event | `Loaded` | `Loaded(soundId: string)` | - | None | Unsafe | - |
| Event | `Paused` | `Paused(soundId: string)` | - | None | Unsafe | - |
| Event | `Played` | `Played(soundId: string)` | - | None | Unsafe | - |
| Event | `Resumed` | `Resumed(soundId: string)` | - | None | Unsafe | - |
| Event | `Stopped` | `Stopped(soundId: string)` | - | None | Unsafe | - |

### SoundEffect

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Enabled` | `Enabled: bool` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Priority` | `Priority: int` | State | Read=None; Write=None | ReadSafe | - |

### SoundGroup

- Superclass: `Instance`
- MemoryCategory: `Internal`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Volume` | `Volume: float` | State | Read=None; Write=None | ReadSafe | - |

### SoundService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 21

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AmbientReverb` | `AmbientReverb: ReverbType` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `DistanceFactor` | `DistanceFactor: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `DopplerScale` | `DopplerScale: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `RespectFilteringEnabled` | `RespectFilteringEnabled: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `RolloffScale` | `RolloffScale: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `VolumetricAudio` | `VolumetricAudio: VolumetricAudio` | Data | Read=None; Write=None | ReadSafe | NotScriptable |
| Function | `BeginRecording` | `BeginRecording(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetInputDevice` | `GetInputDevice(): Tuple` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetInputDevices` | `GetInputDevices(): Tuple` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetListener` | `GetListener(): Tuple` | - | None | Unsafe | - |
| Function | `GetOutputDevice` | `GetOutputDevice(): Tuple` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetOutputDevices` | `GetOutputDevices(): Tuple` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetSoundMemoryData` | `GetSoundMemoryData(): Dictionary` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PlayLocalSound` | `PlayLocalSound(sound: Instance): null` | - | None | Unsafe | - |
| Function | `SetInputDevice` | `SetInputDevice(name: string, guid: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetListener` | `SetListener(listenerType: ListenerType, listener: Tuple): null` | - | None | Unsafe | - |
| Function | `SetOutputDevice` | `SetOutputDevice(name: string, guid: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetRecordingDevice` | `SetRecordingDevice(deviceIndex: int): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `EndRecording` | `EndRecording(): Dictionary` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `GetRecordingDevices` | `GetRecordingDevices(): Dictionary` | - | RobloxScriptSecurity | Unsafe | Yields |
| Event | `DeviceListChanged` | `DeviceListChanged(newDevices: Tuple)` | - | RobloxScriptSecurity | Unsafe | - |

### Sparkles

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Color` | `Color: Color3` | Data | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `Enabled` | `Enabled: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `SparkleColor` | `SparkleColor: Color3` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `TimeScale` | `TimeScale: float` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `FastForward` | `FastForward(numFrames: int): null` | - | RobloxScriptSecurity | Unsafe | - |

### SpawnerService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### SpawnLocation

- Superclass: `Part`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AllowTeamChangeOnTouch` | `AllowTeamChangeOnTouch: bool` | Teams | Read=None; Write=None | ReadSafe | - |
| Property | `Duration` | `Duration: int` | Forcefield | Read=None; Write=None | ReadSafe | - |
| Property | `Enabled` | `Enabled: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `Neutral` | `Neutral: bool` | Teams | Read=None; Write=None | ReadSafe | - |
| Property | `TeamColor` | `TeamColor: BrickColor` | Teams | Read=None; Write=None | ReadSafe | - |

### SpecialMesh

- Superclass: `FileMesh`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `MeshType` | `MeshType: MeshType` | Data | Read=None; Write=None | ReadSafe | - |

### SphereHandleAdornment

- Superclass: `HandleAdornment`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Radius` | `Radius: float` | Data | Read=None; Write=None | ReadSafe | - |

### SpotLight

- Superclass: `Light`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Angle` | `Angle: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Face` | `Face: NormalId` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Range` | `Range: float` | Appearance | Read=None; Write=None | ReadSafe | - |

### SpringConstraint

- Superclass: `Constraint`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 11

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Coils` | `Coils: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `CurrentLength` | `CurrentLength: float` | Derived | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Damping` | `Damping: float` | Spring | Read=None; Write=None | ReadSafe | - |
| Property | `FreeLength` | `FreeLength: float` | Spring | Read=None; Write=None | ReadSafe | - |
| Property | `LimitsEnabled` | `LimitsEnabled: bool` | Spring | Read=None; Write=None | ReadSafe | - |
| Property | `MaxForce` | `MaxForce: float` | Spring | Read=None; Write=None | ReadSafe | - |
| Property | `MaxLength` | `MaxLength: float` | Limits | Read=None; Write=None | ReadSafe | - |
| Property | `MinLength` | `MinLength: float` | Limits | Read=None; Write=None | ReadSafe | - |
| Property | `Radius` | `Radius: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Stiffness` | `Stiffness: float` | Spring | Read=None; Write=None | ReadSafe | - |
| Property | `Thickness` | `Thickness: float` | Appearance | Read=None; Write=None | ReadSafe | - |

### StackFrame

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 9

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `FrameId` | `FrameId: int` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `FrameName` | `FrameName: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `FrameType` | `FrameType: DebuggerFrameType` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Globals` | `Globals: DebuggerVariable` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Line` | `Line: int` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Locals` | `Locals: DebuggerVariable` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Populated` | `Populated: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Script` | `Script: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Upvalues` | `Upvalues: DebuggerVariable` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |

### StandalonePluginScripts

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### StandardPages

- Superclass: `Pages`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 0


### StarterCharacterScripts

- Superclass: `StarterPlayerScripts`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 0


### StarterGear

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### StarterGui

- Superclass: `BasePlayerGui`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 13

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ProcessUserInput` | `ProcessUserInput: bool` | Behavior | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `ResetPlayerGuiOnSpawn` | `ResetPlayerGuiOnSpawn: bool` | Data | Read=None; Write=None | ReadSafe | Deprecated |
| Property | `RtlTextSupport` | `RtlTextSupport: RtlTextSupport` | Behavior | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `ScreenOrientation` | `ScreenOrientation: ScreenOrientation` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ShowDevelopmentGui` | `ShowDevelopmentGui: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `VirtualCursorMode` | `VirtualCursorMode: VirtualCursorMode` | Behavior | Read=None; Write=None | ReadSafe | NotScriptable |
| Function | `GetCoreGuiEnabled` | `GetCoreGuiEnabled(coreGuiType: CoreGuiType): bool` | - | None | Unsafe | - |
| Function | `RegisterGetCore` | `RegisterGetCore(parameterName: string, getFunction: Function): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RegisterSetCore` | `RegisterSetCore(parameterName: string, setFunction: Function): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetCore` | `SetCore(parameterName: string, value: Variant): null` | - | None | Unsafe | - |
| Function | `SetCoreGuiEnabled` | `SetCoreGuiEnabled(coreGuiType: CoreGuiType, enabled: bool): null` | - | None | Unsafe | - |
| Function | `GetCore` | `GetCore(parameterName: string): Variant` | - | None | Unsafe | Yields |
| Event | `CoreGuiChangedSignal` | `CoreGuiChangedSignal(coreGuiType: CoreGuiType, enabled: bool)` | - | RobloxScriptSecurity | Unsafe | - |

### StarterPack

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### StarterPlayer

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 43

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AllowCustomAnimations` | `AllowCustomAnimations: bool` | Character | Read=None; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `AutoJumpEnabled` | `AutoJumpEnabled: bool` | Mobile | Read=None; Write=None | ReadSafe | - |
| Property | `AvatarJointUpgrade` | `AvatarJointUpgrade: AvatarJointUpgrade` | Character | Read=None; Write=None | ReadSafe | NotBrowsable |
| Property | `CameraMaxZoomDistance` | `CameraMaxZoomDistance: float` | Camera | Read=None; Write=None | ReadSafe | - |
| Property | `CameraMinZoomDistance` | `CameraMinZoomDistance: float` | Camera | Read=None; Write=None | ReadSafe | - |
| Property | `CameraMode` | `CameraMode: CameraMode` | Camera | Read=None; Write=None | ReadSafe | - |
| Property | `CharacterJumpHeight` | `CharacterJumpHeight: float` | Character Jump Settings | Read=None; Write=None | ReadSafe | - |
| Property | `CharacterJumpPower` | `CharacterJumpPower: float` | Character Jump Settings | Read=None; Write=None | ReadSafe | - |
| Property | `CharacterMaxSlopeAngle` | `CharacterMaxSlopeAngle: float` | Character | Read=None; Write=None | ReadSafe | - |
| Property | `CharacterUseJumpPower` | `CharacterUseJumpPower: bool` | Character Jump Settings | Read=None; Write=None | ReadSafe | - |
| Property | `CharacterWalkSpeed` | `CharacterWalkSpeed: float` | Character | Read=None; Write=None | ReadSafe | - |
| Property | `DeathStyle` | `DeathStyle: DeathStyle` | Character | Read=None; Write=None | ReadSafe | NotBrowsable |
| Property | `DevCameraOcclusionMode` | `DevCameraOcclusionMode: DevCameraOcclusionMode` | Camera | Read=None; Write=None | ReadSafe | - |
| Property | `DevComputerCameraMovementMode` | `DevComputerCameraMovementMode: DevComputerCameraMovementMode` | Camera | Read=None; Write=None | ReadSafe | - |
| Property | `DevComputerMovementMode` | `DevComputerMovementMode: DevComputerMovementMode` | Controls | Read=None; Write=None | ReadSafe | - |
| Property | `DevTouchCameraMovementMode` | `DevTouchCameraMovementMode: DevTouchCameraMovementMode` | Camera | Read=None; Write=None | ReadSafe | - |
| Property | `DevTouchMovementMode` | `DevTouchMovementMode: DevTouchMovementMode` | Controls | Read=None; Write=None | ReadSafe | - |
| Property | `EnableDynamicHeads` | `EnableDynamicHeads: LoadDynamicHeads` | Character | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `EnableMouseLockOption` | `EnableMouseLockOption: bool` | Controls | Read=None; Write=None | ReadSafe | - |
| Property | `GameSettingsAssetIDFace` | `GameSettingsAssetIDFace: int64` | Character | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `GameSettingsAssetIDHead` | `GameSettingsAssetIDHead: int64` | Character | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `GameSettingsAssetIDLeftArm` | `GameSettingsAssetIDLeftArm: int64` | Character | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `GameSettingsAssetIDLeftLeg` | `GameSettingsAssetIDLeftLeg: int64` | Character | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `GameSettingsAssetIDPants` | `GameSettingsAssetIDPants: int64` | Character | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `GameSettingsAssetIDRightArm` | `GameSettingsAssetIDRightArm: int64` | Character | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `GameSettingsAssetIDRightLeg` | `GameSettingsAssetIDRightLeg: int64` | Character | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `GameSettingsAssetIDShirt` | `GameSettingsAssetIDShirt: int64` | Character | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `GameSettingsAssetIDTeeShirt` | `GameSettingsAssetIDTeeShirt: int64` | Character | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `GameSettingsAssetIDTorso` | `GameSettingsAssetIDTorso: int64` | Character | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `GameSettingsAvatar` | `GameSettingsAvatar: GameAvatarType` | Character | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `GameSettingsR15Collision` | `GameSettingsR15Collision: R15CollisionType` | Character | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `GameSettingsScaleRangeBodyType` | `GameSettingsScaleRangeBodyType: NumberRange` | Character | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `GameSettingsScaleRangeHead` | `GameSettingsScaleRangeHead: NumberRange` | Character | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `GameSettingsScaleRangeHeight` | `GameSettingsScaleRangeHeight: NumberRange` | Character | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `GameSettingsScaleRangeProportion` | `GameSettingsScaleRangeProportion: NumberRange` | Character | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `GameSettingsScaleRangeWidth` | `GameSettingsScaleRangeWidth: NumberRange` | Character | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `HealthDisplayDistance` | `HealthDisplayDistance: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `HumanoidStateMachineMode` | `HumanoidStateMachineMode: HumanoidStateMachineMode` | Controls | Read=None; Write=None | ReadSafe | NotBrowsable |
| Property | `LoadCharacterAppearance` | `LoadCharacterAppearance: bool` | Character | Read=None; Write=None | ReadSafe | - |
| Property | `LoadCharacterLayeredClothing` | `LoadCharacterLayeredClothing : LoadCharacterLayeredClothing` | Character | Read=None; Write=None | ReadSafe | NotReplicated, NotScriptable |
| Property | `NameDisplayDistance` | `NameDisplayDistance: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `UserEmotesEnabled` | `UserEmotesEnabled: bool` | Character | Read=None; Write=None | ReadSafe | - |
| Function | `ClearDefaults` | `ClearDefaults(): null` | - | RobloxScriptSecurity | Unsafe | - |

### StarterPlayerScripts

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 0


### Stats

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 14

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ContactsCount` | `ContactsCount: int` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `DataReceiveKbps` | `DataReceiveKbps: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `DataSendKbps` | `DataSendKbps: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `HeartbeatTimeMs` | `HeartbeatTimeMs: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `InstanceCount` | `InstanceCount: int` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `MovingPrimitivesCount` | `MovingPrimitivesCount: int` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `PhysicsReceiveKbps` | `PhysicsReceiveKbps: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `PhysicsSendKbps` | `PhysicsSendKbps: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `PhysicsStepTimeMs` | `PhysicsStepTimeMs: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `PrimitivesCount` | `PrimitivesCount: int` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `GetBrowserTrackerId` | `GetBrowserTrackerId(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetMemoryUsageMbForTag` | `GetMemoryUsageMbForTag(tag: DeveloperMemoryTag): float` | - | None | Unsafe | - |
| Function | `GetTotalMemoryUsageMb` | `GetTotalMemoryUsageMb(): float` | - | None | Unsafe | - |
| Function | `GetPaginatedMemoryByTexture` | `GetPaginatedMemoryByTexture(queryType: TextureQueryType, pageIndex: int, pageSize: int): Dictionary` | - | RobloxScriptSecurity | Unsafe | Yields |

### StatsItem

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `DisplayName` | `DisplayName: string` | Data | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Function | `GetValue` | `GetValue(): double` | - | PluginSecurity | Unsafe | - |
| Function | `GetValueString` | `GetValueString(): string` | - | PluginSecurity | Unsafe | - |

### Status

- Superclass: `Model`
- MemoryCategory: `PhysicsParts`
- Tags: `NotCreatable, Deprecated`
- Member count: 0


### StopWatchReporter

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `FinishTask` | `FinishTask(taskId: int): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SendReport` | `SendReport(reportName: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `StartTask` | `StartTask(reportName: string, taskName: string): int` | - | RobloxScriptSecurity | Unsafe | - |

### StringValue

- Superclass: `ValueBase`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Value` | `Value: string` | Data | Read=None; Write=None | ReadSafe | - |
| Event | `Changed` | `Changed(value: string)` | - | None | Unsafe | - |
| Event | `changed` | `changed(value: string)` | - | None | Unsafe | Deprecated |

### Studio

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 145

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `"TODO" Color` | `"TODO" Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `"function" Color` | `"function" Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `"local" Color` | `"local" Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `"nil" Color` | `"nil" Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `"self" Color` | `"self" Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Active Color` | `Active Color: Color3` | Tools | Read=None; Write=None | ReadSafe | - |
| Property | `Active Hover Over Color` | `Active Hover Over Color: Color3` | Tools | Read=None; Write=None | ReadSafe | - |
| Property | `Always Save Script Changes` | `Always Save Script Changes: bool` | General | Read=None; Write=None | ReadSafe | - |
| Property | `Animate Hover Over` | `Animate Hover Over: bool` | Tools | Read=None; Write=None | ReadSafe | - |
| Property | `Auto Clean Empty Line` | `Auto Clean Empty Line: bool` | Script Editor | Read=None; Write=None | ReadSafe | - |
| Property | `Auto Closing Brackets` | `Auto Closing Brackets: bool` | Script Editor | Read=None; Write=None | ReadSafe | - |
| Property | `Auto Closing Quotes` | `Auto Closing Quotes: bool` | Script Editor | Read=None; Write=None | ReadSafe | - |
| Property | `Auto Delete Closing Brackets and Quotes` | `Auto Delete Closing Brackets and Quotes: bool` | Script Editor | Read=None; Write=None | ReadSafe | - |
| Property | `Auto Indent Rule` | `Auto Indent Rule: AutoIndentRule` | Script Editor | Read=None; Write=None | ReadSafe | - |
| Property | `Auto-Recovery Enabled` | `Auto-Recovery Enabled: bool` | Auto-Recovery | Read=None; Write=None | ReadSafe | - |
| Property | `Auto-Recovery Interval (Minutes)` | `Auto-Recovery Interval (Minutes): int` | Auto-Recovery | Read=None; Write=None | ReadSafe | - |
| Property | `Auto-Recovery Path` | `Auto-Recovery Path: QDir` | Auto-Recovery | Read=None; Write=None | ReadSafe | - |
| Property | `Automatically commit locked scripts when you save or publish to Roblox` | `Automatically commit locked scripts when you save or publish to Roblox: bool` | Script Editor | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `Automatically trigger AI Code Completion` | `Automatically trigger AI Code Completion: bool` | Script Editor | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `Background Color` | `Background Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Basic Objects Display Mode` | `Basic Objects Display Mode: ListDisplayMode` | General | Read=None; Write=None | ReadSafe | - |
| Property | `Bool Color` | `Bool Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Bracket Color` | `Bracket Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Built-in Function Color` | `Built-in Function Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Camera Mouse Wheel Speed` | `Camera Mouse Wheel Speed: float` | Camera | Read=None; Write=None | ReadSafe | - |
| Property | `Camera Pan Speed` | `Camera Pan Speed: float` | Camera | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `Camera Shift Speed` | `Camera Shift Speed: float` | Camera | Read=None; Write=None | ReadSafe | - |
| Property | `Camera Speed` | `Camera Speed: float` | Camera | Read=None; Write=None | ReadSafe | - |
| Property | `Camera Zoom to Mouse Position` | `Camera Zoom to Mouse Position: bool` | Camera | Read=None; Write=None | ReadSafe | - |
| Property | `Clear Output On Start` | `Clear Output On Start: bool` | Output | Read=None; Write=None | ReadSafe | - |
| Property | `CommandBarLocalState` | `CommandBarLocalState: bool` | Lua Debugger | Read=None; Write=None | ReadSafe | - |
| Property | `Comment Color` | `Comment Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Current Line Highlight Color` | `Current Line Highlight Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Debugger Current Line Color` | `Debugger Current Line Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Debugger Error Line Color` | `Debugger Error Line Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `DefaultScriptFileDir` | `DefaultScriptFileDir: QDir` | Directories | Read=None; Write=None | ReadSafe | - |
| Property | `DeprecatedObjectsShown` | `DeprecatedObjectsShown: bool` | Browsing | Read=None; Write=None | ReadSafe | - |
| Property | `DisplayLanguage` | `DisplayLanguage: string` | General | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `Doc View Code Background Color` | `Doc View Code Background Color: Color3` | Script Editor Colors | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `Enable Autocomplete` | `Enable Autocomplete: bool` | Script Editor | Read=None; Write=None | ReadSafe | - |
| Property | `Enable Autocomplete Doc View` | `Enable Autocomplete Doc View: bool` | Script Editor | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `Enable CoreScript Debugger` | `Enable CoreScript Debugger: bool` | Advanced | Read=None; Write=None | ReadSafe | - |
| Property | `Enable Http Sandboxing` | `Enable Http Sandboxing: bool` | Advanced | Read=None; Write=None | ReadSafe | - |
| Property | `Enable Internal Beta Features` | `Enable Internal Beta Features: bool` | Advanced | Read=None; Write=None | ReadSafe | - |
| Property | `Enable Internal Features` | `Enable Internal Features: bool` | Advanced | Read=None; Write=None | ReadSafe | - |
| Property | `Enable Script Analysis` | `Enable Script Analysis: bool` | Script Editor | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `Enable Scrollbar Markers` | `Enable Scrollbar Markers: bool` | Script Editor | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `Enable Signature Help` | `Enable Signature Help: bool` | Script Editor | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `Enable Signature Help Doc View` | `Enable Signature Help Doc View: bool` | Script Editor | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `Enable Temporary Tabs` | `Enable Temporary Tabs: bool` | Script Editor | Read=None; Write=None | ReadSafe | - |
| Property | `Enable Temporary Tabs In Explorer` | `Enable Temporary Tabs In Explorer: bool` | Script Editor | Read=None; Write=None | ReadSafe | - |
| Property | `Enable Type Hover` | `Enable Type Hover: bool` | Script Editor | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `EnableIndentationRulers` | `EnableIndentationRulers: bool` | Script Editor | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `EnableOnTypeAutocomplete` | `EnableOnTypeAutocomplete: bool` | Script Editor | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `Error Color` | `Error Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Find Selection Background Color` | `Find Selection Background Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Font` | `Font: QFont` | Script Editor | Read=None; Write=None | ReadSafe | - |
| Property | `Format On Paste` | `Format On Paste: bool` | Script Editor | Read=None; Write=None | ReadSafe | - |
| Property | `Format On Type` | `Format On Type: bool` | Script Editor | Read=None; Write=None | ReadSafe | - |
| Property | `Function Name Color` | `Function Name Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Highlight Current Line` | `Highlight Current Line: bool` | Script Editor | Read=None; Write=None | ReadSafe | - |
| Property | `Highlight Occurances` | `Highlight Occurances: bool` | Script Editor | Read=None; Write=None | ReadSafe | - |
| Property | `HintColor` | `HintColor: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Hover Animate Speed` | `Hover Animate Speed: HoverAnimateSpeed` | Tools | Read=None; Write=None | ReadSafe | - |
| Property | `Hover Box Thickness` | `Hover Box Thickness: float` | Tools | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | - |
| Property | `Hover Line Thickness` | `Hover Line Thickness: int` | Tools | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | - |
| Property | `Hover Over Color` | `Hover Over Color: Color3` | Tools | Read=None; Write=None | ReadSafe | - |
| Property | `IconOverrideDir` | `IconOverrideDir: QDir` | Directories | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `Indent Using Spaces` | `Indent Using Spaces: bool` | Script Editor | Read=None; Write=None | ReadSafe | - |
| Property | `IndentationRulerColor` | `IndentationRulerColor: Color3` | Script Editor Colors | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | NotReplicated |
| Property | `InformationColor` | `InformationColor: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Keyword Color` | `Keyword Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Line Thickness` | `Line Thickness: float` | Primary Part | Read=None; Write=None | ReadSafe | - |
| Property | `LocalAssetsFolder` | `LocalAssetsFolder: QDir` | Directories | Read=None; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `LuaDebuggerEnabled` | `LuaDebuggerEnabled: bool` | Lua Debugger | Read=None; Write=None | ReadSafe | - |
| Property | `LuaDebuggerEnabledAtStartup` | `LuaDebuggerEnabledAtStartup: bool` | Lua Debugger | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Luau Keyword Color` | `Luau Keyword Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Main Volume` | `Main Volume: float` | Audio | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `Matching Word Background Color` | `Matching Word Background Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Maximum Output Lines` | `Maximum Output Lines: int` | Output | Read=None; Write=None | ReadSafe | - |
| Property | `Menu Item Background Color` | `Menu Item Background Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Method Color` | `Method Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Number Color` | `Number Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Only Play Audio from Window in Focus` | `Only Play Audio from Window in Focus: bool` | Audio | Read=None; Write=None | ReadSafe | - |
| Property | `Operator Color` | `Operator Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Output Font` | `Output Font: QFont` | Output | Read=None; Write=None | ReadSafe | - |
| Property | `Output Layout Mode` | `Output Layout Mode: OutputLayoutMode` | Output | Read=None; Write=None | ReadSafe | - |
| Property | `PermissionLevelShown` | `PermissionLevelShown: PermissionLevelShown` | Browsing | Read=None; Write=None | ReadSafe | - |
| Property | `Physical Draggers Select Scope By Default` | `Physical Draggers Select Scope By Default: bool` | Tools | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `Pivot Snap To Geometry Color` | `Pivot Snap To Geometry Color: Color3` | Tools | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | - |
| Property | `PluginDebuggingEnabled` | `PluginDebuggingEnabled: bool` | Lua Debugger | Read=None; Write=None | ReadSafe | - |
| Property | `PluginsDir` | `PluginsDir: QDir` | Directories | Read=None; Write=None | ReadSafe | - |
| Property | `Primary Text Color` | `Primary Text Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Property Color` | `Property Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `ReloadBuiltinPluginsOnChange` | `ReloadBuiltinPluginsOnChange: bool` | Directories | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | - |
| Property | `ReloadLocalPluginsOnChange` | `ReloadLocalPluginsOnChange: bool` | Directories | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | - |
| Property | `Render Throttle Percentage` | `Render Throttle Percentage: int` | General | Read=None; Write=None | ReadSafe | - |
| Property | `Respect Studio shortcuts when game has focus` | `Respect Studio shortcuts when game has focus: bool` | Advanced | Read=None; Write=None | ReadSafe | - |
| Property | `Ruler Color` | `Ruler Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Rulers` | `Rulers: string` | Script Editor | Read=None; Write=None | ReadSafe | - |
| Property | `RuntimeUndoBehavior` | `RuntimeUndoBehavior: RuntimeUndoBehavior` | Undo | Read=None; Write=None | ReadSafe | - |
| Property | `Script Editor Color Preset` | `Script Editor Color Preset: StudioScriptEditorColorPresets` | Script Editor Colors | Read=None; Write=None | ReadSafe | - |
| Property | `Script Editor Scrollbar Background Color` | `Script Editor Scrollbar Background Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Script Editor Scrollbar Handle Color` | `Script Editor Scrollbar Handle Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `ScriptEditorMenuBorderColor` | `ScriptEditorMenuBorderColor: Color3` | Script Editor Colors | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `ScriptEditorShouldShowPluginMethods` | `ScriptEditorShouldShowPluginMethods: bool` | Script Editor | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `ScriptTimeoutLength` | `ScriptTimeoutLength: int` | Lua Debugger | Read=None; Write=None | ReadSafe | - |
| Property | `Scroll Past Last Line` | `Scroll Past Last Line: bool` | Script Editor | Read=None; Write=None | ReadSafe | - |
| Property | `Secondary Text Color` | `Secondary Text Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Select Color` | `Select Color: Color3` | Tools | Read=None; Write=None | ReadSafe | - |
| Property | `Select/Hover Color` | `Select/Hover Color: Color3` | Primary Part | Read=None; Write=None | ReadSafe | - |
| Property | `Selected Menu Item Background Color` | `Selected Menu Item Background Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Selected Text Color` | `Selected Text Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Selection Background Color` | `Selection Background Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Selection Box Thickness` | `Selection Box Thickness: float` | Tools | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | - |
| Property | `Selection Color` | `Selection Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Selection Line Thickness` | `Selection Line Thickness: int` | Tools | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | - |
| Property | `Server Audio Behavior` | `Server Audio Behavior: ServerAudioBehavior` | Audio | Read=None; Write=None | ReadSafe | - |
| Property | `Set Pivot of Imported Parts` | `Set Pivot of Imported Parts: bool` | Advanced | Read=None; Write=None | ReadSafe | - |
| Property | `Show Core GUI in Explorer while Playing` | `Show Core GUI in Explorer while Playing: bool` | Explorer | Read=None; Write=None | ReadSafe | - |
| Property | `Show Diagnostics Bar` | `Show Diagnostics Bar: bool` | Advanced | Read=None; Write=None | ReadSafe | - |
| Property | `Show FileSyncService` | `Show FileSyncService: bool` | Explorer | Read=None; Write=None | ReadSafe | - |
| Property | `Show Hidden Objects in Explorer` | `Show Hidden Objects in Explorer: bool` | Explorer | Read=None; Write=None | ReadSafe | - |
| Property | `Show Hover Over` | `Show Hover Over: bool` | Tools | Read=None; Write=None | ReadSafe | - |
| Property | `Show Light Guides` | `Show Light Guides: bool` | Visualization | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `Show Navigation Labels` | `Show Navigation Labels: bool` | Visualization | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `Show Navigation Mesh` | `Show Navigation Mesh: bool` | Visualization | Read=None; Write=None | ReadSafe | - |
| Property | `Show Pathfinding Links` | `Show Pathfinding Links: bool` | Visualization | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `Show Plugin GUI Service in Explorer` | `Show Plugin GUI Service in Explorer: bool` | Explorer | Read=None; Write=None | ReadSafe | - |
| Property | `Show Singly Selected Attachment Parent Frame` | `Show Singly Selected Attachment Parent Frame: bool` | Visualization | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `Show Whitespace` | `Show Whitespace: bool` | Script Editor | Read=None; Write=None | ReadSafe | - |
| Property | `Show plus button on hover in Explorer` | `Show plus button on hover in Explorer: bool` | Explorer | Read=None; Write=None | ReadSafe | - |
| Property | `ShowCorePackagesInExplorer` | `ShowCorePackagesInExplorer: bool` | Explorer | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `Skip Closing Brackets and Quotes` | `Skip Closing Brackets and Quotes: bool` | Script Editor | Read=None; Write=None | ReadSafe | - |
| Property | `String Color` | `String Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Tab Width` | `Tab Width: int` | Script Editor | Read=None; Write=None | ReadSafe | - |
| Property | `Text Color` | `Text Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Text Wrapping` | `Text Wrapping: bool` | Script Editor | Read=None; Write=None | ReadSafe | - |
| Property | `Theme` | `Theme: Instance` | General | Read=None; Write=None | ReadSafe | - |
| Property | `UI Theme` | `UI Theme: UITheme` | General | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated, Deprecated |
| Property | `Use Bounding Box Move Handles` | `Use Bounding Box Move Handles: bool` | Tools | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `Warning Color` | `Warning Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Whitespace Color` | `Whitespace Color: Color3` | Script Editor Colors | Read=None; Write=None | ReadSafe | NotReplicated |
| Function | `GetAvailableThemes` | `GetAvailableThemes(): Array` | - | PluginSecurity | Unsafe | - |
| Event | `ThemeChanged` | `ThemeChanged()` | - | PluginSecurity | Unsafe | - |

### StudioAssetService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `ConvertToPackageUpload` | `ConvertToPackageUpload(uploadUrl: string, cloneInstances: Objects, originalInstances: Objects): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PublishPackage` | `PublishPackage(instance: Instance, publishInfo: Dictionary): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ShowSaveToRoblox` | `ShowSaveToRoblox(instances: Objects, assetType: Variant): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SerializeInstances` | `SerializeInstances(instances: Objects): string` | - | RobloxScriptSecurity | Unsafe | Yields |
| Event | `OnConvertToPackageResult` | `OnConvertToPackageResult(isSuccessful: bool, errorMessage: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `OnPublishPackageResult` | `OnPublishPackageResult(result: Dictionary, errorMessage: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `OnSaveToRoblox` | `OnSaveToRoblox(instances: Objects, assetType: Variant)` | - | RobloxScriptSecurity | Unsafe | - |

### StudioCallout

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AnchorPoint` | `AnchorPoint: Vector2` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `IsArrowVisible` | `IsArrowVisible: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `IsNextVisible` | `IsNextVisible: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `RowName` | `RowName: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `Text` | `Text: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `Title` | `Title: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Function | `SetOnNextClicked` | `SetOnNextClicked(onClick: Function): null` | - | RobloxScriptSecurity | Unsafe | - |

### StudioData

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `EnableScriptCollabByDefaultOnLoad` | `EnableScriptCollabByDefaultOnLoad: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |

### StudioDeviceEmulatorService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 17

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `HasMultiTouchStarted` | `HasMultiTouchStarted: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `IsMultiTouchEmulationOn` | `IsMultiTouchEmulationOn: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `IsMultiTouchEnabled` | `IsMultiTouchEnabled: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `PivotPosition` | `PivotPosition: Vector2` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Function | `GetMaxNumTouches` | `GetMaxNumTouches(): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetTouchInBounds` | `GetTouchInBounds(index: int): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetTouchPosition` | `GetTouchPosition(index: int): Vector2` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `EmulatePCDeviceWithResolution` | `EmulatePCDeviceWithResolution(deviceId: string, resolution: Vector2): bool` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `GetCurrentDeviceId` | `GetCurrentDeviceId(): string` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `GetCurrentOrientation` | `GetCurrentOrientation(): ScreenOrientation` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `HasDeviceWithId` | `HasDeviceWithId(deviceId: string): bool` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `SetCurrentDeviceId` | `SetCurrentDeviceId(deviceId: string): null` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `SetCurrentOrientation` | `SetCurrentOrientation(orientation: ScreenOrientation): null` | - | RobloxScriptSecurity | Unsafe | Yields |
| Event | `CurrentDeviceIdChanged` | `CurrentDeviceIdChanged()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `OrientationChanged` | `OrientationChanged()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `TouchInBoundsChanged` | `TouchInBoundsChanged()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `TouchPositionsChanged` | `TouchPositionsChanged()` | - | RobloxScriptSecurity | Unsafe | - |

### StudioObjectBase

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### StudioPublishService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 12

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `ClearUploadNames` | `ClearUploadNames(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PublishAs` | `PublishAs(universeId: int64, placeId: int64, groupId: int64, isPublish: bool, publishParameters: Variant): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PublishThenTurnOnTeamCreate` | `PublishThenTurnOnTeamCreate(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RefreshDocumentDisplayName` | `RefreshDocumentDisplayName(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetTeamCreateOnPublishInfo` | `SetTeamCreateOnPublishInfo(shouldTurnOnTcOnPublish: bool, newPlaceName: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetUniverseDisplayName` | `SetUniverseDisplayName(newName: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetUploadNames` | `SetUploadNames(placeName: string, universeName: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ShowSaveOrPublishPlaceToRoblox` | `ShowSaveOrPublishPlaceToRoblox(showGameSelect: bool, isPublish: bool, closeMode: StudioCloseMode): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `GameNameUpdated` | `GameNameUpdated(name: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `GamePublishCancelled` | `GamePublishCancelled()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `GamePublishFinished` | `GamePublishFinished(success: bool, gameId: int64, message: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `OnSaveOrPublishPlaceToRoblox` | `OnSaveOrPublishPlaceToRoblox(showGameSelect: bool, isPublish: bool, closeMode: StudioCloseMode)` | - | RobloxScriptSecurity | Unsafe | - |

### StudioScriptDebugEventListener

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### StudioSdkService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetSdk` | `GetSdk(): Instance` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetSdk` | `SetSdk(sdk: Instance): null` | - | RobloxScriptSecurity | Unsafe | - |

### StudioService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 46

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ActiveScript` | `ActiveScript: Instance` | State | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `AlignDraggedObjects` | `AlignDraggedObjects: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `DraggerSolveConstraints` | `DraggerSolveConstraints: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `DrawConstraintsOnTop` | `DrawConstraintsOnTop: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated, Deprecated |
| Property | `GridSize` | `GridSize: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `HoverInstance` | `HoverInstance: Instance` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `InstalledPluginData` | `InstalledPluginData: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `PivotSnapToGeometry` | `PivotSnapToGeometry: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `RotateIncrement` | `RotateIncrement: float` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `ShowConstraintDetails` | `ShowConstraintDetails: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `StudioLocaleId` | `StudioLocaleId: string` | State | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `UseLocalSpace` | `UseLocalSpace: bool` | Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Function | `AnimationIdSelected` | `AnimationIdSelected(id: int64): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `CopyToClipboard` | `CopyToClipboard(stringToCopy: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetBadgeConfigureUrl` | `GetBadgeConfigureUrl(badgeId: int64): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetBadgeUploadUrl` | `GetBadgeUploadUrl(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetClassIcon` | `GetClassIcon(className: string): Dictionary` | - | PluginSecurity | Unsafe | - |
| Function | `GetPlaceIsPersistedToCloud` | `GetPlaceIsPersistedToCloud(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetResourceByCategory` | `GetResourceByCategory(category: string): Dictionary` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetStartupAssetId` | `GetStartupAssetId(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetStartupPluginId` | `GetStartupPluginId(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetTermsOfUseUrl` | `GetTermsOfUseUrl(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetUserId` | `GetUserId(): int64` | - | PluginSecurity | Unsafe | - |
| Function | `GizmoRaycast` | `GizmoRaycast(origin: Vector3, direction: Vector3, raycastParams: RaycastParams = RaycastParams{IgnoreWater=false, BruteForceAllSlow=false, RespectCanCollide=false, CollisionGroup=Default, FilterDescendantsInstances={}}): RaycastResult` | - | PluginSecurity | Unsafe | - |
| Function | `HasInternalPermission` | `HasInternalPermission(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsPluginInstalled` | `IsPluginInstalled(assetId: int64): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsPluginUpToDate` | `IsPluginUpToDate(assetId: int64, currentAssetVersion: int64): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `OpenInBrowser_DONOTUSE` | `OpenInBrowser_DONOTUSE(url: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RequestClose` | `RequestClose(closeMode: StudioCloseMode): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetPluginEnabled` | `SetPluginEnabled(assetId: int64, state: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ShowPlaceVersionHistoryDialog` | `ShowPlaceVersionHistoryDialog(placeId: int64): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ShowPublishToRoblox` | `ShowPublishToRoblox(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `UninstallPlugin` | `UninstallPlugin(assetId: int64): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `UpdatePluginManagement` | `UpdatePluginManagement(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PromptImportFile` | `PromptImportFile(fileTypeFilter: Array = {}): Instance` | - | PluginSecurity | Unsafe | Yields |
| Function | `PromptImportFiles` | `PromptImportFiles(fileTypeFilter: Array = {}): Objects` | - | PluginSecurity | Unsafe | Yields |
| Function | `TryInstallPlugin` | `TryInstallPlugin(assetId: int64, assetVersionId: int64): null` | - | RobloxScriptSecurity | Unsafe | Yields |
| Event | `OnImportFromRoblox` | `OnImportFromRoblox()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `OnOpenGameSettings` | `OnOpenGameSettings(pageIdentifier: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `OnOpenManagePackagePlugin` | `OnOpenManagePackagePlugin(userId: int64, assetId: int64)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `OnPluginInstalledFromToolbox` | `OnPluginInstalledFromToolbox()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `OnPluginInstalledFromWeb` | `OnPluginInstalledFromWeb(pluginId: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `OnPublishAsPlugin` | `OnPublishAsPlugin(instances: Objects)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `OnSaveToRoblox` | `OnSaveToRoblox(instances: Objects)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `PromptTransformPluginCheckEnable` | `PromptTransformPluginCheckEnable()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `SaveLocallyAsComplete` | `SaveLocallyAsComplete(success: bool)` | - | RobloxScriptSecurity | Unsafe | - |

### StudioTheme

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetColor` | `GetColor(styleguideitem: StudioStyleGuideColor, modifier: StudioStyleGuideModifier = Default): Color3` | - | PluginSecurity | Unsafe | - |

### StudioWidget

- Superclass: `StudioObjectBase`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### StyleBase

- Superclass: `Instance`
- MemoryCategory: `Gui`
- Tags: `NotCreatable`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetStyleRules` | `GetStyleRules(): Objects` | - | None | Unsafe | - |
| Function | `InsertStyleRule` | `InsertStyleRule(rule: StyleRule, index: int?): null` | - | None | Unsafe | - |
| Function | `SetStyleRules` | `SetStyleRules(rules: Objects): null` | - | None | Unsafe | - |
| Event | `StyleRulesChanged` | `StyleRulesChanged()` | - | None | Unsafe | - |

### StyleDerive

- Superclass: `Instance`
- MemoryCategory: `Gui`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `StyleSheet` | `StyleSheet: StyleSheet` | Data | Read=None; Write=None | ReadSafe | - |

### StyleLink

- Superclass: `Instance`
- MemoryCategory: `Gui`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `StyleSheet` | `StyleSheet: StyleSheet` | Data | Read=None; Write=None | ReadSafe | - |

### StyleRule

- Superclass: `StyleBase`
- MemoryCategory: `Gui`
- Tags: `-`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Selector` | `Selector: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `SelectorError` | `SelectorError: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `GetProperties` | `GetProperties(): Dictionary` | - | None | Unsafe | - |
| Function | `GetPropertiesResolved` | `GetPropertiesResolved(): Dictionary` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetProperty` | `GetProperty(name: string): Variant` | - | None | Unsafe | - |
| Function | `GetPropertyResolved` | `GetPropertyResolved(name: string): Variant` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetProperties` | `SetProperties(table: Dictionary): null` | - | None | Unsafe | - |
| Function | `SetProperty` | `SetProperty(name: string, value: Variant): null` | - | None | Unsafe | - |

### StyleSheet

- Superclass: `StyleBase`
- MemoryCategory: `Gui`
- Tags: `-`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetDerives` | `GetDerives(): Objects` | - | None | Unsafe | - |
| Function | `SetDerives` | `SetDerives(derives: Objects): null` | - | None | Unsafe | - |

### StylingService

- Superclass: `Instance`
- MemoryCategory: `Gui`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetAppliedStyles` | `GetAppliedStyles(instance: Instance): Array` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetStyleInfo` | `GetStyleInfo(style: StyleRule): Dictionary` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetStyleSheetDerivesChain` | `GetStyleSheetDerivesChain(styleSheet: StyleSheet): Objects` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetStyleSheetInfo` | `GetStyleSheetInfo(styleSheet: StyleSheet): Dictionary` | - | RobloxScriptSecurity | Unsafe | - |

### SunRaysEffect

- Superclass: `PostEffect`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Intensity` | `Intensity: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Spread` | `Spread: float` | State | Read=None; Write=None | ReadSafe | - |

### SurfaceAppearance

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AlphaMode` | `AlphaMode: AlphaMode` | Appearance | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | - |
| Property | `ColorMap` | `ColorMap: Content` | Appearance | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | - |
| Property | `MetalnessMap` | `MetalnessMap: Content` | Appearance | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | - |
| Property | `NormalMap` | `NormalMap: Content` | Appearance | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | - |
| Property | `RoughnessMap` | `RoughnessMap: Content` | Appearance | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | - |
| Property | `TexturePack` | `TexturePack: Content` | Appearance | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | - |

### SurfaceGui

- Superclass: `SurfaceGuiBase`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 11

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AlwaysOnTop` | `AlwaysOnTop: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Brightness` | `Brightness: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `CanvasSize` | `CanvasSize: Vector2` | Sizing | Read=None; Write=None | ReadSafe | - |
| Property | `ClipsDescendants` | `ClipsDescendants: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `HorizontalCurvature` | `HorizontalCurvature: float` | Appearance | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `LightInfluence` | `LightInfluence: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `PixelsPerStud` | `PixelsPerStud: float` | Sizing | Read=None; Write=None | ReadSafe | - |
| Property | `Shape` | `Shape: SurfaceGuiShape` | Appearance | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `SizingMode` | `SizingMode: SurfaceGuiSizingMode` | Sizing | Read=None; Write=None | ReadSafe | - |
| Property | `ToolPunchThroughDistance` | `ToolPunchThroughDistance: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ZOffset` | `ZOffset: float` | Appearance | Read=None; Write=None | ReadSafe | - |

### SurfaceGuiBase

- Superclass: `LayerCollector`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Active` | `Active: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Adornee` | `Adornee: Instance` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Face` | `Face: NormalId` | Data | Read=None; Write=None | ReadSafe | - |

### SurfaceLight

- Superclass: `Light`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Angle` | `Angle: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Face` | `Face: NormalId` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Range` | `Range: float` | Appearance | Read=None; Write=None | ReadSafe | - |

### SurfaceSelection

- Superclass: `PartAdornment`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `TargetSurface` | `TargetSurface: NormalId` | Data | Read=None; Write=None | ReadSafe | - |

### SwimController

- Superclass: `ControllerBase`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AccelerationTime` | `AccelerationTime: float` | Movement | Read=None; Write=None | ReadSafe | - |
| Property | `PitchMaxTorque` | `PitchMaxTorque: float` | Balance | Read=None; Write=None | ReadSafe | - |
| Property | `PitchSpeedFactor` | `PitchSpeedFactor: float` | Balance | Read=None; Write=None | ReadSafe | - |
| Property | `RollMaxTorque` | `RollMaxTorque: float` | Balance | Read=None; Write=None | ReadSafe | - |
| Property | `RollSpeedFactor` | `RollSpeedFactor: float` | Balance | Read=None; Write=None | ReadSafe | - |

### SyncScriptBuilder

- Superclass: `ScriptBuilder`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CompileTarget` | `CompileTarget: CompileTarget` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `CoverageInfo` | `CoverageInfo: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `DebugInfo` | `DebugInfo: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `PackAsSource` | `PackAsSource: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `RawBytecode` | `RawBytecode: bool` | Data | Read=None; Write=None | ReadSafe | Deprecated |

### TaskScheduler

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `SchedulerDutyCycle` | `SchedulerDutyCycle: double` | Diagnostics | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `SchedulerRate` | `SchedulerRate: double` | Diagnostics | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `ThreadPoolConfig` | `ThreadPoolConfig: ThreadPoolConfig` | Configuration | Read=None; Write=None | ReadSafe | - |
| Property | `ThreadPoolSize` | `ThreadPoolSize: int` | Diagnostics | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |

### Team

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AutoAssignable` | `AutoAssignable: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `AutoColorCharacters` | `AutoColorCharacters: bool` | Data | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Property | `ChildOrder` | `ChildOrder: int` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `Score` | `Score: int` | Data | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Property | `TeamColor` | `TeamColor: BrickColor` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `GetPlayers` | `GetPlayers(): Objects` | - | None | Safe | - |
| Event | `PlayerAdded` | `PlayerAdded(player: Player)` | - | None | Unsafe | - |
| Event | `PlayerRemoved` | `PlayerRemoved(player: Player)` | - | None | Unsafe | - |

### TeamCreateData

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### TeamCreatePublishService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### TeamCreateService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `CloseGameIfUserDoesntHavePerms` | `CloseGameIfUserDoesntHavePerms(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ToggleManageCollaborators` | `ToggleManageCollaborators()` | - | RobloxScriptSecurity | Unsafe | - |

### Teams

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetTeams` | `GetTeams(): Objects` | - | None | Unsafe | - |
| Function | `RebalanceTeams` | `RebalanceTeams(): null` | - | None | Unsafe | Deprecated |

### TeleportAsyncResult

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `PrivateServerId` | `PrivateServerId: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `ReservedServerAccessCode` | `ReservedServerAccessCode: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |

### TeleportOptions

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ReservedServerAccessCode` | `ReservedServerAccessCode: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ServerInstanceId` | `ServerInstanceId: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ShouldReserveServer` | `ShouldReserveServer: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `GetTeleportData` | `GetTeleportData(): Variant` | - | None | Unsafe | - |
| Function | `SetTeleportData` | `SetTeleportData(teleportData: Variant): null` | - | None | Unsafe | - |

### TeleportService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 20

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CustomizedTeleportUI` | `CustomizedTeleportUI: bool` | Data | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Function | `Block` | `Block(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetArrivingTeleportGui` | `GetArrivingTeleportGui(): Instance` | - | None | Unsafe | - |
| Function | `GetLocalPlayerTeleportData` | `GetLocalPlayerTeleportData(): Variant` | - | None | Unsafe | - |
| Function | `GetTeleportSetting` | `GetTeleportSetting(setting: string): Variant` | - | None | Unsafe | - |
| Function | `SetTeleportGui` | `SetTeleportGui(gui: Instance): null` | - | None | Unsafe | - |
| Function | `SetTeleportSetting` | `SetTeleportSetting(setting: string, value: Variant): null` | - | None | Unsafe | - |
| Function | `Teleport` | `Teleport(placeId: int64, player: Instance = nil, teleportData: Variant, customLoadingScreen: Instance = nil): null` | - | None | Unsafe | - |
| Function | `TeleportCancel` | `TeleportCancel(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `TeleportToPlaceInstance` | `TeleportToPlaceInstance(placeId: int64, instanceId: string, player: Instance = nil, spawnName: string = , teleportData: Variant, customLoadingScreen: Instance = nil): null` | - | None | Unsafe | - |
| Function | `TeleportToPrivateServer` | `TeleportToPrivateServer(placeId: int64, reservedServerAccessCode: string, players: Objects, spawnName: string = , teleportData: Variant, customLoadingScreen: Instance = nil): null` | - | None | Unsafe | - |
| Function | `TeleportToSpawnByName` | `TeleportToSpawnByName(placeId: int64, spawnName: string, player: Instance = nil, teleportData: Variant, customLoadingScreen: Instance = nil): null` | - | None | Unsafe | - |
| Function | `GetPlayerPlaceInstanceAsync` | `GetPlayerPlaceInstanceAsync(userId: int64): Tuple` | - | None | Unsafe | Yields |
| Function | `ReserveServer` | `ReserveServer(placeId: int64): Tuple` | - | None | Unsafe | Yields |
| Function | `TeleportAsync` | `TeleportAsync(placeId: int64, players: Objects, teleportOptions: Instance = nil): Instance` | - | None | Unsafe | Yields |
| Function | `TeleportPartyAsync` | `TeleportPartyAsync(placeId: int64, players: Objects, teleportData: Variant, customLoadingScreen: Instance = nil): string` | - | None | Unsafe | Yields |
| Function | `UnblockAsync` | `UnblockAsync(): Tuple` | - | RobloxScriptSecurity | Unsafe | Yields |
| Event | `LocalPlayerArrivedFromTeleport` | `LocalPlayerArrivedFromTeleport(loadingGui: Instance, dataTable: Variant)` | - | None | Unsafe | - |
| Event | `MenuTeleportAttempt` | `MenuTeleportAttempt()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `TeleportInitFailed` | `TeleportInitFailed(player: Instance, teleportResult: TeleportResult, errorMessage: string, placeId: int64, teleportOptions: Instance)` | - | None | Unsafe | - |

### TemporaryCageMeshProvider

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### TemporaryScriptService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### Terrain

- Superclass: `BasePart`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 47

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Decoration` | `Decoration: bool` | Appearance | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `IsSmooth` | `IsSmooth: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated, Deprecated |
| Property | `LastUsedModificationMethod` | `LastUsedModificationMethod: TerrainAcquisitionMethod` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `MaterialColors` | `MaterialColors: BinaryString` | Appearance | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `MaxExtents` | `MaxExtents: Region3int16` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `ShorelinesUpgraded` | `ShorelinesUpgraded: bool` | Appearance | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `SmoothVoxelsUpgraded` | `SmoothVoxelsUpgraded: bool` | Appearance | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `WaterColor` | `WaterColor: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `WaterReflectance` | `WaterReflectance: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `WaterTransparency` | `WaterTransparency: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `WaterWaveSize` | `WaterWaveSize: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `WaterWaveSpeed` | `WaterWaveSpeed: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Function | `AutowedgeCell` | `AutowedgeCell(x: int, y: int, z: int): bool` | - | None | Unsafe | Deprecated |
| Function | `AutowedgeCells` | `AutowedgeCells(region: Region3int16): null` | - | None | Unsafe | Deprecated |
| Function | `CanShorelinesBeUpgraded` | `CanShorelinesBeUpgraded(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `CanSmoothVoxelsBeUpgraded` | `CanSmoothVoxelsBeUpgraded(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `CellCenterToWorld` | `CellCenterToWorld(x: int, y: int, z: int): Vector3` | - | None | Unsafe | - |
| Function | `CellCornerToWorld` | `CellCornerToWorld(x: int, y: int, z: int): Vector3` | - | None | Unsafe | - |
| Function | `Clear` | `Clear(): null` | - | None | Unsafe | - |
| Function | `ConvertToSmooth` | `ConvertToSmooth(): null` | - | PluginSecurity | Unsafe | Deprecated |
| Function | `CopyRegion` | `CopyRegion(region: Region3int16): TerrainRegion` | - | None | Unsafe | - |
| Function | `CountCells` | `CountCells(): int` | - | None | Unsafe | - |
| Function | `FillBall` | `FillBall(center: Vector3, radius: float, material: Material): null` | - | None | Unsafe | - |
| Function | `FillBlock` | `FillBlock(cframe: CFrame, size: Vector3, material: Material): null` | - | None | Unsafe | - |
| Function | `FillCylinder` | `FillCylinder(cframe: CFrame, height: float, radius: float, material: Material): null` | - | None | Unsafe | - |
| Function | `FillRegion` | `FillRegion(region: Region3, resolution: float, material: Material): null` | - | None | Unsafe | - |
| Function | `FillWedge` | `FillWedge(cframe: CFrame, size: Vector3, material: Material): null` | - | None | Unsafe | - |
| Function | `GetCell` | `GetCell(x: int, y: int, z: int): Tuple` | - | None | Unsafe | Deprecated |
| Function | `GetMaterialColor` | `GetMaterialColor(material: Material): Color3` | - | None | Safe | - |
| Function | `GetTerrainWireframe` | `GetTerrainWireframe(cframe: CFrame, size: Vector3): Array` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetWaterCell` | `GetWaterCell(x: int, y: int, z: int): Tuple` | - | None | Unsafe | Deprecated |
| Function | `PasteRegion` | `PasteRegion(region: TerrainRegion, corner: Vector3int16, pasteEmptyCells: bool): null` | - | None | Unsafe | - |
| Function | `ReadVoxels` | `ReadVoxels(region: Region3, resolution: float): Tuple` | - | None | Safe | CustomLuaState |
| Function | `ReplaceMaterial` | `ReplaceMaterial(region: Region3, resolution: float, sourceMaterial: Material, targetMaterial: Material): null` | - | None | Unsafe | - |
| Function | `ReplaceMaterialInTransform` | `ReplaceMaterialInTransform(cframe: CFrame, size: Vector3, sourceMaterial: Material, targetMaterial: Material): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ReplaceMaterialInTransformSubregion` | `ReplaceMaterialInTransformSubregion(cframe: CFrame, size: Vector3, sourceMaterial: Material, targetMaterial: Material, targetRegion: Region3int16): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetCell` | `SetCell(x: int, y: int, z: int, material: CellMaterial, block: CellBlock, orientation: CellOrientation): null` | - | None | Unsafe | Deprecated |
| Function | `SetCells` | `SetCells(region: Region3int16, material: CellMaterial, block: CellBlock, orientation: CellOrientation): null` | - | None | Unsafe | Deprecated |
| Function | `SetMaterialColor` | `SetMaterialColor(material: Material, value: Color3): null` | - | None | Unsafe | - |
| Function | `SetMaterialInTransform` | `SetMaterialInTransform(cframe: CFrame, size: Vector3, targetMaterial: Material): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetMaterialInTransformSubregion` | `SetMaterialInTransformSubregion(cframe: CFrame, size: Vector3, targetMaterial: Material, targetRegion: Region3int16): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetWaterCell` | `SetWaterCell(x: int, y: int, z: int, force: WaterForce, direction: WaterDirection): null` | - | None | Unsafe | Deprecated |
| Function | `SmoothRegion` | `SmoothRegion(region: Region3, resolution: float, strength: float): Tuple` | - | RobloxScriptSecurity | Safe | CustomLuaState |
| Function | `WorldToCell` | `WorldToCell(position: Vector3): Vector3` | - | None | Unsafe | - |
| Function | `WorldToCellPreferEmpty` | `WorldToCellPreferEmpty(position: Vector3): Vector3` | - | None | Unsafe | - |
| Function | `WorldToCellPreferSolid` | `WorldToCellPreferSolid(position: Vector3): Vector3` | - | None | Unsafe | - |
| Function | `WriteVoxels` | `WriteVoxels(region: Region3, resolution: float, materials: Array, occupancy: Array): null` | - | None | Unsafe | CustomLuaState |

### TerrainDetail

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ColorMap` | `ColorMap: Content` | Appearance | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | - |
| Property | `Face` | `Face: TerrainFace` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `MaterialPattern` | `MaterialPattern: MaterialPattern` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `MetalnessMap` | `MetalnessMap: Content` | Appearance | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | - |
| Property | `NormalMap` | `NormalMap: Content` | Appearance | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | - |
| Property | `RoughnessMap` | `RoughnessMap: Content` | Appearance | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | - |
| Property | `StudsPerTile` | `StudsPerTile: float` | Appearance | Read=None; Write=None | ReadSafe | - |

### TerrainRegion

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `IsSmooth` | `IsSmooth: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated, Deprecated |
| Property | `SizeInCells` | `SizeInCells: Vector3` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `ApplyTransform` | `ApplyTransform(rotation: CFrame, size: Vector3): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ApplyTransformSubregion` | `ApplyTransformSubregion(rotation: CFrame, size: Vector3, region: Region3int16): TerrainRegion` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ConvertToSmooth` | `ConvertToSmooth(): null` | - | PluginSecurity | Unsafe | Deprecated |
| Function | `GetRegionWireframe` | `GetRegionWireframe(): Array` | - | RobloxScriptSecurity | Unsafe | - |

### TestService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `Service`
- Member count: 25

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AutoRuns` | `AutoRuns: bool` | Physics | Read=None; Write=None | ReadSafe | - |
| Property | `Description` | `Description: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ErrorCount` | `ErrorCount: int` | Results | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `ExecuteWithStudioRun` | `ExecuteWithStudioRun: bool` | Settings | Read=None; Write=None | ReadSafe | - |
| Property | `Is30FpsThrottleEnabled` | `Is30FpsThrottleEnabled: bool` | Physics | Read=None; Write=None | ReadSafe | - |
| Property | `IsPhysicsEnvironmentalThrottled` | `IsPhysicsEnvironmentalThrottled: bool` | Physics | Read=None; Write=None | ReadSafe | - |
| Property | `IsSleepAllowed` | `IsSleepAllowed: bool` | Physics | Read=None; Write=None | ReadSafe | - |
| Property | `NumberOfPlayers` | `NumberOfPlayers: int` | Settings | Read=None; Write=None | ReadSafe | - |
| Property | `SimulateSecondsLag` | `SimulateSecondsLag: double` | Settings | Read=None; Write=None | ReadSafe | - |
| Property | `TestCount` | `TestCount: int` | Results | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Timeout` | `Timeout: double` | Settings | Read=None; Write=None | ReadSafe | - |
| Property | `WarnCount` | `WarnCount: int` | Results | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `Check` | `Check(condition: bool, description: string, source: Instance = nil, line: int = 0): null` | - | None | Unsafe | - |
| Function | `Checkpoint` | `Checkpoint(text: string, source: Instance = nil, line: int = 0): null` | - | None | Unsafe | - |
| Function | `Done` | `Done(): null` | - | None | Unsafe | - |
| Function | `Error` | `Error(description: string, source: Instance = nil, line: int = 0): null` | - | None | Unsafe | - |
| Function | `Fail` | `Fail(description: string, source: Instance = nil, line: int = 0): null` | - | None | Unsafe | - |
| Function | `Message` | `Message(text: string, source: Instance = nil, line: int = 0): null` | - | None | Unsafe | - |
| Function | `Require` | `Require(condition: bool, description: string, source: Instance = nil, line: int = 0): null` | - | None | Unsafe | - |
| Function | `ScopeTime` | `ScopeTime(): Dictionary` | - | None | Unsafe | - |
| Function | `Warn` | `Warn(condition: bool, description: string, source: Instance = nil, line: int = 0): null` | - | None | Unsafe | - |
| Function | `isFeatureEnabled` | `isFeatureEnabled(name: string): bool` | - | None | Unsafe | - |
| Function | `Run` | `Run(): null` | - | PluginSecurity | Unsafe | Yields |
| Event | `ServerCollectConditionalResult` | `ServerCollectConditionalResult(condition: bool, text: string, script: Instance, line: int)` | - | None | Unsafe | - |
| Event | `ServerCollectResult` | `ServerCollectResult(text: string, script: Instance, line: int)` | - | None | Unsafe | - |

### TextBox

- Superclass: `GuiObject`
- MemoryCategory: `Gui`
- Tags: `-`
- Member count: 43

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ClearTextOnFocus` | `ClearTextOnFocus: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ContentText` | `ContentText: string` | Text | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `CursorPosition` | `CursorPosition: int` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Font` | `Font: Font` | Text | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `FontFace` | `FontFace: Font` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `FontSize` | `FontSize: FontSize` | Text | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Property | `LineHeight` | `LineHeight: float` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `ManualFocusRelease` | `ManualFocusRelease: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `MaxVisibleGraphemes` | `MaxVisibleGraphemes: int` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `MultiLine` | `MultiLine: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `OverlayNativeInput` | `OverlayNativeInput: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `PlaceholderColor3` | `PlaceholderColor3: Color3` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `PlaceholderText` | `PlaceholderText: string` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `ReturnKeyType` | `ReturnKeyType: ReturnKeyType` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `RichText` | `RichText: bool` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `SelectionStart` | `SelectionStart: int` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ShowNativeInput` | `ShowNativeInput: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Text` | `Text: string` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextBounds` | `TextBounds: Vector2` | Text | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `TextColor` | `TextColor: BrickColor` | Text | Read=None; Write=None | ReadSafe | Hidden, NotReplicated, Deprecated |
| Property | `TextColor3` | `TextColor3: Color3` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextDirection` | `TextDirection: TextDirection` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextEditable` | `TextEditable: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `TextFits` | `TextFits: bool` | Text | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `TextInputType` | `TextInputType: TextInputType` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `TextScaled` | `TextScaled: bool` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextSize` | `TextSize: float` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextStrokeColor3` | `TextStrokeColor3: Color3` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextStrokeTransparency` | `TextStrokeTransparency: float` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextTransparency` | `TextTransparency: float` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextTruncate` | `TextTruncate: TextTruncate` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextWrap` | `TextWrap: bool` | Text | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Property | `TextWrapped` | `TextWrapped: bool` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextXAlignment` | `TextXAlignment: TextXAlignment` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextYAlignment` | `TextYAlignment: TextYAlignment` | Text | Read=None; Write=None | ReadSafe | - |
| Function | `CaptureFocus` | `CaptureFocus(): null` | - | None | Unsafe | - |
| Function | `IsFocused` | `IsFocused(): bool` | - | None | Unsafe | - |
| Function | `ReleaseFocus` | `ReleaseFocus(submitted: bool = false): null` | - | None | Unsafe | - |
| Function | `ResetKeyboardMode` | `ResetKeyboardMode(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetTextFromInput` | `SetTextFromInput(text: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `FocusLost` | `FocusLost(enterPressed: bool, inputThatCausedFocusLoss: InputObject)` | - | None | Unsafe | - |
| Event | `Focused` | `Focused()` | - | None | Unsafe | - |
| Event | `ReturnPressedFromOnScreenKeyboard` | `ReturnPressedFromOnScreenKeyboard()` | - | None | Unsafe | - |

### TextBoxService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### TextButton

- Superclass: `GuiButton`
- MemoryCategory: `Gui`
- Tags: `-`
- Member count: 25

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ContentText` | `ContentText: string` | Text | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Font` | `Font: Font` | Text | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `FontFace` | `FontFace: Font` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `FontSize` | `FontSize: FontSize` | Text | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Property | `LineHeight` | `LineHeight: float` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `LocalizedText` | `LocalizedText: string` | Data | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `MaxVisibleGraphemes` | `MaxVisibleGraphemes: int` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `RichText` | `RichText: bool` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `Text` | `Text: string` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextBounds` | `TextBounds: Vector2` | Text | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `TextColor` | `TextColor: BrickColor` | Text | Read=None; Write=None | ReadSafe | Hidden, NotReplicated, Deprecated |
| Property | `TextColor3` | `TextColor3: Color3` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextDirection` | `TextDirection: TextDirection` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextFits` | `TextFits: bool` | Text | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `TextScaled` | `TextScaled: bool` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextSize` | `TextSize: float` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextStrokeColor3` | `TextStrokeColor3: Color3` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextStrokeTransparency` | `TextStrokeTransparency: float` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextTransparency` | `TextTransparency: float` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextTruncate` | `TextTruncate: TextTruncate` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextWrap` | `TextWrap: bool` | Text | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Property | `TextWrapped` | `TextWrapped: bool` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextXAlignment` | `TextXAlignment: TextXAlignment` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextYAlignment` | `TextYAlignment: TextYAlignment` | Text | Read=None; Write=None | ReadSafe | - |
| Function | `SetTextFromInput` | `SetTextFromInput(text: string): null` | - | RobloxScriptSecurity | Unsafe | - |

### TextChannel

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `DisplaySystemMessage` | `DisplaySystemMessage(systemMessage: string, metadata: string = ): TextChatMessage` | - | None | Unsafe | - |
| Function | `AddUserAsync` | `AddUserAsync(userId: int64): Tuple` | - | None | Unsafe | Yields |
| Function | `SendAsync` | `SendAsync(message: string, metadata: string = ): TextChatMessage` | - | None | Unsafe | Yields |
| Event | `MessageReceived` | `MessageReceived(incomingMessage: TextChatMessage)` | - | None | Unsafe | - |
| Callback | `OnIncomingMessage` | `OnIncomingMessage(message: TextChatMessage): Tuple` | - | None | Unsafe | - |
| Callback | `ShouldDeliverCallback` | `ShouldDeliverCallback(message: TextChatMessage, textSource: TextSource): Tuple` | - | None | Unsafe | - |

### TextChatCommand

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Enabled` | `Enabled: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `PrimaryAlias` | `PrimaryAlias: string` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `SecondaryAlias` | `SecondaryAlias: string` | Behavior | Read=None; Write=None | ReadSafe | - |
| Event | `Triggered` | `Triggered(originTextSource: TextSource, unfilteredText: string)` | - | None | Unsafe | - |

### TextChatConfigurations

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 0


### TextChatMessage

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 9

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `BubbleChatMessageProperties` | `BubbleChatMessageProperties: BubbleChatMessageProperties` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `MessageId` | `MessageId: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Metadata` | `Metadata: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `PrefixText` | `PrefixText: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Status` | `Status: TextChatMessageStatus` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Text` | `Text: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `TextChannel` | `TextChannel: TextChannel` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `TextSource` | `TextSource: TextSource` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Timestamp` | `Timestamp: DateTime` | Data | Read=None; Write=None | ReadSafe | - |

### TextChatMessageProperties

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `PrefixText` | `PrefixText: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Text` | `Text: string` | Data | Read=None; Write=None | ReadSafe | - |

### TextChatService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 11

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ChatVersion` | `ChatVersion: ChatVersion` | Data | Read=None; Write=NotAccessibleSecurity | ReadSafe | - |
| Property | `CreateDefaultCommands` | `CreateDefaultCommands: bool` | Data | Read=None; Write=PluginSecurity | ReadSafe | - |
| Property | `CreateDefaultTextChannels` | `CreateDefaultTextChannels: bool` | Data | Read=None; Write=PluginSecurity | ReadSafe | - |
| Function | `DisplayBubble` | `DisplayBubble(partOrCharacter: Instance, message: string): null` | - | None | Unsafe | - |
| Function | `CanUserChatAsync` | `CanUserChatAsync(userId: int64): bool` | - | None | Unsafe | Yields |
| Function | `CanUsersChatAsync` | `CanUsersChatAsync(userIdFrom: int64, userIdTo: int64): bool` | - | None | Unsafe | Yields |
| Event | `BubbleDisplayed` | `BubbleDisplayed(partOrCharacter: Instance, textChatMessage: TextChatMessage)` | - | None | Unsafe | - |
| Event | `MessageReceived` | `MessageReceived(textChatMessage: TextChatMessage)` | - | None | Unsafe | - |
| Event | `SendingMessage` | `SendingMessage(textChatMessage: TextChatMessage)` | - | None | Unsafe | - |
| Callback | `OnBubbleAdded` | `OnBubbleAdded(message: TextChatMessage, adornee: Instance): Tuple` | - | None | Unsafe | - |
| Callback | `OnIncomingMessage` | `OnIncomingMessage(message: TextChatMessage): Tuple` | - | None | Unsafe | - |

### TextFilterResult

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetChatForUserAsync` | `GetChatForUserAsync(toUserId: int64): string` | - | None | Unsafe | Yields |
| Function | `GetNonChatStringForBroadcastAsync` | `GetNonChatStringForBroadcastAsync(): string` | - | None | Unsafe | Yields |
| Function | `GetNonChatStringForUserAsync` | `GetNonChatStringForUserAsync(toUserId: int64): string` | - | None | Unsafe | Yields |

### TextFilterTranslatedResult

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `SourceLanguage` | `SourceLanguage: string` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `SourceText` | `SourceText: TextFilterResult` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `GetTranslationForLocale` | `GetTranslationForLocale(locale: string): TextFilterResult` | - | None | Unsafe | - |
| Function | `GetTranslations` | `GetTranslations(): Dictionary` | - | None | Unsafe | - |

### TextLabel

- Superclass: `GuiLabel`
- MemoryCategory: `Gui`
- Tags: `-`
- Member count: 25

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ContentText` | `ContentText: string` | Text | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Font` | `Font: Font` | Text | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `FontFace` | `FontFace: Font` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `FontSize` | `FontSize: FontSize` | Text | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Property | `LineHeight` | `LineHeight: float` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `LocalizedText` | `LocalizedText: string` | Data | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `MaxVisibleGraphemes` | `MaxVisibleGraphemes: int` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `RichText` | `RichText: bool` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `Text` | `Text: string` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextBounds` | `TextBounds: Vector2` | Text | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `TextColor` | `TextColor: BrickColor` | Text | Read=None; Write=None | ReadSafe | Hidden, NotReplicated, Deprecated |
| Property | `TextColor3` | `TextColor3: Color3` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextDirection` | `TextDirection: TextDirection` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextFits` | `TextFits: bool` | Text | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `TextScaled` | `TextScaled: bool` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextSize` | `TextSize: float` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextStrokeColor3` | `TextStrokeColor3: Color3` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextStrokeTransparency` | `TextStrokeTransparency: float` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextTransparency` | `TextTransparency: float` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextTruncate` | `TextTruncate: TextTruncate` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextWrap` | `TextWrap: bool` | Text | Read=None; Write=None | ReadSafe | NotReplicated, Deprecated |
| Property | `TextWrapped` | `TextWrapped: bool` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextXAlignment` | `TextXAlignment: TextXAlignment` | Text | Read=None; Write=None | ReadSafe | - |
| Property | `TextYAlignment` | `TextYAlignment: TextYAlignment` | Text | Read=None; Write=None | ReadSafe | - |
| Function | `SetTextFromInput` | `SetTextFromInput(text: string): null` | - | RobloxScriptSecurity | Unsafe | - |

### TextService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetFontMemoryData` | `GetFontMemoryData(): Dictionary` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetTextSize` | `GetTextSize(string: string, fontSize: int, font: Font, frameSize: Vector2): Vector2` | - | None | Unsafe | - |
| Function | `SetResolutionScale` | `SetResolutionScale(scale: float): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `FilterAndTranslateStringAsync` | `FilterAndTranslateStringAsync(stringToFilter: string, fromUserId: int64, targetLocales: Array, textContext: TextFilterContext = PrivateChat): Instance` | - | None | Unsafe | Yields |
| Function | `FilterStringAsync` | `FilterStringAsync(stringToFilter: string, fromUserId: int64, textContext: TextFilterContext = PrivateChat): Instance` | - | None | Unsafe | Yields |
| Function | `GetFamilyInfoAsync` | `GetFamilyInfoAsync(assetId: Content): Dictionary` | - | None | Unsafe | Yields |
| Function | `GetTextBoundsAsync` | `GetTextBoundsAsync(params: GetTextBoundsParams): Vector2` | - | None | Unsafe | Yields |

### TextSource

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CanSend` | `CanSend: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `UserId` | `UserId: int64` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |

### Texture

- Superclass: `Decal`
- MemoryCategory: `GraphicsTexture`
- Tags: `-`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `OffsetStudsU` | `OffsetStudsU: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `OffsetStudsV` | `OffsetStudsV: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `StudsPerTileU` | `StudsPerTileU: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `StudsPerTileV` | `StudsPerTileV: float` | Appearance | Read=None; Write=None | ReadSafe | - |

### ThirdPartyUserService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 8

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetUserPlatformId` | `GetUserPlatformId(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetUserPlatformName` | `GetUserPlatformName(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `HaveActiveUser` | `HaveActiveUser(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsOver13` | `IsOver13(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ReturnToEngagement` | `ReturnToEngagement(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ShowAccountPicker` | `ShowAccountPicker(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RegisterActiveUser` | `RegisterActiveUser(gamepadId: UserInputType): int` | - | RobloxScriptSecurity | Unsafe | Yields |
| Event | `ActiveUserSignedOut` | `ActiveUserSignedOut(signOutStatus: int)` | - | RobloxScriptSecurity | Unsafe | - |

### ThreadState

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `FrameCount` | `FrameCount: int` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `Populated` | `Populated: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `ThreadId` | `ThreadId: int` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `ThreadName` | `ThreadName: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Function | `GetFrame` | `GetFrame(index: int): Instance` | - | RobloxScriptSecurity | Unsafe | - |

### TimerService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### ToastNotificationService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `HideNotification` | `HideNotification(notificationId: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ShowNotification` | `ShowNotification(message: string, notificationId: string): null` | - | RobloxScriptSecurity | Unsafe | - |

### Tool

- Superclass: `BackpackItem`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 16

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CanBeDropped` | `CanBeDropped: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `Enabled` | `Enabled: bool` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Grip` | `Grip: CFrame` | Transform | Read=None; Write=None | ReadSafe | - |
| Property | `GripForward` | `GripForward: Vector3` | Transform | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `GripPos` | `GripPos: Vector3` | Transform | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `GripRight` | `GripRight: Vector3` | Transform | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `GripUp` | `GripUp: Vector3` | Transform | Read=None; Write=None | ReadSafe | Hidden, NotReplicated |
| Property | `ManualActivationOnly` | `ManualActivationOnly: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `RequiresHandle` | `RequiresHandle: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `ToolTip` | `ToolTip: string` | Appearance | Read=None; Write=None | ReadSafe | - |
| Function | `Activate` | `Activate(): null` | - | None | Unsafe | - |
| Function | `Deactivate` | `Deactivate(): null` | - | None | Unsafe | - |
| Event | `Activated` | `Activated()` | - | None | Unsafe | - |
| Event | `Deactivated` | `Deactivated()` | - | None | Unsafe | - |
| Event | `Equipped` | `Equipped(mouse: Mouse)` | - | None | Unsafe | - |
| Event | `Unequipped` | `Unequipped()` | - | None | Unsafe | - |

### Torque

- Superclass: `Constraint`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `RelativeTo` | `RelativeTo: ActuatorRelativeTo` | Torque | Read=None; Write=None | ReadSafe | - |
| Property | `Torque` | `Torque: Vector3` | Torque | Read=None; Write=None | ReadSafe | - |

### TorsionSpringConstraint

- Superclass: `Constraint`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 10

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Coils` | `Coils: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `CurrentAngle` | `CurrentAngle: float` | Derived | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Damping` | `Damping: float` | Spring | Read=None; Write=None | ReadSafe | - |
| Property | `LimitEnabled` | `LimitEnabled: bool` | Spring | Read=None; Write=None | ReadSafe | Hidden, Deprecated |
| Property | `LimitsEnabled` | `LimitsEnabled: bool` | Spring | Read=None; Write=None | ReadSafe | - |
| Property | `MaxAngle` | `MaxAngle: float` | Limits | Read=None; Write=None | ReadSafe | - |
| Property | `MaxTorque` | `MaxTorque: float` | Spring | Read=None; Write=None | ReadSafe | - |
| Property | `Radius` | `Radius: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Restitution` | `Restitution: float` | Limits | Read=None; Write=None | ReadSafe | - |
| Property | `Stiffness` | `Stiffness: float` | Spring | Read=None; Write=None | ReadSafe | - |

### TotalCountTimeIntervalItem

- Superclass: `StatsItem`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 0


### TouchInputService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### TouchTransmitter

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotBrowsable`
- Member count: 0


### TracerService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `FinishSpan` | `FinishSpan(spanId: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `StartSpan` | `StartSpan(name: string, parentId: string): string` | - | RobloxScriptSecurity | Unsafe | - |

### TrackerLodController

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 9

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AudioMode` | `AudioMode: TrackerLodFlagMode` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `VideoExtrapolationMode` | `VideoExtrapolationMode: TrackerExtrapolationFlagMode` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `VideoLodMode` | `VideoLodMode: TrackerLodValueMode` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `VideoMode` | `VideoMode: TrackerLodFlagMode` | Control | Read=None; Write=None | ReadSafe | - |
| Function | `getExtrapolation` | `getExtrapolation(): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `getVideoLod` | `getVideoLod(): int` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `isAudioEnabled` | `isAudioEnabled(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `isVideoEnabled` | `isVideoEnabled(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `UpdateState` | `UpdateState()` | - | RobloxScriptSecurity | Unsafe | - |

### TrackerStreamAnimation

- Superclass: `Instance`
- MemoryCategory: `Animation`
- Tags: `NotReplicated`
- Member count: 0


### Trail

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 17

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Attachment0` | `Attachment0: Attachment` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Attachment1` | `Attachment1: Attachment` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Brightness` | `Brightness: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Color` | `Color: ColorSequence` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Enabled` | `Enabled: bool` | Emission | Read=None; Write=None | ReadSafe | - |
| Property | `FaceCamera` | `FaceCamera: bool` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Lifetime` | `Lifetime: float` | Emission | Read=None; Write=None | ReadSafe | - |
| Property | `LightEmission` | `LightEmission: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `LightInfluence` | `LightInfluence: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `MaxLength` | `MaxLength: float` | Emission | Read=None; Write=None | ReadSafe | - |
| Property | `MinLength` | `MinLength: float` | Emission | Read=None; Write=None | ReadSafe | - |
| Property | `Texture` | `Texture: Content` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `TextureLength` | `TextureLength: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `TextureMode` | `TextureMode: TextureMode` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Transparency` | `Transparency: NumberSequence` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `WidthScale` | `WidthScale: NumberSequence` | Emission | Read=None; Write=None | ReadSafe | - |
| Function | `Clear` | `Clear(): null` | - | None | Unsafe | - |

### Translator

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotReplicated`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `LocaleId` | `LocaleId: string` | Behavior | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `FormatByKey` | `FormatByKey(key: string, args: Variant): string` | - | None | Unsafe | - |
| Function | `RobloxOnlyTranslate` | `RobloxOnlyTranslate(context: Instance, text: string): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Translate` | `Translate(context: Instance, text: string): string` | - | None | Unsafe | - |

### TremoloSoundEffect

- Superclass: `SoundEffect`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Depth` | `Depth: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Duty` | `Duty: float` | State | Read=None; Write=None | ReadSafe | - |
| Property | `Frequency` | `Frequency: float` | State | Read=None; Write=None | ReadSafe | - |

### TriangleMeshPart

- Superclass: `BasePart`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CollisionFidelity` | `CollisionFidelity: CollisionFidelity` | Collision | Read=None; Write=PluginSecurity | ReadSafe | NotReplicated |
| Property | `MeshSize` | `MeshSize: Vector3` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |

### TrussPart

- Superclass: `BasePart`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Style` | `Style: Style` | Part | Read=None; Write=None | ReadSafe | NotReplicated |

### TutorialService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetMainViewSessionId` | `GetMainViewSessionId(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetStudioWidgetFromLabel` | `GetStudioWidgetFromLabel(label: string): StudioWidget` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `HasUserCompletedTutorial` | `HasUserCompletedTutorial(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `PromptClosePlace` | `PromptClosePlace(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetTutorialCompletionStatus` | `SetTutorialCompletionStatus(completed: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ShouldLaunchTutorial` | `ShouldLaunchTutorial(): bool` | - | RobloxScriptSecurity | Unsafe | - |

### Tween

- Superclass: `TweenBase`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Instance` | `Instance: Instance` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `TweenInfo` | `TweenInfo: TweenInfo` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |

### TweenBase

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotBrowsable`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `PlaybackState` | `PlaybackState: PlaybackState` | Behavior | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `Cancel` | `Cancel(): null` | - | None | Unsafe | - |
| Function | `Pause` | `Pause(): null` | - | None | Unsafe | - |
| Function | `Play` | `Play(): null` | - | None | Unsafe | - |
| Event | `Completed` | `Completed(playbackState: PlaybackState)` | - | None | Unsafe | - |

### TweenService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `Create` | `Create(instance: Instance, tweenInfo: TweenInfo, propertyTable: Dictionary): Tween` | - | None | Unsafe | - |
| Function | `GetValue` | `GetValue(alpha: float, easingStyle: EasingStyle, easingDirection: EasingDirection): float` | - | None | Unsafe | - |

### UGCAvatarService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### UGCValidationService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 24

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetPropertyValue` | `GetPropertyValue(instance: Instance, property: string): Variant` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ResetCollisionFidelity` | `ResetCollisionFidelity(meshPart: Instance): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetMeshIdBlocking` | `SetMeshIdBlocking(meshPart: Instance, meshId: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `CalculateUniqueUVCount` | `CalculateUniqueUVCount(meshId: string): int` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `CanLoadAsset` | `CanLoadAsset(assetId: string): bool` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `FetchAssetWithFormat` | `FetchAssetWithFormat(url: Content, assetFormat: string): Objects` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `GetMeshTriCount` | `GetMeshTriCount(meshId: string): int` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `GetMeshVertColors` | `GetMeshVertColors(meshId: string): Array` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `GetMeshVerts` | `GetMeshVerts(meshId: string): Array` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `GetTextureSize` | `GetTextureSize(textureId: string): Vector2` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `ValidateCageMeshIntersection` | `ValidateCageMeshIntersection(innerCageMeshId: string, outerCageMeshId: string, refMeshId: string): Tuple` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `ValidateCageNonManifoldAndHoles` | `ValidateCageNonManifoldAndHoles(meshId: string): Tuple` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `ValidateDynamicHeadMesh` | `ValidateDynamicHeadMesh(meshId: string): bool` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `ValidateFullBodyCageDeletion` | `ValidateFullBodyCageDeletion(meshId: string): bool` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `ValidateMeshBounds` | `ValidateMeshBounds(meshId: string, meshScale: Vector3, boundsOffset: Vector3, attachmentCF: CFrame, handleCF: CFrame): bool` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `ValidateMeshTriangles` | `ValidateMeshTriangles(meshId: string): bool` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `ValidateMeshVertColors` | `ValidateMeshVertColors(meshId: string, includeAlpha: bool = true): bool` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `ValidateMisMatchUV` | `ValidateMisMatchUV(innerCageMeshId: string, outerCageMeshId: string): bool` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `ValidateNumTextureChannels` | `ValidateNumTextureChannels(textureId: string, numChannelsRequired: int): bool` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `ValidateOverlappingVertices` | `ValidateOverlappingVertices(meshId: string): bool` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `ValidateSkinnedMesh` | `ValidateSkinnedMesh(meshId: string): bool` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `ValidateTextureSize` | `ValidateTextureSize(textureId: string): bool` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `ValidateUVSpace` | `ValidateUVSpace(meshId: string): bool` | - | RobloxScriptSecurity | Unsafe | Yields |
| Function | `ValidateUniqueUVCount` | `ValidateUniqueUVCount(meshId: string, numRequired: int): bool` | - | RobloxScriptSecurity | Unsafe | Yields |

### UIAspectRatioConstraint

- Superclass: `UIConstraint`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AspectRatio` | `AspectRatio: float` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `AspectType` | `AspectType: AspectType` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `DominantAxis` | `DominantAxis: DominantAxis` | Behavior | Read=None; Write=None | ReadSafe | - |

### UIBase

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 0


### UIComponent

- Superclass: `UIBase`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 0


### UIConstraint

- Superclass: `UIComponent`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 0


### UICorner

- Superclass: `UIComponent`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CornerRadius` | `CornerRadius: UDim` | Appearance | Read=None; Write=None | ReadSafe | - |

### UIGradient

- Superclass: `UIComponent`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Color` | `Color: ColorSequence` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Enabled` | `Enabled: bool` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Offset` | `Offset: Vector2` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Rotation` | `Rotation: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Transparency` | `Transparency: NumberSequence` | Appearance | Read=None; Write=None | ReadSafe | - |

### UIGridLayout

- Superclass: `UIGridStyleLayout`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AbsoluteCellCount` | `AbsoluteCellCount: Vector2` | Data | Read=None; Write=None | Unsafe | ReadOnly, NotReplicated |
| Property | `AbsoluteCellSize` | `AbsoluteCellSize: Vector2` | Data | Read=None; Write=None | Unsafe | ReadOnly, NotReplicated |
| Property | `CellPadding` | `CellPadding: UDim2` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `CellSize` | `CellSize: UDim2` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `FillDirectionMaxCells` | `FillDirectionMaxCells: int` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `StartCorner` | `StartCorner: StartCorner` | Behavior | Read=None; Write=None | ReadSafe | - |

### UIGridStyleLayout

- Superclass: `UILayout`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, NotBrowsable`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AbsoluteContentSize` | `AbsoluteContentSize: Vector2` | Data | Read=None; Write=None | Unsafe | ReadOnly, NotReplicated |
| Property | `FillDirection` | `FillDirection: FillDirection` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `HorizontalAlignment` | `HorizontalAlignment: HorizontalAlignment` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `SortOrder` | `SortOrder: SortOrder` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `VerticalAlignment` | `VerticalAlignment: VerticalAlignment` | Behavior | Read=None; Write=None | ReadSafe | - |
| Function | `ApplyLayout` | `ApplyLayout(): null` | - | None | Unsafe | Deprecated |
| Function | `SetCustomSortFunction` | `SetCustomSortFunction(function: Function = nil): null` | - | None | Unsafe | Deprecated |

### UILayout

- Superclass: `UIComponent`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 0


### UIListLayout

- Superclass: `UIGridStyleLayout`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Padding` | `Padding: UDim` | Appearance | Read=None; Write=None | ReadSafe | - |

### UIPadding

- Superclass: `UIComponent`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `PaddingBottom` | `PaddingBottom: UDim` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `PaddingLeft` | `PaddingLeft: UDim` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `PaddingRight` | `PaddingRight: UDim` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `PaddingTop` | `PaddingTop: UDim` | Behavior | Read=None; Write=None | ReadSafe | - |

### UIPageLayout

- Superclass: `UIGridStyleLayout`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 17

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Animated` | `Animated: bool` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Circular` | `Circular: bool` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `CurrentPage` | `CurrentPage: GuiObject` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `EasingDirection` | `EasingDirection: EasingDirection` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `EasingStyle` | `EasingStyle: EasingStyle` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `GamepadInputEnabled` | `GamepadInputEnabled: bool` | Input | Read=None; Write=None | ReadSafe | - |
| Property | `Padding` | `Padding: UDim` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `ScrollWheelInputEnabled` | `ScrollWheelInputEnabled: bool` | Input | Read=None; Write=None | ReadSafe | - |
| Property | `TouchInputEnabled` | `TouchInputEnabled: bool` | Input | Read=None; Write=None | ReadSafe | - |
| Property | `TweenTime` | `TweenTime: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Function | `JumpTo` | `JumpTo(page: Instance): null` | - | None | Unsafe | - |
| Function | `JumpToIndex` | `JumpToIndex(index: int): null` | - | None | Unsafe | - |
| Function | `Next` | `Next(): null` | - | None | Unsafe | - |
| Function | `Previous` | `Previous(): null` | - | None | Unsafe | - |
| Event | `PageEnter` | `PageEnter(page: Instance)` | - | None | Unsafe | - |
| Event | `PageLeave` | `PageLeave(page: Instance)` | - | None | Unsafe | - |
| Event | `Stopped` | `Stopped(currentPage: Instance)` | - | None | Unsafe | - |

### UIScale

- Superclass: `UIComponent`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Scale` | `Scale: float` | Behavior | Read=None; Write=None | ReadSafe | - |

### UISizeConstraint

- Superclass: `UIConstraint`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `MaxSize` | `MaxSize: Vector2` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `MinSize` | `MinSize: Vector2` | Behavior | Read=None; Write=None | ReadSafe | - |

### UIStroke

- Superclass: `UIComponent`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 6

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ApplyStrokeMode` | `ApplyStrokeMode: ApplyStrokeMode` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Color` | `Color: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Enabled` | `Enabled: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `LineJoinMode` | `LineJoinMode: LineJoinMode` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Thickness` | `Thickness: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Transparency` | `Transparency: float` | Appearance | Read=None; Write=None | ReadSafe | - |

### UITableLayout

- Superclass: `UIGridStyleLayout`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `FillEmptySpaceColumns` | `FillEmptySpaceColumns: bool` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `FillEmptySpaceRows` | `FillEmptySpaceRows: bool` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `MajorAxis` | `MajorAxis: TableMajorAxis` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `Padding` | `Padding: UDim2` | Appearance | Read=None; Write=None | ReadSafe | - |

### UITextSizeConstraint

- Superclass: `UIConstraint`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 2

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `MaxTextSize` | `MaxTextSize: int` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `MinTextSize` | `MinTextSize: int` | Behavior | Read=None; Write=None | ReadSafe | - |

### UnionOperation

- Superclass: `PartOperation`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### UniversalConstraint

- Superclass: `Constraint`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `LimitsEnabled` | `LimitsEnabled: bool` | Universal | Read=None; Write=None | ReadSafe | - |
| Property | `MaxAngle` | `MaxAngle: float` | Limits | Read=None; Write=None | ReadSafe | - |
| Property | `Radius` | `Radius: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Restitution` | `Restitution: float` | Limits | Read=None; Write=None | ReadSafe | - |

### UnvalidatedAssetService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `AppendTempAssetId` | `AppendTempAssetId(userId: int64, id: int64, lookAt: Vector3, camPos: Vector3, usage: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `AppendVantagePoint` | `AppendVantagePoint(userId: int64, id: int64, lookAt: Vector3, camPos: Vector3): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `UpgradeTempAssetId` | `UpgradeTempAssetId(userId: int64, tempId: int64, assetId: int64): bool` | - | RobloxScriptSecurity | Unsafe | - |

### UserGameSettings

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, UserSettings`
- Member count: 58

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AllTutorialsDisabled` | `AllTutorialsDisabled: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `CameraMode` | `CameraMode: CustomCameraMode` | Control | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `CameraYInverted` | `CameraYInverted: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `ChatVisible` | `ChatVisible: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `ComputerCameraMovementMode` | `ComputerCameraMovementMode: ComputerCameraMovementMode` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `ComputerMovementMode` | `ComputerMovementMode: ComputerMovementMode` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `ControlMode` | `ControlMode: ControlMode` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `DefaultCameraID` | `DefaultCameraID: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `Fullscreen` | `Fullscreen: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `GamepadCameraSensitivity` | `GamepadCameraSensitivity: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `GraphicsQualityLevel` | `GraphicsQualityLevel: int` | Appearance | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `HasEverUsedVR` | `HasEverUsedVR: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `IsUsingCameraYInverted` | `IsUsingCameraYInverted: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `IsUsingGamepadCameraSensitivity` | `IsUsingGamepadCameraSensitivity: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `MasterVolume` | `MasterVolume: float` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `MicroProfilerWebServerEnabled` | `MicroProfilerWebServerEnabled: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `MicroProfilerWebServerIP` | `MicroProfilerWebServerIP: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `MicroProfilerWebServerPort` | `MicroProfilerWebServerPort: int` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `MouseSensitivity` | `MouseSensitivity: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `MouseSensitivityFirstPerson` | `MouseSensitivityFirstPerson: Vector2` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `MouseSensitivityThirdPerson` | `MouseSensitivityThirdPerson: Vector2` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `OnScreenProfilerEnabled` | `OnScreenProfilerEnabled: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `OnboardingsCompleted` | `OnboardingsCompleted: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `PerformanceStatsVisible` | `PerformanceStatsVisible: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `PlayerHeight` | `PlayerHeight: float` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `PreferredTransparency` | `PreferredTransparency: float` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `RCCProfilerRecordFrameRate` | `RCCProfilerRecordFrameRate: int` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `RCCProfilerRecordTimeFrame` | `RCCProfilerRecordTimeFrame: int` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `ReducedMotion` | `ReducedMotion: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `RotationType` | `RotationType: RotationType` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `SavedQualityLevel` | `SavedQualityLevel: SavedQualitySetting` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `StartMaximized` | `StartMaximized: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | NotReplicated, NotScriptable |
| Property | `StartScreenPosition` | `StartScreenPosition: Vector2` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | NotReplicated, NotScriptable |
| Property | `StartScreenSize` | `StartScreenSize: Vector2` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | NotReplicated, NotScriptable |
| Property | `TouchCameraMovementMode` | `TouchCameraMovementMode: TouchCameraMovementMode` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `TouchMovementMode` | `TouchMovementMode: TouchMovementMode` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `UiNavigationKeyBindEnabled` | `UiNavigationKeyBindEnabled: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `UsedCoreGuiIsVisibleToggle` | `UsedCoreGuiIsVisibleToggle: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `UsedCustomGuiIsVisibleToggle` | `UsedCustomGuiIsVisibleToggle: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `UsedHideHudShortcut` | `UsedHideHudShortcut: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `VREnabled` | `VREnabled: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `VRRotationIntensity` | `VRRotationIntensity: int` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `VRSafetyBubbleMode` | `VRSafetyBubbleMode: VRSafetyBubbleMode` | Control | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `VRSmoothRotationEnabled` | `VRSmoothRotationEnabled: bool` | Data | Read=None; Write=RobloxScriptSecurity | ReadSafe | - |
| Property | `VignetteEnabled` | `VignetteEnabled: bool` | Data | Read=None; Write=RobloxScriptSecurity | ReadSafe | - |
| Function | `GetCameraYInvertValue` | `GetCameraYInvertValue(): int` | - | None | Unsafe | - |
| Function | `GetOnboardingCompleted` | `GetOnboardingCompleted(onboardingId: string): bool` | - | None | Unsafe | - |
| Function | `GetTutorialState` | `GetTutorialState(tutorialId: string): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `InFullScreen` | `InFullScreen(): bool` | - | None | Unsafe | - |
| Function | `InStudioMode` | `InStudioMode(): bool` | - | None | Unsafe | - |
| Function | `ResetOnboardingCompleted` | `ResetOnboardingCompleted(onboardingId: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetCameraYInvertVisible` | `SetCameraYInvertVisible(): null` | - | None | Unsafe | - |
| Function | `SetGamepadCameraSensitivityVisible` | `SetGamepadCameraSensitivityVisible(): null` | - | None | Unsafe | - |
| Function | `SetOnboardingCompleted` | `SetOnboardingCompleted(onboardingId: string): null` | - | None | Unsafe | - |
| Function | `SetTutorialState` | `SetTutorialState(tutorialId: string, value: bool): null` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `FullscreenChanged` | `FullscreenChanged(isFullscreen: bool)` | - | None | Unsafe | - |
| Event | `PerformanceStatsVisibleChanged` | `PerformanceStatsVisibleChanged(isPerformanceStatsVisible: bool)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `StudioModeChanged` | `StudioModeChanged(isStudioMode: bool)` | - | None | Unsafe | - |

### UserInputService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 76

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AccelerometerEnabled` | `AccelerometerEnabled: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `BottomBarSize` | `BottomBarSize: Vector2` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `GamepadEnabled` | `GamepadEnabled: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `GyroscopeEnabled` | `GyroscopeEnabled: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `KeyboardEnabled` | `KeyboardEnabled: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `LegacyInputEventsEnabled` | `LegacyInputEventsEnabled: bool` | Behavior | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `ModalEnabled` | `ModalEnabled: bool` | Behavior | Read=None; Write=None | ReadSafe | Deprecated |
| Property | `MouseBehavior` | `MouseBehavior: MouseBehavior` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `MouseDeltaSensitivity` | `MouseDeltaSensitivity: float` | Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `MouseEnabled` | `MouseEnabled: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `MouseIcon` | `MouseIcon: Content` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `MouseIconEnabled` | `MouseIconEnabled: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `NavBarSize` | `NavBarSize: Vector2` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `OnScreenKeyboardAnimationDuration` | `OnScreenKeyboardAnimationDuration: double` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `OnScreenKeyboardPosition` | `OnScreenKeyboardPosition: Vector2` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `OnScreenKeyboardSize` | `OnScreenKeyboardSize: Vector2` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `OnScreenKeyboardVisible` | `OnScreenKeyboardVisible: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `OverrideMouseIconBehavior` | `OverrideMouseIconBehavior: OverrideMouseIconBehavior` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `RightBarSize` | `RightBarSize: Vector2` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `StatusBarSize` | `StatusBarSize: Vector2` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `TouchEnabled` | `TouchEnabled: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `UserHeadCFrame` | `UserHeadCFrame: CFrame` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated, Deprecated |
| Property | `VREnabled` | `VREnabled: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Function | `GamepadSupports` | `GamepadSupports(gamepadNum: UserInputType, gamepadKeyCode: KeyCode): bool` | - | None | Unsafe | - |
| Function | `GetConnectedGamepads` | `GetConnectedGamepads(): Array` | - | None | Unsafe | - |
| Function | `GetDeviceAcceleration` | `GetDeviceAcceleration(): InputObject` | - | None | Unsafe | - |
| Function | `GetDeviceGravity` | `GetDeviceGravity(): InputObject` | - | None | Unsafe | - |
| Function | `GetDeviceRotation` | `GetDeviceRotation(): Tuple` | - | None | Unsafe | - |
| Function | `GetDeviceType` | `GetDeviceType(): DeviceType` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetFocusedTextBox` | `GetFocusedTextBox(): TextBox` | - | None | Unsafe | - |
| Function | `GetGamepadConnected` | `GetGamepadConnected(gamepadNum: UserInputType): bool` | - | None | Unsafe | - |
| Function | `GetGamepadState` | `GetGamepadState(gamepadNum: UserInputType): Array` | - | None | Unsafe | - |
| Function | `GetKeysPressed` | `GetKeysPressed(): Array` | - | None | Unsafe | - |
| Function | `GetLastInputType` | `GetLastInputType(): UserInputType` | - | None | Unsafe | - |
| Function | `GetMouseButtonsPressed` | `GetMouseButtonsPressed(): Array` | - | None | Unsafe | - |
| Function | `GetMouseDelta` | `GetMouseDelta(): Vector2` | - | None | Unsafe | - |
| Function | `GetMouseLocation` | `GetMouseLocation(): Vector2` | - | None | Unsafe | - |
| Function | `GetNavigationGamepads` | `GetNavigationGamepads(): Array` | - | None | Unsafe | - |
| Function | `GetPlatform` | `GetPlatform(): Platform` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetStringForKeyCode` | `GetStringForKeyCode(keyCode: KeyCode): string` | - | None | Unsafe | - |
| Function | `GetSupportedGamepadKeyCodes` | `GetSupportedGamepadKeyCodes(gamepadNum: UserInputType): Array` | - | None | Unsafe | - |
| Function | `GetUserCFrame` | `GetUserCFrame(type: UserCFrame): CFrame` | - | None | Unsafe | - |
| Function | `IsGamepadButtonDown` | `IsGamepadButtonDown(gamepadNum: UserInputType, gamepadKeyCode: KeyCode): bool` | - | None | Unsafe | - |
| Function | `IsKeyDown` | `IsKeyDown(keyCode: KeyCode): bool` | - | None | Unsafe | - |
| Function | `IsMouseButtonPressed` | `IsMouseButtonPressed(mouseButton: UserInputType): bool` | - | None | Unsafe | - |
| Function | `IsNavigationGamepad` | `IsNavigationGamepad(gamepadEnum: UserInputType): bool` | - | None | Unsafe | - |
| Function | `RecenterUserHeadCFrame` | `RecenterUserHeadCFrame(): null` | - | None | Unsafe | - |
| Function | `SendAppUISizes` | `SendAppUISizes(statusBarSize: Vector2, navBarSize: Vector2, bottomBarSize: Vector2, rightBarSize: Vector2): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetNavigationGamepad` | `SetNavigationGamepad(gamepadEnum: UserInputType, enabled: bool): null` | - | None | Unsafe | - |
| Event | `DeviceAccelerationChanged` | `DeviceAccelerationChanged(acceleration: InputObject)` | - | None | Unsafe | - |
| Event | `DeviceGravityChanged` | `DeviceGravityChanged(gravity: InputObject)` | - | None | Unsafe | - |
| Event | `DeviceRotationChanged` | `DeviceRotationChanged(rotation: InputObject, cframe: CFrame)` | - | None | Unsafe | - |
| Event | `GamepadConnected` | `GamepadConnected(gamepadNum: UserInputType)` | - | None | Unsafe | - |
| Event | `GamepadDisconnected` | `GamepadDisconnected(gamepadNum: UserInputType)` | - | None | Unsafe | - |
| Event | `InputBegan` | `InputBegan(input: InputObject, gameProcessedEvent: bool)` | - | None | Unsafe | - |
| Event | `InputChanged` | `InputChanged(input: InputObject, gameProcessedEvent: bool)` | - | None | Unsafe | - |
| Event | `InputEnded` | `InputEnded(input: InputObject, gameProcessedEvent: bool)` | - | None | Unsafe | - |
| Event | `JumpRequest` | `JumpRequest()` | - | None | Unsafe | - |
| Event | `LastInputTypeChanged` | `LastInputTypeChanged(lastInputType: UserInputType)` | - | None | Unsafe | - |
| Event | `PointerAction` | `PointerAction(wheel: float, pan: Vector2, pinch: float, gameProcessedEvent: bool)` | - | None | Unsafe | - |
| Event | `StatusBarTapped` | `StatusBarTapped(position: Vector2)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `TextBoxFocusReleased` | `TextBoxFocusReleased(textboxReleased: TextBox)` | - | None | Unsafe | - |
| Event | `TextBoxFocused` | `TextBoxFocused(textboxFocused: TextBox)` | - | None | Unsafe | - |
| Event | `TouchEnded` | `TouchEnded(touch: InputObject, gameProcessedEvent: bool)` | - | None | Unsafe | - |
| Event | `TouchLongPress` | `TouchLongPress(touchPositions: Array, state: UserInputState, gameProcessedEvent: bool)` | - | None | Unsafe | - |
| Event | `TouchMoved` | `TouchMoved(touch: InputObject, gameProcessedEvent: bool)` | - | None | Unsafe | - |
| Event | `TouchPan` | `TouchPan(touchPositions: Array, totalTranslation: Vector2, velocity: Vector2, state: UserInputState, gameProcessedEvent: bool)` | - | None | Unsafe | - |
| Event | `TouchPinch` | `TouchPinch(touchPositions: Array, scale: float, velocity: float, state: UserInputState, gameProcessedEvent: bool)` | - | None | Unsafe | - |
| Event | `TouchRotate` | `TouchRotate(touchPositions: Array, rotation: float, velocity: float, state: UserInputState, gameProcessedEvent: bool)` | - | None | Unsafe | - |
| Event | `TouchStarted` | `TouchStarted(touch: InputObject, gameProcessedEvent: bool)` | - | None | Unsafe | - |
| Event | `TouchSwipe` | `TouchSwipe(swipeDirection: SwipeDirection, numberOfTouches: int, gameProcessedEvent: bool)` | - | None | Unsafe | - |
| Event | `TouchTap` | `TouchTap(touchPositions: Array, gameProcessedEvent: bool)` | - | None | Unsafe | - |
| Event | `TouchTapInWorld` | `TouchTapInWorld(position: Vector2, processedByUI: bool)` | - | None | Unsafe | - |
| Event | `UserCFrameChanged` | `UserCFrameChanged(type: UserCFrame, value: CFrame)` | - | None | Unsafe | - |
| Event | `WindowFocusReleased` | `WindowFocusReleased()` | - | None | Unsafe | - |
| Event | `WindowFocused` | `WindowFocused()` | - | None | Unsafe | - |

### UserService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetUserInfosByUserIdsAsync` | `GetUserInfosByUserIdsAsync(userIds: Array): Array` | - | None | Unsafe | Yields |

### UserSettings

- Superclass: `GenericSettings`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `IsUserFeatureEnabled` | `IsUserFeatureEnabled(name: string): bool` | - | None | Unsafe | - |
| Function | `Reset` | `Reset(): null` | - | None | Unsafe | - |
| Function | `SaveState` | `SaveState(): null` | - | RobloxScriptSecurity | Unsafe | - |

### UserStorageService

- Superclass: `LocalStorageService`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### ValueBase

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable`
- Member count: 0


### Vector3Curve

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `GetValueAtTime` | `GetValueAtTime(time: float): Array` | - | None | Unsafe | - |
| Function | `X` | `X(): FloatCurve` | - | None | Unsafe | - |
| Function | `Y` | `Y(): FloatCurve` | - | None | Unsafe | - |
| Function | `Z` | `Z(): FloatCurve` | - | None | Unsafe | - |

### Vector3Value

- Superclass: `ValueBase`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Value` | `Value: Vector3` | Data | Read=None; Write=None | ReadSafe | - |
| Event | `Changed` | `Changed(value: Vector3)` | - | None | Unsafe | - |
| Event | `changed` | `changed(value: Vector3)` | - | None | Unsafe | Deprecated |

### VectorForce

- Superclass: `Constraint`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ApplyAtCenterOfMass` | `ApplyAtCenterOfMass: bool` | VectorForce | Read=None; Write=None | ReadSafe | - |
| Property | `Force` | `Force: Vector3` | VectorForce | Read=None; Write=None | ReadSafe | - |
| Property | `RelativeTo` | `RelativeTo: ActuatorRelativeTo` | VectorForce | Read=None; Write=None | ReadSafe | - |

### VehicleController

- Superclass: `Controller`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### VehicleSeat

- Superclass: `BasePart`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 12

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AreHingesDetected` | `AreHingesDetected: int` | Control | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Disabled` | `Disabled: bool` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `HeadsUpDisplay` | `HeadsUpDisplay: bool` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `MaxSpeed` | `MaxSpeed: float` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `Occupant` | `Occupant: Humanoid` | Control | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Steer` | `Steer: int` | Control | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `SteerFloat` | `SteerFloat: float` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `Throttle` | `Throttle: int` | Control | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `ThrottleFloat` | `ThrottleFloat: float` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `Torque` | `Torque: float` | Control | Read=None; Write=None | ReadSafe | - |
| Property | `TurnSpeed` | `TurnSpeed: float` | Control | Read=None; Write=None | ReadSafe | - |
| Function | `Sit` | `Sit(humanoid: Instance): null` | - | None | Unsafe | - |

### VelocityMotor

- Superclass: `JointInstance`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `CurrentAngle` | `CurrentAngle: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `DesiredAngle` | `DesiredAngle: float` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `Hole` | `Hole: Hole` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `MaxVelocity` | `MaxVelocity: float` | Data | Read=None; Write=None | ReadSafe | - |

### VersionControlService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 1

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `ScriptCollabEnabled` | `ScriptCollabEnabled: bool` | Behavior | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |

### VideoCaptureService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Active` | `Active: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `CameraID` | `CameraID: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Function | `GetCameraDevices` | `GetCameraDevices(): Map` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `DevicesChanged` | `DevicesChanged()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `Error` | `Error(cameraid: string, errorcode: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `Started` | `Started(cameraid: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `Stopped` | `Stopped(cameraid: string)` | - | RobloxScriptSecurity | Unsafe | - |

### VideoFrame

- Superclass: `GuiObject`
- MemoryCategory: `Gui`
- Tags: `-`
- Member count: 15

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `IsLoaded` | `IsLoaded: bool` | Video | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Looped` | `Looped: bool` | Video | Read=None; Write=None | ReadSafe | - |
| Property | `Playing` | `Playing: bool` | Video | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Resolution` | `Resolution: Vector2` | Video | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `TimeLength` | `TimeLength: double` | Video | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `TimePosition` | `TimePosition: double` | Video | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Video` | `Video: Content` | Video | Read=None; Write=None | ReadSafe | - |
| Property | `Volume` | `Volume: float` | Video | Read=None; Write=None | ReadSafe | - |
| Function | `Pause` | `Pause(): null` | - | None | Unsafe | - |
| Function | `Play` | `Play(): null` | - | None | Unsafe | - |
| Event | `DidLoop` | `DidLoop(video: string)` | - | None | Unsafe | - |
| Event | `Ended` | `Ended(video: string)` | - | None | Unsafe | - |
| Event | `Loaded` | `Loaded(video: string)` | - | None | Unsafe | - |
| Event | `Paused` | `Paused(video: string)` | - | None | Unsafe | - |
| Event | `Played` | `Played(video: string)` | - | None | Unsafe | - |

### VideoService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### ViewportFrame

- Superclass: `GuiObject`
- MemoryCategory: `Gui`
- Tags: `-`
- Member count: 7

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Ambient` | `Ambient: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `CurrentCamera` | `CurrentCamera: Camera` | Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `ImageColor3` | `ImageColor3: Color3` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `ImageTransparency` | `ImageTransparency: float` | Image | Read=None; Write=None | ReadSafe | - |
| Property | `IsMirrored` | `IsMirrored: bool` | Appearance | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Property | `LightColor` | `LightColor: Color3` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `LightDirection` | `LightDirection: Vector3` | Appearance | Read=None; Write=None | ReadSafe | - |

### VirtualInputManager

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `Service`
- Member count: 26

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AdditionalLuaState` | `AdditionalLuaState: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, NotReplicated |
| Function | `Dump` | `Dump(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `HandleGamepadAxisInput` | `HandleGamepadAxisInput(objectId: int, keyCode: KeyCode, x: float, y: float, z: float): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `HandleGamepadButtonInput` | `HandleGamepadButtonInput(deviceId: int, keyCode: KeyCode, buttonState: int): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `HandleGamepadConnect` | `HandleGamepadConnect(deviceId: int): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `HandleGamepadDisconnect` | `HandleGamepadDisconnect(deviceId: int): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SendAccelerometerEvent` | `SendAccelerometerEvent(x: float, y: float, z: float): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SendGravityEvent` | `SendGravityEvent(x: float, y: float, z: float): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SendGyroscopeEvent` | `SendGyroscopeEvent(quatX: float, quatY: float, quatZ: float, quatW: float): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SendKeyEvent` | `SendKeyEvent(isPressed: bool, keyCode: KeyCode, isRepeatedKey: bool, layerCollector: Instance): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SendMouseButtonEvent` | `SendMouseButtonEvent(x: int, y: int, mouseButton: int, isDown: bool, layerCollector: Instance, repeatCount: int): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SendMouseMoveEvent` | `SendMouseMoveEvent(x: float, y: float, layerCollector: Instance): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SendMouseWheelEvent` | `SendMouseWheelEvent(x: float, y: float, isForwardScroll: bool, layerCollector: Instance): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SendTextInputCharacterEvent` | `SendTextInputCharacterEvent(str: string, layerCollector: Instance): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SendTouchEvent` | `SendTouchEvent(touchId: int64, state: int, x: float, y: float): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetInputTypesToIgnore` | `SetInputTypesToIgnore(inputTypesToIgnore: Variant): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `StartPlaying` | `StartPlaying(fileName: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `StartPlayingJSON` | `StartPlayingJSON(string: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `StartRecording` | `StartRecording(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `StopPlaying` | `StopPlaying(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `StopRecording` | `StopRecording(): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `sendRobloxEvent` | `sendRobloxEvent(namespace: string, detail: string, detailType: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `sendThemeChangeEvent` | `sendThemeChangeEvent(themeName: string): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `WaitForInputEventsProcessed` | `WaitForInputEventsProcessed(): null` | - | RobloxScriptSecurity | Unsafe | Yields |
| Event | `PlaybackCompleted` | `PlaybackCompleted(additionalLuaState: string)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `RecordingCompleted` | `RecordingCompleted(result: string)` | - | RobloxScriptSecurity | Unsafe | - |

### VirtualUser

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 13

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `Button1Down` | `Button1Down(position: Vector2, camera: CFrame = Identity): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `Button1Up` | `Button1Up(position: Vector2, camera: CFrame = Identity): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `Button2Down` | `Button2Down(position: Vector2, camera: CFrame = Identity): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `Button2Up` | `Button2Up(position: Vector2, camera: CFrame = Identity): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `CaptureController` | `CaptureController(): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `ClickButton1` | `ClickButton1(position: Vector2, camera: CFrame = Identity): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `ClickButton2` | `ClickButton2(position: Vector2, camera: CFrame = Identity): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `MoveMouse` | `MoveMouse(position: Vector2, camera: CFrame = Identity): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `SetKeyDown` | `SetKeyDown(key: string): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `SetKeyUp` | `SetKeyUp(key: string): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `StartRecording` | `StartRecording(): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `StopRecording` | `StopRecording(): string` | - | LocalUserSecurity | Unsafe | - |
| Function | `TypeKey` | `TypeKey(key: string): null` | - | LocalUserSecurity | Unsafe | - |

### VisibilityCheckDispatcher

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### VisibilityService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### Visit

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotReplicated`
- Member count: 0


### VoiceChatInternal

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service, NotBrowsable`
- Member count: 31

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `VoiceChatState` | `VoiceChatState: VoiceChatState` | State | Read=None; Write=None | ReadSafe | Hidden, ReadOnly, NotReplicated, Deprecated |
| Function | `GetAndClearCallFailureMessage` | `GetAndClearCallFailureMessage(): string` | - | RobloxScriptSecurity | Unsafe | Deprecated |
| Function | `GetAudioProcessingSettings` | `GetAudioProcessingSettings(): Tuple` | - | None | Unsafe | Deprecated |
| Function | `GetChannelId` | `GetChannelId(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetGroupId` | `GetGroupId(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetMicDevices` | `GetMicDevices(): Tuple` | - | None | Unsafe | Deprecated |
| Function | `GetParticipants` | `GetParticipants(): Array` | - | None | Unsafe | Deprecated |
| Function | `GetSessionId` | `GetSessionId(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `GetSpeakerDevices` | `GetSpeakerDevices(): Tuple` | - | None | Unsafe | Deprecated |
| Function | `GetVoiceChatApiVersion` | `GetVoiceChatApiVersion(): int` | - | None | Unsafe | Deprecated |
| Function | `GetVoiceChatAvailable` | `GetVoiceChatAvailable(): int` | - | None | Unsafe | Deprecated |
| Function | `GetVoiceExperienceId` | `GetVoiceExperienceId(): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsContextVoiceEnabled` | `IsContextVoiceEnabled(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsPublishPaused` | `IsPublishPaused(): bool` | - | None | Unsafe | Deprecated |
| Function | `IsSubscribePaused` | `IsSubscribePaused(userId: int64): bool` | - | None | Unsafe | Deprecated |
| Function | `JoinByGroupId` | `JoinByGroupId(groupId: string, isMicMuted: bool = false): bool` | - | None | Unsafe | Deprecated |
| Function | `JoinByGroupIdToken` | `JoinByGroupIdToken(groupId: string, isMicMuted: bool, isRetry: bool = false): bool` | - | None | Unsafe | Deprecated |
| Function | `Leave` | `Leave(): null` | - | None | Unsafe | Deprecated |
| Function | `PublishPause` | `PublishPause(paused: bool): bool` | - | None | Unsafe | Deprecated |
| Function | `SetMicDevice` | `SetMicDevice(micDeviceName: string, micDeviceGuid: string): null` | - | None | Unsafe | Deprecated |
| Function | `SetSpeakerDevice` | `SetSpeakerDevice(speakerDeviceName: string, speakerDeviceGuid: string): null` | - | None | Unsafe | Deprecated |
| Function | `SubscribeBlock` | `SubscribeBlock(userId: int64): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SubscribePause` | `SubscribePause(userId: int64, paused: bool): bool` | - | None | Unsafe | Deprecated |
| Function | `SubscribePauseAll` | `SubscribePauseAll(paused: bool): bool` | - | None | Unsafe | Deprecated |
| Function | `SubscribeRetry` | `SubscribeRetry(userId: int64): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SubscribeUnblock` | `SubscribeUnblock(userId: int64): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsVoiceEnabledForUserIdAsync` | `IsVoiceEnabledForUserIdAsync(userId: int64): bool` | - | None | Unsafe | Yields |
| Event | `LocalPlayerModerated` | `LocalPlayerModerated()` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `ParticipantsStateChanged` | `ParticipantsStateChanged(participantsLeft: Array, participantsJoined: Array, updatedStates: Array)` | - | RobloxScriptSecurity | Unsafe | Deprecated |
| Event | `PlayerMicActivitySignalChange` | `PlayerMicActivitySignalChange(activityInfo: Dictionary)` | - | RobloxScriptSecurity | Unsafe | Deprecated |
| Event | `StateChanged` | `StateChanged(old: VoiceChatState, new: VoiceChatState)` | - | None | Unsafe | Deprecated |

### VoiceChatService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `EnableDefaultVoice` | `EnableDefaultVoice: bool` | Behavior | Read=PluginSecurity; Write=PluginSecurity | ReadSafe | - |
| Property | `UseNewJoinFlow` | `UseNewJoinFlow: bool` | Data | Read=RobloxSecurity; Write=RobloxSecurity | ReadSafe | Hidden |
| Property | `VoiceChatEnabledForPlaceOnRcc` | `VoiceChatEnabledForPlaceOnRcc: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Property | `VoiceChatEnabledForUniverseOnRcc` | `VoiceChatEnabledForUniverseOnRcc: bool` | State | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden |
| Function | `IsVoiceEnabledForUserIdAsync` | `IsVoiceEnabledForUserIdAsync(userId: int64): bool` | - | None | Unsafe | Yields |

### VRService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 23

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AutomaticScaling` | `AutomaticScaling: VRScaling` | Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `DidPointerHit` | `DidPointerHit: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `FadeOutViewOnCollision` | `FadeOutViewOnCollision: bool` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `GuiInputUserCFrame` | `GuiInputUserCFrame: UserCFrame` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `LaserDistance` | `LaserDistance: float` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `PointerHitCFrame` | `PointerHitCFrame: CFrame` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `VRDeviceAvailable` | `VRDeviceAvailable: bool` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `VRDeviceName` | `VRDeviceName: string` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Property | `VREnabled` | `VREnabled: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `VRSessionState` | `VRSessionState: VRSessionState` | Data | Read=RobloxScriptSecurity; Write=RobloxScriptSecurity | ReadSafe | Hidden, ReadOnly, NotReplicated |
| Function | `GetTouchpadMode` | `GetTouchpadMode(pad: VRTouchpad): VRTouchpadMode` | - | None | Unsafe | - |
| Function | `GetUserCFrame` | `GetUserCFrame(type: UserCFrame): CFrame` | - | None | Unsafe | - |
| Function | `GetUserCFrameEnabled` | `GetUserCFrameEnabled(type: UserCFrame): bool` | - | None | Unsafe | - |
| Function | `IsMaquettes` | `IsMaquettes(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `IsVRAppBuild` | `IsVRAppBuild(): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `RecenterUserHeadCFrame` | `RecenterUserHeadCFrame(): null` | - | None | Unsafe | - |
| Function | `RequestNavigation` | `RequestNavigation(cframe: CFrame, inputUserCFrame: UserCFrame): null` | - | None | Unsafe | - |
| Function | `SetTouchpadMode` | `SetTouchpadMode(pad: VRTouchpad, mode: VRTouchpadMode): null` | - | None | Unsafe | - |
| Event | `LaserPointerTriggered` | `LaserPointerTriggered(input: InputObject)` | - | RobloxScriptSecurity | Unsafe | - |
| Event | `NavigationRequested` | `NavigationRequested(cframe: CFrame, inputUserCFrame: UserCFrame)` | - | None | Unsafe | - |
| Event | `TouchpadModeChanged` | `TouchpadModeChanged(pad: VRTouchpad, mode: VRTouchpadMode)` | - | None | Unsafe | - |
| Event | `UserCFrameChanged` | `UserCFrameChanged(type: UserCFrame, value: CFrame)` | - | None | Unsafe | - |
| Event | `UserCFrameEnabled` | `UserCFrameEnabled(type: UserCFrame, enabled: bool)` | - | None | Unsafe | - |

### VRStatusService

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotCreatable, Service`
- Member count: 0


### WedgePart

- Superclass: `FormFactorPart`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 0


### Weld

- Superclass: `JointInstance`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 0


### WeldConstraint

- Superclass: `Instance`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 4

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Active` | `Active: bool` | Behavior | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `Enabled` | `Enabled: bool` | Behavior | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Part0` | `Part0: BasePart` | Parts | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `Part1` | `Part1: BasePart` | Parts | Read=None; Write=None | ReadSafe | NotReplicated |

### Wire

- Superclass: `Instance`
- MemoryCategory: `Instances`
- Tags: `NotBrowsable`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Connected` | `Connected: bool` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `SourceInstance` | `SourceInstance: Instance` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `SourceName` | `SourceName: string` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `TargetInstance` | `TargetInstance: Instance` | Data | Read=None; Write=None | ReadSafe | - |
| Property | `TargetName` | `TargetName: string` | Data | Read=None; Write=None | ReadSafe | - |

### WireframeHandleAdornment

- Superclass: `HandleAdornment`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 5

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Scale` | `Scale: Vector3` | Data | Read=None; Write=None | ReadSafe | - |
| Function | `AddLine` | `AddLine(from: Vector3, to: Vector3): null` | - | None | Unsafe | - |
| Function | `AddLines` | `AddLines(points: Array): null` | - | None | Unsafe | - |
| Function | `AddPath` | `AddPath(points: Array, loop: bool): null` | - | None | Unsafe | - |
| Function | `Clear` | `Clear(): null` | - | None | Unsafe | - |

### Workspace

- Superclass: `WorldRoot`
- MemoryCategory: `PhysicsParts`
- Tags: `NotCreatable, Service`
- Member count: 45

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AirDensity` | `AirDensity: float` | AirProperties | Read=None; Write=None | ReadSafe | - |
| Property | `AllowThirdPartySales` | `AllowThirdPartySales: bool` | Behavior | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `AvatarUnificationMode` | `AvatarUnificationMode: AvatarUnificationMode` | Behavior | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `ClientAnimatorThrottling` | `ClientAnimatorThrottling: ClientAnimatorThrottlingMode` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `CurrentCamera` | `CurrentCamera: Camera` | Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `DistributedGameTime` | `DistributedGameTime: double` | Data | Read=None; Write=None | ReadSafe | NotReplicated |
| Property | `FallenPartsDestroyHeight` | `FallenPartsDestroyHeight: float` | Behavior | Read=None; Write=PluginSecurity | ReadSafe | - |
| Property | `FilteringEnabled` | `FilteringEnabled: bool` | Behavior | Read=None; Write=PluginSecurity | ReadSafe | Hidden, NotReplicated, Deprecated |
| Property | `FluidForces` | `FluidForces: FluidForces` | Behavior | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `GlobalWind` | `GlobalWind: Vector3` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `Gravity` | `Gravity: float` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `HumanoidOnlySetCollisionsOnStateChange` | `HumanoidOnlySetCollisionsOnStateChange: HumanoidOnlySetCollisionsOnStateChange` | Behavior | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `IKControlConstraintSupport` | `IKControlConstraintSupport: IKControlConstraintSupport` | Behavior | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `InterpolationThrottling` | `InterpolationThrottling: InterpolationThrottlingMode` | Behavior | Read=None; Write=PluginSecurity | ReadSafe | - |
| Property | `MeshPartHeadsAndAccessories` | `MeshPartHeadsAndAccessories: MeshPartHeadsAndAccessories` | Behavior | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `ModelStreamingBehavior` | `ModelStreamingBehavior: ModelStreamingBehavior` | Streaming | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `PhysicsSteppingMethod` | `PhysicsSteppingMethod: PhysicsSteppingMethod` | Behavior | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `RejectCharacterDeletions` | `RejectCharacterDeletions: RejectCharacterDeletions` | Networking | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `ReplicateInstanceDestroySetting` | `ReplicateInstanceDestroySetting: ReplicateInstanceDestroySetting` | Behavior | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `Retargeting` | `Retargeting: AnimatorRetargetingMode` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `SignalBehavior` | `SignalBehavior: SignalBehavior` | Behavior | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `StreamOutBehavior` | `StreamOutBehavior: StreamOutBehavior` | Streaming | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `StreamingEnabled` | `StreamingEnabled: bool` | Streaming | Read=None; Write=PluginSecurity | ReadSafe | - |
| Property | `StreamingIntegrityMode` | `StreamingIntegrityMode: StreamingIntegrityMode` | Streaming | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `StreamingMinRadius` | `StreamingMinRadius: int` | Streaming | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `StreamingTargetRadius` | `StreamingTargetRadius: int` | Streaming | Read=None; Write=None | ReadSafe | NotScriptable |
| Property | `Terrain` | `Terrain: Terrain` | Behavior | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `TouchesUseCollisionGroups` | `TouchesUseCollisionGroups: bool` | Behavior | Read=None; Write=None | ReadSafe | NotScriptable |
| Function | `BreakJoints` | `BreakJoints(objects: Objects): null` | - | PluginSecurity | Unsafe | Deprecated |
| Function | `CalculateJumpDistance` | `CalculateJumpDistance(gravity: float, jumpPower: float, walkSpeed: float): float` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `CalculateJumpHeight` | `CalculateJumpHeight(gravity: float, jumpPower: float): float` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `CalculateJumpPower` | `CalculateJumpPower(gravity: float, jumpHeight: float): float` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ExperimentalSolverIsEnabled` | `ExperimentalSolverIsEnabled(): bool` | - | LocalUserSecurity | Unsafe | - |
| Function | `GetNumAwakeParts` | `GetNumAwakeParts(): int` | - | None | Safe | - |
| Function | `GetPhysicsThrottling` | `GetPhysicsThrottling(): int` | - | None | Safe | - |
| Function | `GetRealPhysicsFPS` | `GetRealPhysicsFPS(): double` | - | None | Safe | - |
| Function | `GetServerTimeNow` | `GetServerTimeNow(): double` | - | None | Safe | - |
| Function | `JoinToOutsiders` | `JoinToOutsiders(objects: Objects, jointType: JointCreationMode): null` | - | None | Unsafe | - |
| Function | `MakeJoints` | `MakeJoints(objects: Objects): null` | - | PluginSecurity | Unsafe | Deprecated |
| Function | `PGSIsEnabled` | `PGSIsEnabled(): bool` | - | None | Unsafe | - |
| Function | `SetMeshPartHeadsAndAccessories` | `SetMeshPartHeadsAndAccessories(value: MeshPartHeadsAndAccessories): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetPhysicsThrottleEnabled` | `SetPhysicsThrottleEnabled(value: bool): null` | - | LocalUserSecurity | Unsafe | - |
| Function | `UnjoinFromOutsiders` | `UnjoinFromOutsiders(objects: Objects): null` | - | None | Unsafe | - |
| Function | `ZoomToExtents` | `ZoomToExtents(): null` | - | PluginSecurity | Unsafe | - |
| Event | `PersistentLoaded` | `PersistentLoaded(player: Player)` | - | None | Unsafe | - |

### WorldModel

- Superclass: `WorldRoot`
- MemoryCategory: `PhysicsParts`
- Tags: `-`
- Member count: 0


### WorldRoot

- Superclass: `Model`
- MemoryCategory: `PhysicsParts`
- Tags: `NotCreatable`
- Member count: 23

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Function | `ArePartsTouchingOthers` | `ArePartsTouchingOthers(partList: Objects, overlapIgnored: float = 0.000199999995): bool` | - | None | Unsafe | - |
| Function | `Blockcast` | `Blockcast(cframe: CFrame, size: Vector3, direction: Vector3, params: RaycastParams = RaycastParams{IgnoreWater=false, BruteForceAllSlow=false, RespectCanCollide=false, CollisionGroup=Default, FilterDescendantsInstances={}}): RaycastResult` | - | None | Safe | - |
| Function | `BulkMoveTo` | `BulkMoveTo(partList: Objects, cframeList: Array, eventMode: BulkMoveMode = FireAllEvents): null` | - | None | Unsafe | - |
| Function | `CacheCurrentTerrain` | `CacheCurrentTerrain(id: string, center: Vector3, radius: float): string` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `ClearCachedTerrain` | `ClearCachedTerrain(id: string): bool` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `FindPartOnRay` | `FindPartOnRay(ray: Ray, ignoreDescendantsInstance: Instance = nil, terrainCellsAreCubes: bool = false, ignoreWater: bool = false): Tuple` | - | None | Unsafe | Deprecated |
| Function | `FindPartOnRayWithIgnoreList` | `FindPartOnRayWithIgnoreList(ray: Ray, ignoreDescendantsTable: Objects, terrainCellsAreCubes: bool = false, ignoreWater: bool = false): Tuple` | - | None | Unsafe | Deprecated |
| Function | `FindPartOnRayWithWhitelist` | `FindPartOnRayWithWhitelist(ray: Ray, whitelistDescendantsTable: Objects, ignoreWater: bool = false): Tuple` | - | None | Unsafe | Deprecated |
| Function | `FindPartsInRegion3` | `FindPartsInRegion3(region: Region3, ignoreDescendantsInstance: Instance = nil, maxParts: int = 20): Objects` | - | None | Unsafe | Deprecated |
| Function | `FindPartsInRegion3WithIgnoreList` | `FindPartsInRegion3WithIgnoreList(region: Region3, ignoreDescendantsTable: Objects, maxParts: int = 20): Objects` | - | None | Unsafe | Deprecated |
| Function | `FindPartsInRegion3WithWhiteList` | `FindPartsInRegion3WithWhiteList(region: Region3, whitelistDescendantsTable: Objects, maxParts: int = 20): Objects` | - | None | Unsafe | Deprecated |
| Function | `GetPartBoundsInBox` | `GetPartBoundsInBox(cframe: CFrame, size: Vector3, overlapParams: OverlapParams = OverlapParams{MaxParts=false, BruteForceAllSlow=false, RespectCanCollide=false, CollisionGroup=Default, FilterDescendantsInstances={}}): Objects` | - | None | Safe | - |
| Function | `GetPartBoundsInRadius` | `GetPartBoundsInRadius(position: Vector3, radius: float, overlapParams: OverlapParams = OverlapParams{MaxParts=false, BruteForceAllSlow=false, RespectCanCollide=false, CollisionGroup=Default, FilterDescendantsInstances={}}): Objects` | - | None | Safe | - |
| Function | `GetPartsInPart` | `GetPartsInPart(part: BasePart, overlapParams: OverlapParams = OverlapParams{MaxParts=false, BruteForceAllSlow=false, RespectCanCollide=false, CollisionGroup=Default, FilterDescendantsInstances={}}): Objects` | - | None | Safe | - |
| Function | `IKMoveTo` | `IKMoveTo(part: BasePart, target: CFrame, translateStiffness: float = 0.5, rotateStiffness: float = 0.5, collisionsMode: IKCollisionsMode = OtherMechanismsAnchored): null` | - | PluginSecurity | Unsafe | - |
| Function | `IsRegion3Empty` | `IsRegion3Empty(region: Region3, ignoreDescendentsInstance: Instance = nil): bool` | - | None | Unsafe | Deprecated |
| Function | `IsRegion3EmptyWithIgnoreList` | `IsRegion3EmptyWithIgnoreList(region: Region3, ignoreDescendentsTable: Objects): bool` | - | None | Unsafe | Deprecated |
| Function | `Raycast` | `Raycast(origin: Vector3, direction: Vector3, raycastParams: RaycastParams = RaycastParams{IgnoreWater=false, BruteForceAllSlow=false, RespectCanCollide=false, CollisionGroup=Default, FilterDescendantsInstances={}}): RaycastResult` | - | None | Safe | - |
| Function | `RaycastCachedTerrain` | `RaycastCachedTerrain(id: string, origin: Vector3, direction: Vector3, ignoreWater: bool): RaycastResult` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `SetInsertPoint` | `SetInsertPoint(point: Vector3, ignoreGrid: bool = false): null` | - | RobloxScriptSecurity | Unsafe | - |
| Function | `Spherecast` | `Spherecast(position: Vector3, radius: float, direction: Vector3, params: RaycastParams = RaycastParams{IgnoreWater=false, BruteForceAllSlow=false, RespectCanCollide=false, CollisionGroup=Default, FilterDescendantsInstances={}}): RaycastResult` | - | None | Safe | - |
| Function | `findPartOnRay` | `findPartOnRay(ray: Ray, ignoreDescendantsInstance: Instance = nil, terrainCellsAreCubes: bool = false, ignoreWater: bool = false): Tuple` | - | None | Unsafe | Deprecated |
| Function | `findPartsInRegion3` | `findPartsInRegion3(region: Region3, ignoreDescendantsInstance: Instance = nil, maxParts: int = 20): Objects` | - | None | Unsafe | Deprecated |

### WrapLayer

- Superclass: `BaseWrap`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 11

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `AutoSkin` | `AutoSkin: WrapLayerAutoSkin` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `BindOffset` | `BindOffset: CFrame` | Tuning | Read=None; Write=PluginSecurity | ReadSafe | - |
| Property | `Color` | `Color: Color3` | Debug | Read=None; Write=None | ReadSafe | NotReplicated, NotScriptable |
| Property | `DebugMode` | `DebugMode: WrapLayerDebugMode` | Debug | Read=None; Write=None | ReadSafe | NotReplicated, NotScriptable |
| Property | `Enabled` | `Enabled: bool` | Behavior | Read=None; Write=None | ReadSafe | - |
| Property | `Order` | `Order: int` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `Puffiness` | `Puffiness: float` | Appearance | Read=None; Write=None | ReadSafe | - |
| Property | `ReferenceMeshId` | `ReferenceMeshId: Content` | Appearance | Read=None; Write=PluginSecurity | ReadSafe | - |
| Property | `ReferenceOrigin` | `ReferenceOrigin: CFrame` | Appearance | Read=None; Write=PluginSecurity | ReadSafe | - |
| Property | `ReferenceOriginWorld` | `ReferenceOriginWorld: CFrame` | Data | Read=None; Write=None | ReadSafe | ReadOnly, NotReplicated |
| Property | `ShrinkFactor` | `ShrinkFactor: float` | Tuning | Read=None; Write=PluginSecurity | ReadSafe | - |

### WrapTarget

- Superclass: `BaseWrap`
- MemoryCategory: `Instances`
- Tags: `-`
- Member count: 3

| MemberType | Name | Signature | Category | Security | ThreadSafety | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| Property | `Color` | `Color: Color3` | Debug | Read=None; Write=None | ReadSafe | NotReplicated, NotScriptable |
| Property | `DebugMode` | `DebugMode: WrapTargetDebugMode` | Debug | Read=None; Write=None | ReadSafe | NotReplicated, NotScriptable |
| Property | `Stiffness` | `Stiffness: float` | Appearance | Read=None; Write=PluginSecurity | ReadSafe | - |

## Enums

### AccessModifierType

- Item count: 2

| Item | Value |
| --- | ---: |
| `Allow` | 0 |
| `Deny` | 1 |

### AccessoryType

- Item count: 20

| Item | Value |
| --- | ---: |
| `Unknown` | 0 |
| `Hat` | 1 |
| `Hair` | 2 |
| `Face` | 3 |
| `Neck` | 4 |
| `Shoulder` | 5 |
| `Front` | 6 |
| `Back` | 7 |
| `Waist` | 8 |
| `TShirt` | 9 |
| `Shirt` | 10 |
| `Pants` | 11 |
| `Jacket` | 12 |
| `Sweater` | 13 |
| `Shorts` | 14 |
| `LeftShoe` | 15 |
| `RightShoe` | 16 |
| `DressSkirt` | 17 |
| `Eyebrow` | 18 |
| `Eyelash` | 19 |

### ActionType

- Item count: 5

| Item | Value |
| --- | ---: |
| `Nothing` | 0 |
| `Pause` | 1 |
| `Lose` | 2 |
| `Draw` | 3 |
| `Win` | 4 |

### ActuatorRelativeTo

- Item count: 3

| Item | Value |
| --- | ---: |
| `Attachment0` | 0 |
| `Attachment1` | 1 |
| `World` | 2 |

### ActuatorType

- Item count: 3

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `Motor` | 1 |
| `Servo` | 2 |

### AdornCullingMode

- Item count: 2

| Item | Value |
| --- | ---: |
| `Automatic` | 0 |
| `Never` | 1 |

### AdShape

- Item count: 1

| Item | Value |
| --- | ---: |
| `HorizontalRectangle` | 1 |

### AdTeleportMethod

- Item count: 4

| Item | Value |
| --- | ---: |
| `Undefined` | 0 |
| `PortalForward` | 1 |
| `InGameMenuBackButton` | 2 |
| `UIBackButton` | 3 |

### AdUnitStatus

- Item count: 2

| Item | Value |
| --- | ---: |
| `Inactive` | 0 |
| `Active` | 1 |

### AlignType

- Item count: 2

| Item | Value |
| --- | ---: |
| `Parallel` | 0 |
| `Perpendicular` | 1 |

### AlphaMode

- Item count: 2

| Item | Value |
| --- | ---: |
| `Overlay` | 0 |
| `Transparency` | 1 |

### AnalyticsEconomyAction

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Acquire` | 1 |
| `Spend` | 2 |

### AnalyticsLogLevel

- Item count: 6

| Item | Value |
| --- | ---: |
| `Trace` | 0 |
| `Debug` | 1 |
| `Information` | 2 |
| `Warning` | 3 |
| `Error` | 4 |
| `Fatal` | 5 |

### AnalyticsProgressionStatus

- Item count: 5

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Begin` | 1 |
| `Complete` | 2 |
| `Abandon` | 3 |
| `Fail` | 4 |

### AnimationPriority

- Item count: 7

| Item | Value |
| --- | ---: |
| `Idle` | 0 |
| `Movement` | 1 |
| `Action` | 2 |
| `Action2` | 3 |
| `Action3` | 4 |
| `Action4` | 5 |
| `Core` | 1000 |

### AnimatorRetargetingMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Disabled` | 1 |
| `Enabled` | 2 |

### ApplyStrokeMode

- Item count: 2

| Item | Value |
| --- | ---: |
| `Contextual` | 0 |
| `Border` | 1 |

### AppShellActionType

- Item count: 11

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `OpenApp` | 1 |
| `TapChatTab` | 2 |
| `TapConversationEntry` | 3 |
| `TapAvatarTab` | 4 |
| `ReadConversation` | 5 |
| `TapGamePageTab` | 6 |
| `TapHomePageTab` | 7 |
| `GamePageLoaded` | 8 |
| `HomePageLoaded` | 9 |
| `AvatarEditorPageLoaded` | 10 |

### AppShellFeature

- Item count: 7

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `Chat` | 1 |
| `AvatarEditor` | 2 |
| `GamePage` | 3 |
| `HomePage` | 4 |
| `More` | 5 |
| `Landing` | 6 |

### AppUpdateStatus

- Item count: 5

| Item | Value |
| --- | ---: |
| `Unknown` | 0 |
| `NotSupported` | 1 |
| `Failed` | 2 |
| `NotAvailable` | 3 |
| `Available` | 4 |

### AspectType

- Item count: 2

| Item | Value |
| --- | ---: |
| `FitWithinMaxSize` | 0 |
| `ScaleWithParentSize` | 1 |

### AssetFetchStatus

- Item count: 5

| Item | Value |
| --- | ---: |
| `Success` | 0 |
| `Failure` | 1 |
| `None` | 2 |
| `Loading` | 3 |
| `TimedOut` | 4 |

### AssetType

- Item count: 59

| Item | Value |
| --- | ---: |
| `Image` | 1 |
| `TShirt` | 2 |
| `Audio` | 3 |
| `Mesh` | 4 |
| `Lua` | 5 |
| `Hat` | 8 |
| `Place` | 9 |
| `Model` | 10 |
| `Shirt` | 11 |
| `Pants` | 12 |
| `Decal` | 13 |
| `Head` | 17 |
| `Face` | 18 |
| `Gear` | 19 |
| `Badge` | 21 |
| `Animation` | 24 |
| `Torso` | 27 |
| `RightArm` | 28 |
| `LeftArm` | 29 |
| `LeftLeg` | 30 |
| `RightLeg` | 31 |
| `Package` | 32 |
| `GamePass` | 34 |
| `Plugin` | 38 |
| `MeshPart` | 40 |
| `HairAccessory` | 41 |
| `FaceAccessory` | 42 |
| `NeckAccessory` | 43 |
| `ShoulderAccessory` | 44 |
| `FrontAccessory` | 45 |
| `BackAccessory` | 46 |
| `WaistAccessory` | 47 |
| `ClimbAnimation` | 48 |
| `DeathAnimation` | 49 |
| `FallAnimation` | 50 |
| `IdleAnimation` | 51 |
| `JumpAnimation` | 52 |
| `RunAnimation` | 53 |
| `SwimAnimation` | 54 |
| `WalkAnimation` | 55 |
| `PoseAnimation` | 56 |
| `EarAccessory` | 57 |
| `EyeAccessory` | 58 |
| `EmoteAnimation` | 61 |
| `Video` | 62 |
| `TShirtAccessory` | 64 |
| `ShirtAccessory` | 65 |
| `PantsAccessory` | 66 |
| `JacketAccessory` | 67 |
| `SweaterAccessory` | 68 |
| `ShortsAccessory` | 69 |
| `LeftShoeAccessory` | 70 |
| `RightShoeAccessory` | 71 |
| `DressSkirtAccessory` | 72 |
| `FontFamily` | 73 |
| `EyebrowAccessory` | 76 |
| `EyelashAccessory` | 77 |
| `MoodAnimation` | 78 |
| `DynamicHead` | 79 |

### AssetTypeVerification

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 1 |
| `ClientOnly` | 2 |
| `Always` | 3 |

### AudioSubType

- Item count: 2

| Item | Value |
| --- | ---: |
| `Music` | 1 |
| `SoundEffect` | 2 |

### AudioWindowSize

- Item count: 3

| Item | Value |
| --- | ---: |
| `Small` | 0 |
| `Medium` | 1 |
| `Large` | 2 |

### AutoIndentRule

- Item count: 3

| Item | Value |
| --- | ---: |
| `Off` | 0 |
| `Absolute` | 1 |
| `Relative` | 2 |

### AutomaticSize

- Item count: 4

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `X` | 1 |
| `Y` | 2 |
| `XY` | 3 |

### AvatarAssetType

- Item count: 40

| Item | Value |
| --- | ---: |
| `TShirt` | 2 |
| `Hat` | 8 |
| `Shirt` | 11 |
| `Pants` | 12 |
| `Head` | 17 |
| `Face` | 18 |
| `Gear` | 19 |
| `Torso` | 27 |
| `RightArm` | 28 |
| `LeftArm` | 29 |
| `LeftLeg` | 30 |
| `RightLeg` | 31 |
| `HairAccessory` | 41 |
| `FaceAccessory` | 42 |
| `NeckAccessory` | 43 |
| `ShoulderAccessory` | 44 |
| `FrontAccessory` | 45 |
| `BackAccessory` | 46 |
| `WaistAccessory` | 47 |
| `ClimbAnimation` | 48 |
| `FallAnimation` | 50 |
| `IdleAnimation` | 51 |
| `JumpAnimation` | 52 |
| `RunAnimation` | 53 |
| `SwimAnimation` | 54 |
| `WalkAnimation` | 55 |
| `EmoteAnimation` | 61 |
| `TShirtAccessory` | 64 |
| `ShirtAccessory` | 65 |
| `PantsAccessory` | 66 |
| `JacketAccessory` | 67 |
| `SweaterAccessory` | 68 |
| `ShortsAccessory` | 69 |
| `LeftShoeAccessory` | 70 |
| `RightShoeAccessory` | 71 |
| `DressSkirtAccessory` | 72 |
| `EyebrowAccessory` | 76 |
| `EyelashAccessory` | 77 |
| `MoodAnimation` | 78 |
| `DynamicHead` | 79 |

### AvatarChatServiceFeature

- Item count: 10

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `UniverseAudio` | 1 |
| `UniverseVideo` | 2 |
| `PlaceAudio` | 4 |
| `PlaceVideo` | 8 |
| `UserAudioEligible` | 16 |
| `UserAudio` | 32 |
| `UserVideoEligible` | 64 |
| `UserVideo` | 128 |
| `UserBanned` | 256 |

### AvatarContextMenuOption

- Item count: 4

| Item | Value |
| --- | ---: |
| `Friend` | 0 |
| `Chat` | 1 |
| `Emote` | 2 |
| `InspectMenu` | 3 |

### AvatarItemType

- Item count: 2

| Item | Value |
| --- | ---: |
| `Asset` | 1 |
| `Bundle` | 2 |

### AvatarJointUpgrade

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Enabled` | 1 |
| `Disabled` | 2 |

### AvatarPromptResult

- Item count: 3

| Item | Value |
| --- | ---: |
| `Success` | 1 |
| `PermissionDenied` | 2 |
| `Failed` | 3 |

### AvatarThumbnailCustomizationType

- Item count: 2

| Item | Value |
| --- | ---: |
| `Closeup` | 1 |
| `FullBody` | 2 |

### AvatarUnificationMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Disabled` | 1 |
| `Enabled` | 2 |

### Axis

- Item count: 3

| Item | Value |
| --- | ---: |
| `X` | 0 |
| `Y` | 1 |
| `Z` | 2 |

### BinType

- Item count: 5

| Item | Value |
| --- | ---: |
| `Script` | 0 |
| `GameTool` | 1 |
| `Grab` | 2 |
| `Clone` | 3 |
| `Hammer` | 4 |

### BodyPart

- Item count: 6

| Item | Value |
| --- | ---: |
| `Head` | 0 |
| `Torso` | 1 |
| `LeftArm` | 2 |
| `RightArm` | 3 |
| `LeftLeg` | 4 |
| `RightLeg` | 5 |

### BodyPartR15

- Item count: 17

| Item | Value |
| --- | ---: |
| `Head` | 0 |
| `UpperTorso` | 1 |
| `LowerTorso` | 2 |
| `LeftFoot` | 3 |
| `LeftLowerLeg` | 4 |
| `LeftUpperLeg` | 5 |
| `RightFoot` | 6 |
| `RightLowerLeg` | 7 |
| `RightUpperLeg` | 8 |
| `LeftHand` | 9 |
| `LeftLowerArm` | 10 |
| `LeftUpperArm` | 11 |
| `RightHand` | 12 |
| `RightLowerArm` | 13 |
| `RightUpperArm` | 14 |
| `RootPart` | 15 |
| `Unknown` | 17 |

### BorderMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `Outline` | 0 |
| `Middle` | 1 |
| `Inset` | 2 |

### BreakpointRemoveReason

- Item count: 3

| Item | Value |
| --- | ---: |
| `Requested` | 0 |
| `ScriptChanged` | 1 |
| `ScriptRemoved` | 2 |

### BreakReason

- Item count: 4

| Item | Value |
| --- | ---: |
| `Other` | 0 |
| `Error` | 1 |
| `SpecialBreakpoint` | 2 |
| `UserBreakpoint` | 3 |

### BulkMoveMode

- Item count: 2

| Item | Value |
| --- | ---: |
| `FireAllEvents` | 0 |
| `FireCFrameChanged` | 1 |

### BundleType

- Item count: 5

| Item | Value |
| --- | ---: |
| `BodyParts` | 1 |
| `Animations` | 2 |
| `Shoes` | 3 |
| `DynamicHead` | 4 |
| `DynamicHeadAvatar` | 5 |

### Button

- Item count: 2

| Item | Value |
| --- | ---: |
| `Dismount` | 8 |
| `Jump` | 32 |

### ButtonStyle

- Item count: 6

| Item | Value |
| --- | ---: |
| `Custom` | 0 |
| `RobloxButtonDefault` | 1 |
| `RobloxButton` | 2 |
| `RobloxRoundButton` | 3 |
| `RobloxRoundDefaultButton` | 4 |
| `RobloxRoundDropdownButton` | 5 |

### CageType

- Item count: 2

| Item | Value |
| --- | ---: |
| `Inner` | 0 |
| `Outer` | 1 |

### CameraMode

- Item count: 2

| Item | Value |
| --- | ---: |
| `Classic` | 0 |
| `LockFirstPerson` | 1 |

### CameraPanMode

- Item count: 2

| Item | Value |
| --- | ---: |
| `Classic` | 0 |
| `EdgeBump` | 1 |

### CameraType

- Item count: 8

| Item | Value |
| --- | ---: |
| `Fixed` | 0 |
| `Attach` | 1 |
| `Watch` | 2 |
| `Track` | 3 |
| `Follow` | 4 |
| `Custom` | 5 |
| `Scriptable` | 6 |
| `Orbital` | 7 |

### CatalogCategoryFilter

- Item count: 6

| Item | Value |
| --- | ---: |
| `None` | 1 |
| `Featured` | 2 |
| `Collectibles` | 3 |
| `CommunityCreations` | 4 |
| `Premium` | 5 |
| `Recommended` | 6 |

### CatalogSortAggregation

- Item count: 6

| Item | Value |
| --- | ---: |
| `Past12Hours` | 1 |
| `PastDay` | 2 |
| `Past3Days` | 3 |
| `PastWeek` | 4 |
| `PastMonth` | 5 |
| `AllTime` | 6 |

### CatalogSortType

- Item count: 6

| Item | Value |
| --- | ---: |
| `Relevance` | 1 |
| `PriceHighToLow` | 2 |
| `PriceLowToHigh` | 3 |
| `MostFavorited` | 5 |
| `RecentlyCreated` | 6 |
| `Bestselling` | 7 |

### CellBlock

- Item count: 5

| Item | Value |
| --- | ---: |
| `Solid` | 0 |
| `VerticalWedge` | 1 |
| `CornerWedge` | 2 |
| `InverseCornerWedge` | 3 |
| `HorizontalWedge` | 4 |

### CellMaterial

- Item count: 18

| Item | Value |
| --- | ---: |
| `Empty` | 0 |
| `Grass` | 1 |
| `Sand` | 2 |
| `Brick` | 3 |
| `Granite` | 4 |
| `Asphalt` | 5 |
| `Iron` | 6 |
| `Aluminum` | 7 |
| `Gold` | 8 |
| `WoodPlank` | 9 |
| `WoodLog` | 10 |
| `Gravel` | 11 |
| `CinderBlock` | 12 |
| `MossyStone` | 13 |
| `Cement` | 14 |
| `RedPlastic` | 15 |
| `BluePlastic` | 16 |
| `Water` | 17 |

### CellOrientation

- Item count: 4

| Item | Value |
| --- | ---: |
| `NegZ` | 0 |
| `X` | 1 |
| `Z` | 2 |
| `NegX` | 3 |

### CenterDialogType

- Item count: 4

| Item | Value |
| --- | ---: |
| `UnsolicitedDialog` | 1 |
| `PlayerInitiatedDialog` | 2 |
| `ModalDialog` | 3 |
| `QuitDialog` | 4 |

### ChatCallbackType

- Item count: 4

| Item | Value |
| --- | ---: |
| `OnCreatingChatWindow` | 1 |
| `OnClientSendingMessage` | 2 |
| `OnClientFormattingMessage` | 3 |
| `OnServerReceivingMessage` | 17 |

### ChatColor

- Item count: 4

| Item | Value |
| --- | ---: |
| `Blue` | 0 |
| `Green` | 1 |
| `Red` | 2 |
| `White` | 3 |

### ChatMode

- Item count: 2

| Item | Value |
| --- | ---: |
| `Menu` | 0 |
| `TextAndMenu` | 1 |

### ChatPrivacyMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `AllUsers` | 0 |
| `NoOne` | 1 |
| `Friends` | 2 |

### ChatStyle

- Item count: 3

| Item | Value |
| --- | ---: |
| `Classic` | 0 |
| `Bubble` | 1 |
| `ClassicAndBubble` | 2 |

### ChatVersion

- Item count: 2

| Item | Value |
| --- | ---: |
| `LegacyChatService` | 0 |
| `TextChatService` | 1 |

### ClientAnimatorThrottlingMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Disabled` | 1 |
| `Enabled` | 2 |

### CollisionFidelity

- Item count: 5

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Hull` | 1 |
| `Box` | 2 |
| `PreciseConvexDecomposition` | 3 |
| `DynamicPreciseConvexDecomposition` | 4 |

### CommandPermission

- Item count: 2

| Item | Value |
| --- | ---: |
| `Plugin` | 0 |
| `LocalUser` | 1 |

### CompileTarget

- Item count: 4

| Item | Value |
| --- | ---: |
| `Client` | 0 |
| `CoreScript` | 1 |
| `Studio` | 2 |
| `CoreScriptRaw` | 3 |

### CompletionItemKind

- Item count: 25

| Item | Value |
| --- | ---: |
| `Text` | 1 |
| `Method` | 2 |
| `Function` | 3 |
| `Constructor` | 4 |
| `Field` | 5 |
| `Variable` | 6 |
| `Class` | 7 |
| `Interface` | 8 |
| `Module` | 9 |
| `Property` | 10 |
| `Unit` | 11 |
| `Value` | 12 |
| `Enum` | 13 |
| `Keyword` | 14 |
| `Snippet` | 15 |
| `Color` | 16 |
| `File` | 17 |
| `Reference` | 18 |
| `Folder` | 19 |
| `EnumMember` | 20 |
| `Constant` | 21 |
| `Struct` | 22 |
| `Event` | 23 |
| `Operator` | 24 |
| `TypeParameter` | 25 |

### CompletionItemTag

- Item count: 9

| Item | Value |
| --- | ---: |
| `Deprecated` | 1 |
| `IncorrectIndexType` | 2 |
| `PluginPermissions` | 3 |
| `CommandLinePermissions` | 4 |
| `RobloxPermissions` | 5 |
| `AddParens` | 6 |
| `PutCursorInParens` | 7 |
| `TypeCorrect` | 8 |
| `ClientServerBoundaryViolation` | 9 |

### CompletionTriggerKind

- Item count: 3

| Item | Value |
| --- | ---: |
| `Invoked` | 1 |
| `TriggerCharacter` | 2 |
| `TriggerForIncompleteCompletions` | 3 |

### ComputerCameraMovementMode

- Item count: 5

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Classic` | 1 |
| `Follow` | 2 |
| `Orbital` | 3 |
| `CameraToggle` | 4 |

### ComputerMovementMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `KeyboardMouse` | 1 |
| `ClickToMove` | 2 |

### ConnectionError

- Item count: 63

| Item | Value |
| --- | ---: |
| `OK` | 0 |
| `Unknown` | 1 |
| `DisconnectErrors` | 256 |
| `DisconnectBadhash` | 257 |
| `DisconnectSecurityKeyMismatch` | 258 |
| `DisconnectProtocolMismatch` | 259 |
| `DisconnectReceivePacketError` | 260 |
| `DisconnectReceivePacketStreamError` | 261 |
| `DisconnectSendPacketError` | 262 |
| `DisconnectIllegalTeleport` | 263 |
| `DisconnectDuplicatePlayer` | 264 |
| `DisconnectDuplicateTicket` | 265 |
| `DisconnectTimeout` | 266 |
| `DisconnectLuaKick` | 267 |
| `DisconnectOnRemoteSysStats` | 268 |
| `DisconnectHashTimeout` | 269 |
| `DisconnectCloudEditKick` | 270 |
| `DisconnectPlayerless` | 271 |
| `DisconnectNewSecurityKeyMismatch` | 272 |
| `DisconnectEvicted` | 273 |
| `DisconnectDevMaintenance` | 274 |
| `DisconnectRobloxMaintenance` | 275 |
| `DisconnectRejoin` | 276 |
| `DisconnectConnectionLost` | 277 |
| `DisconnectIdle` | 278 |
| `DisconnectRaknetErrors` | 279 |
| `DisconnectWrongVersion` | 280 |
| `DisconnectBySecurityPolicy` | 281 |
| `DisconnectBlockedIP` | 282 |
| `DisconnectClientFailure` | 284 |
| `DisconnectClientRequest` | 285 |
| `DisconnectPrivateServerKickout` | 286 |
| `DisconnectModeratedGame` | 287 |
| `ReplicatorTimeout` | 290 |
| `PlayerRemoved` | 291 |
| `DisconnectOutOfMemoryKeepPlayingLeave` | 292 |
| `DisconnectRomarkEndOfTest` | 293 |
| `DisconnectCollaboratorPermissionRevoked` | 294 |
| `DisconnectCollaboratorUnderage` | 295 |
| `PlacelaunchErrors` | 512 |
| `PlacelaunchDisabled` | 515 |
| `PlacelaunchError` | 516 |
| `PlacelaunchGameEnded` | 517 |
| `PlacelaunchGameFull` | 518 |
| `PlacelaunchUserLeft` | 522 |
| `PlacelaunchRestricted` | 523 |
| `PlacelaunchUnauthorized` | 524 |
| `PlacelaunchFlooded` | 525 |
| `PlacelaunchHashExpired` | 526 |
| `PlacelaunchHashException` | 527 |
| `PlacelaunchPartyCannotFit` | 528 |
| `PlacelaunchHttpError` | 529 |
| `PlacelaunchUserPrivacyUnauthorized` | 533 |
| `PlacelaunchCustomMessage` | 610 |
| `PlacelaunchOtherError` | 611 |
| `TeleportErrors` | 768 |
| `TeleportFailure` | 769 |
| `TeleportGameNotFound` | 770 |
| `TeleportGameEnded` | 771 |
| `TeleportGameFull` | 772 |
| `TeleportUnauthorized` | 773 |
| `TeleportFlooded` | 774 |
| `TeleportIsTeleporting` | 775 |

### ConnectionState

- Item count: 2

| Item | Value |
| --- | ---: |
| `Connected` | 0 |
| `Disconnected` | 1 |

### ContextActionPriority

- Item count: 3

| Item | Value |
| --- | ---: |
| `Low` | 1000 |
| `Medium` | 2000 |
| `High` | 3000 |

### ContextActionResult

- Item count: 2

| Item | Value |
| --- | ---: |
| `Sink` | 0 |
| `Pass` | 1 |

### ControlMode

- Item count: 2

| Item | Value |
| --- | ---: |
| `Classic` | 0 |
| `MouseLockSwitch` | 1 |

### CoreGuiType

- Item count: 7

| Item | Value |
| --- | ---: |
| `PlayerList` | 0 |
| `Health` | 1 |
| `Backpack` | 2 |
| `Chat` | 3 |
| `All` | 4 |
| `EmotesMenu` | 5 |
| `SelfView` | 6 |

### CreateOutfitFailure

- Item count: 3

| Item | Value |
| --- | ---: |
| `InvalidName` | 1 |
| `OutfitLimitReached` | 2 |
| `Other` | 3 |

### CreatorType

- Item count: 2

| Item | Value |
| --- | ---: |
| `User` | 0 |
| `Group` | 1 |

### CreatorTypeFilter

- Item count: 3

| Item | Value |
| --- | ---: |
| `User` | 0 |
| `Group` | 1 |
| `All` | 2 |

### CurrencyType

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Robux` | 1 |
| `Tix` | 2 |

### CustomCameraMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Classic` | 1 |
| `Follow` | 2 |

### DataStoreRequestType

- Item count: 6

| Item | Value |
| --- | ---: |
| `GetAsync` | 0 |
| `SetIncrementAsync` | 1 |
| `UpdateAsync` | 2 |
| `GetSortedAsync` | 3 |
| `SetIncrementSortedAsync` | 4 |
| `OnUpdate` | 5 |

### DeathStyle

- Item count: 4

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `ClassicBreakApart` | 1 |
| `NonGraphic` | 2 |
| `Scriptable` | 3 |

### DebuggerEndReason

- Item count: 8

| Item | Value |
| --- | ---: |
| `ClientRequest` | 0 |
| `Timeout` | 1 |
| `InvalidHost` | 2 |
| `Disconnected` | 3 |
| `ServerShutdown` | 4 |
| `ServerProtocolMismatch` | 5 |
| `ConfigurationFailed` | 6 |
| `RpcError` | 7 |

### DebuggerExceptionBreakMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `Never` | 0 |
| `Always` | 1 |
| `Unhandled` | 2 |

### DebuggerFrameType

- Item count: 2

| Item | Value |
| --- | ---: |
| `C` | 0 |
| `Lua` | 1 |

### DebuggerPauseReason

- Item count: 6

| Item | Value |
| --- | ---: |
| `Unknown` | 0 |
| `Requested` | 1 |
| `Breakpoint` | 2 |
| `Exception` | 3 |
| `SingleStep` | 4 |
| `Entrypoint` | 5 |

### DebuggerStatus

- Item count: 9

| Item | Value |
| --- | ---: |
| `Success` | 0 |
| `Timeout` | 1 |
| `ConnectionLost` | 2 |
| `InvalidResponse` | 3 |
| `InternalError` | 4 |
| `InvalidState` | 5 |
| `RpcError` | 6 |
| `InvalidArgument` | 7 |
| `ConnectionClosed` | 8 |

### DevCameraOcclusionMode

- Item count: 2

| Item | Value |
| --- | ---: |
| `Zoom` | 0 |
| `Invisicam` | 1 |

### DevComputerCameraMovementMode

- Item count: 5

| Item | Value |
| --- | ---: |
| `UserChoice` | 0 |
| `Classic` | 1 |
| `Follow` | 2 |
| `Orbital` | 3 |
| `CameraToggle` | 4 |

### DevComputerMovementMode

- Item count: 4

| Item | Value |
| --- | ---: |
| `UserChoice` | 0 |
| `KeyboardMouse` | 1 |
| `ClickToMove` | 2 |
| `Scriptable` | 3 |

### DeveloperMemoryTag

- Item count: 23

| Item | Value |
| --- | ---: |
| `Internal` | 0 |
| `HttpCache` | 1 |
| `Instances` | 2 |
| `Signals` | 3 |
| `LuaHeap` | 4 |
| `Script` | 5 |
| `PhysicsCollision` | 6 |
| `PhysicsParts` | 7 |
| `GraphicsSolidModels` | 8 |
| `GraphicsMeshParts` | 10 |
| `GraphicsParticles` | 11 |
| `GraphicsParts` | 12 |
| `GraphicsSpatialHash` | 13 |
| `GraphicsTerrain` | 14 |
| `GraphicsTexture` | 15 |
| `GraphicsTextureCharacter` | 16 |
| `Sounds` | 17 |
| `StreamingSounds` | 18 |
| `TerrainVoxels` | 19 |
| `Gui` | 21 |
| `Animation` | 22 |
| `Navigation` | 23 |
| `GeometryCSG` | 24 |

### DeviceType

- Item count: 4

| Item | Value |
| --- | ---: |
| `Unknown` | 0 |
| `Desktop` | 1 |
| `Tablet` | 2 |
| `Phone` | 3 |

### DevTouchCameraMovementMode

- Item count: 4

| Item | Value |
| --- | ---: |
| `UserChoice` | 0 |
| `Classic` | 1 |
| `Follow` | 2 |
| `Orbital` | 3 |

### DevTouchMovementMode

- Item count: 7

| Item | Value |
| --- | ---: |
| `UserChoice` | 0 |
| `Thumbstick` | 1 |
| `DPad` | 2 |
| `Thumbpad` | 3 |
| `ClickToMove` | 4 |
| `Scriptable` | 5 |
| `DynamicThumbstick` | 6 |

### DialogBehaviorType

- Item count: 2

| Item | Value |
| --- | ---: |
| `SinglePlayer` | 0 |
| `MultiplePlayers` | 1 |

### DialogPurpose

- Item count: 3

| Item | Value |
| --- | ---: |
| `Quest` | 0 |
| `Help` | 1 |
| `Shop` | 2 |

### DialogTone

- Item count: 3

| Item | Value |
| --- | ---: |
| `Neutral` | 0 |
| `Friendly` | 1 |
| `Enemy` | 2 |

### DominantAxis

- Item count: 2

| Item | Value |
| --- | ---: |
| `Width` | 0 |
| `Height` | 1 |

### DraftStatusCode

- Item count: 4

| Item | Value |
| --- | ---: |
| `OK` | 0 |
| `DraftOutdated` | 1 |
| `ScriptRemoved` | 2 |
| `DraftCommitted` | 3 |

### DragDetectorDragStyle

- Item count: 9

| Item | Value |
| --- | ---: |
| `TranslateLine` | 0 |
| `TranslatePlane` | 1 |
| `TranslatePlaneOrLine` | 2 |
| `TranslateLineOrPlane` | 3 |
| `TranslateViewPlane` | 4 |
| `RotateAxis` | 5 |
| `RotateTrackball` | 6 |
| `Scriptable` | 7 |
| `BestForDevice` | 8 |

### DragDetectorResponseStyle

- Item count: 3

| Item | Value |
| --- | ---: |
| `Geometric` | 0 |
| `Physical` | 1 |
| `Custom` | 2 |

### DraggerCoordinateSpace

- Item count: 2

| Item | Value |
| --- | ---: |
| `Object` | 0 |
| `World` | 1 |

### DraggerMovementMode

- Item count: 2

| Item | Value |
| --- | ---: |
| `Geometric` | 0 |
| `Physical` | 1 |

### EasingDirection

- Item count: 3

| Item | Value |
| --- | ---: |
| `In` | 0 |
| `Out` | 1 |
| `InOut` | 2 |

### EasingStyle

- Item count: 11

| Item | Value |
| --- | ---: |
| `Linear` | 0 |
| `Sine` | 1 |
| `Back` | 2 |
| `Quad` | 3 |
| `Quart` | 4 |
| `Quint` | 5 |
| `Bounce` | 6 |
| `Elastic` | 7 |
| `Exponential` | 8 |
| `Circular` | 9 |
| `Cubic` | 10 |

### ElasticBehavior

- Item count: 3

| Item | Value |
| --- | ---: |
| `WhenScrollable` | 0 |
| `Always` | 1 |
| `Never` | 2 |

### EnviromentalPhysicsThrottle

- Item count: 7

| Item | Value |
| --- | ---: |
| `DefaultAuto` | 0 |
| `Disabled` | 1 |
| `Always` | 2 |
| `Skip2` | 3 |
| `Skip4` | 4 |
| `Skip8` | 5 |
| `Skip16` | 6 |

### ExperienceAuthScope

- Item count: 2

| Item | Value |
| --- | ---: |
| `DefaultScope` | 0 |
| `CreatorAssetsCreate` | 1 |

### ExplosionType

- Item count: 2

| Item | Value |
| --- | ---: |
| `NoCraters` | 0 |
| `Craters` | 1 |

### FacialAnimationStreamingState

- Item count: 5

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `Audio` | 1 |
| `Video` | 2 |
| `Place` | 4 |
| `Server` | 8 |

### FieldOfViewMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `Vertical` | 0 |
| `Diagonal` | 1 |
| `MaxAxis` | 2 |

### FillDirection

- Item count: 2

| Item | Value |
| --- | ---: |
| `Horizontal` | 0 |
| `Vertical` | 1 |

### FilterResult

- Item count: 2

| Item | Value |
| --- | ---: |
| `Accepted` | 0 |
| `Rejected` | 1 |

### FinishRecordingOperation

- Item count: 3

| Item | Value |
| --- | ---: |
| `Cancel` | 0 |
| `Commit` | 1 |
| `Append` | 2 |

### FluidForces

- Item count: 2

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Experimental` | 1 |

### Font

- Item count: 47

| Item | Value |
| --- | ---: |
| `Legacy` | 0 |
| `Arial` | 1 |
| `ArialBold` | 2 |
| `SourceSans` | 3 |
| `SourceSansBold` | 4 |
| `SourceSansLight` | 5 |
| `SourceSansItalic` | 6 |
| `Bodoni` | 7 |
| `Garamond` | 8 |
| `Cartoon` | 9 |
| `Code` | 10 |
| `Highway` | 11 |
| `SciFi` | 12 |
| `Arcade` | 13 |
| `Fantasy` | 14 |
| `Antique` | 15 |
| `SourceSansSemibold` | 16 |
| `Gotham` | 17 |
| `GothamMedium` | 18 |
| `GothamBold` | 19 |
| `GothamBlack` | 20 |
| `AmaticSC` | 21 |
| `Bangers` | 22 |
| `Creepster` | 23 |
| `DenkOne` | 24 |
| `Fondamento` | 25 |
| `FredokaOne` | 26 |
| `GrenzeGotisch` | 27 |
| `IndieFlower` | 28 |
| `JosefinSans` | 29 |
| `Jura` | 30 |
| `Kalam` | 31 |
| `LuckiestGuy` | 32 |
| `Merriweather` | 33 |
| `Michroma` | 34 |
| `Nunito` | 35 |
| `Oswald` | 36 |
| `PatrickHand` | 37 |
| `PermanentMarker` | 38 |
| `Roboto` | 39 |
| `RobotoCondensed` | 40 |
| `RobotoMono` | 41 |
| `Sarpanch` | 42 |
| `SpecialElite` | 43 |
| `TitilliumWeb` | 44 |
| `Ubuntu` | 45 |
| `Unknown` | 100 |

### FontSize

- Item count: 15

| Item | Value |
| --- | ---: |
| `Size8` | 0 |
| `Size9` | 1 |
| `Size10` | 2 |
| `Size11` | 3 |
| `Size12` | 4 |
| `Size14` | 5 |
| `Size18` | 6 |
| `Size24` | 7 |
| `Size36` | 8 |
| `Size48` | 9 |
| `Size28` | 10 |
| `Size32` | 11 |
| `Size42` | 12 |
| `Size60` | 13 |
| `Size96` | 14 |

### FontStyle

- Item count: 2

| Item | Value |
| --- | ---: |
| `Normal` | 0 |
| `Italic` | 1 |

### FontWeight

- Item count: 9

| Item | Value |
| --- | ---: |
| `Thin` | 100 |
| `ExtraLight` | 200 |
| `Light` | 300 |
| `Regular` | 400 |
| `Medium` | 500 |
| `SemiBold` | 600 |
| `Bold` | 700 |
| `ExtraBold` | 800 |
| `Heavy` | 900 |

### ForceLimitMode

- Item count: 2

| Item | Value |
| --- | ---: |
| `Magnitude` | 0 |
| `PerAxis` | 1 |

### FormFactor

- Item count: 4

| Item | Value |
| --- | ---: |
| `Symmetric` | 0 |
| `Brick` | 1 |
| `Plate` | 2 |
| `Custom` | 3 |

### FramerateManagerMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `Automatic` | 0 |
| `On` | 1 |
| `Off` | 2 |

### FrameStyle

- Item count: 7

| Item | Value |
| --- | ---: |
| `Custom` | 0 |
| `ChatBlue` | 1 |
| `RobloxSquare` | 2 |
| `RobloxRound` | 3 |
| `ChatGreen` | 4 |
| `ChatRed` | 5 |
| `DropShadow` | 6 |

### FriendRequestEvent

- Item count: 4

| Item | Value |
| --- | ---: |
| `Issue` | 0 |
| `Revoke` | 1 |
| `Accept` | 2 |
| `Deny` | 3 |

### FriendStatus

- Item count: 5

| Item | Value |
| --- | ---: |
| `Unknown` | 0 |
| `NotFriend` | 1 |
| `Friend` | 2 |
| `FriendRequestSent` | 3 |
| `FriendRequestReceived` | 4 |

### FunctionalTestResult

- Item count: 3

| Item | Value |
| --- | ---: |
| `Passed` | 0 |
| `Warning` | 1 |
| `Error` | 2 |

### GameAvatarType

- Item count: 3

| Item | Value |
| --- | ---: |
| `R6` | 0 |
| `R15` | 1 |
| `PlayerChoice` | 2 |

### GearGenreSetting

- Item count: 2

| Item | Value |
| --- | ---: |
| `AllGenres` | 0 |
| `MatchingGenreOnly` | 1 |

### GearType

- Item count: 9

| Item | Value |
| --- | ---: |
| `MeleeWeapons` | 0 |
| `RangedWeapons` | 1 |
| `Explosives` | 2 |
| `PowerUps` | 3 |
| `NavigationEnhancers` | 4 |
| `MusicalInstruments` | 5 |
| `SocialItems` | 6 |
| `BuildingTools` | 7 |
| `Transport` | 8 |

### Genre

- Item count: 14

| Item | Value |
| --- | ---: |
| `All` | 0 |
| `TownAndCity` | 1 |
| `Fantasy` | 2 |
| `SciFi` | 3 |
| `Ninja` | 4 |
| `Scary` | 5 |
| `Pirate` | 6 |
| `Adventure` | 7 |
| `Sports` | 8 |
| `Funny` | 9 |
| `WildWest` | 10 |
| `War` | 11 |
| `SkatePark` | 12 |
| `Tutorial` | 13 |

### GraphicsMode

- Item count: 6

| Item | Value |
| --- | ---: |
| `Automatic` | 1 |
| `Direct3D11` | 2 |
| `OpenGL` | 4 |
| `Metal` | 5 |
| `Vulkan` | 6 |
| `NoGraphics` | 9 |

### GuiState

- Item count: 3

| Item | Value |
| --- | ---: |
| `Idle` | 0 |
| `Hover` | 1 |
| `Press` | 2 |

### GuiType

- Item count: 4

| Item | Value |
| --- | ---: |
| `Core` | 0 |
| `Custom` | 1 |
| `PlayerNameplates` | 2 |
| `CustomBillboards` | 3 |

### HandlesStyle

- Item count: 2

| Item | Value |
| --- | ---: |
| `Resize` | 0 |
| `Movement` | 1 |

### HighlightDepthMode

- Item count: 2

| Item | Value |
| --- | ---: |
| `AlwaysOnTop` | 0 |
| `Occluded` | 1 |

### HorizontalAlignment

- Item count: 3

| Item | Value |
| --- | ---: |
| `Center` | 0 |
| `Left` | 1 |
| `Right` | 2 |

### HoverAnimateSpeed

- Item count: 5

| Item | Value |
| --- | ---: |
| `VerySlow` | 0 |
| `Slow` | 1 |
| `Medium` | 2 |
| `Fast` | 3 |
| `VeryFast` | 4 |

### HttpCachePolicy

- Item count: 5

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `Full` | 1 |
| `DataOnly` | 2 |
| `Default` | 3 |
| `InternalRedirectRefresh` | 4 |

### HttpContentType

- Item count: 5

| Item | Value |
| --- | ---: |
| `ApplicationJson` | 0 |
| `ApplicationXml` | 1 |
| `ApplicationUrlEncoded` | 2 |
| `TextPlain` | 3 |
| `TextXml` | 4 |

### HttpError

- Item count: 13

| Item | Value |
| --- | ---: |
| `OK` | 0 |
| `InvalidUrl` | 1 |
| `DnsResolve` | 2 |
| `ConnectFail` | 3 |
| `OutOfMemory` | 4 |
| `TimedOut` | 5 |
| `TooManyRedirects` | 6 |
| `InvalidRedirect` | 7 |
| `NetFail` | 8 |
| `Aborted` | 9 |
| `SslConnectFail` | 10 |
| `SslVerificationFail` | 11 |
| `Unknown` | 12 |

### HttpRequestType

- Item count: 7

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `MarketplaceService` | 2 |
| `Players` | 7 |
| `Chat` | 15 |
| `Avatar` | 16 |
| `Analytics` | 23 |
| `Localization` | 25 |

### HumanoidCollisionType

- Item count: 2

| Item | Value |
| --- | ---: |
| `OuterBox` | 0 |
| `InnerBox` | 1 |

### HumanoidDisplayDistanceType

- Item count: 3

| Item | Value |
| --- | ---: |
| `Viewer` | 0 |
| `Subject` | 1 |
| `None` | 2 |

### HumanoidHealthDisplayType

- Item count: 3

| Item | Value |
| --- | ---: |
| `DisplayWhenDamaged` | 0 |
| `AlwaysOn` | 1 |
| `AlwaysOff` | 2 |

### HumanoidOnlySetCollisionsOnStateChange

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Disabled` | 1 |
| `Enabled` | 2 |

### HumanoidRigType

- Item count: 2

| Item | Value |
| --- | ---: |
| `R6` | 0 |
| `R15` | 1 |

### HumanoidStateMachineMode

- Item count: 4

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Legacy` | 1 |
| `NoStateMachine` | 2 |
| `LuaStateMachine` | 3 |

### HumanoidStateType

- Item count: 17

| Item | Value |
| --- | ---: |
| `FallingDown` | 0 |
| `Ragdoll` | 1 |
| `GettingUp` | 2 |
| `Jumping` | 3 |
| `Swimming` | 4 |
| `Freefall` | 5 |
| `Flying` | 6 |
| `Landed` | 7 |
| `Running` | 8 |
| `RunningNoPhysics` | 10 |
| `StrafingNoPhysics` | 11 |
| `Climbing` | 12 |
| `Seated` | 13 |
| `PlatformStanding` | 14 |
| `Dead` | 15 |
| `Physics` | 16 |
| `None` | 18 |

### IKCollisionsMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `NoCollisions` | 0 |
| `OtherMechanismsAnchored` | 1 |
| `IncludeContactedMechanisms` | 2 |

### IKControlConstraintSupport

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Disabled` | 1 |
| `Enabled` | 2 |

### IKControlType

- Item count: 4

| Item | Value |
| --- | ---: |
| `Transform` | 0 |
| `Position` | 1 |
| `Rotation` | 2 |
| `LookAt` | 3 |

### InfoType

- Item count: 5

| Item | Value |
| --- | ---: |
| `Asset` | 0 |
| `Product` | 1 |
| `GamePass` | 2 |
| `Subscription` | 3 |
| `Bundle` | 4 |

### InitialDockState

- Item count: 5

| Item | Value |
| --- | ---: |
| `Top` | 0 |
| `Bottom` | 1 |
| `Left` | 2 |
| `Right` | 3 |
| `Float` | 4 |

### InOut

- Item count: 3

| Item | Value |
| --- | ---: |
| `Edge` | 0 |
| `Inset` | 1 |
| `Center` | 2 |

### InputType

- Item count: 3

| Item | Value |
| --- | ---: |
| `NoInput` | 0 |
| `Constant` | 12 |
| `Sin` | 13 |

### InterpolationThrottlingMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Disabled` | 1 |
| `Enabled` | 2 |

### IXPLoadingStatus

- Item count: 7

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `Pending` | 1 |
| `Initialized` | 2 |
| `ErrorInvalidUser` | 3 |
| `ErrorConnection` | 4 |
| `ErrorJsonParse` | 5 |
| `ErrorTimedOut` | 6 |

### JointCreationMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `All` | 0 |
| `Surface` | 1 |
| `None` | 2 |

### KeyCode

- Item count: 254

| Item | Value |
| --- | ---: |
| `Unknown` | 0 |
| `Backspace` | 8 |
| `Tab` | 9 |
| `Clear` | 12 |
| `Return` | 13 |
| `Pause` | 19 |
| `Escape` | 27 |
| `Space` | 32 |
| `QuotedDouble` | 34 |
| `Hash` | 35 |
| `Dollar` | 36 |
| `Percent` | 37 |
| `Ampersand` | 38 |
| `Quote` | 39 |
| `LeftParenthesis` | 40 |
| `RightParenthesis` | 41 |
| `Asterisk` | 42 |
| `Plus` | 43 |
| `Comma` | 44 |
| `Minus` | 45 |
| `Period` | 46 |
| `Slash` | 47 |
| `Zero` | 48 |
| `One` | 49 |
| `Two` | 50 |
| `Three` | 51 |
| `Four` | 52 |
| `Five` | 53 |
| `Six` | 54 |
| `Seven` | 55 |
| `Eight` | 56 |
| `Nine` | 57 |
| `Colon` | 58 |
| `Semicolon` | 59 |
| `LessThan` | 60 |
| `Equals` | 61 |
| `GreaterThan` | 62 |
| `Question` | 63 |
| `At` | 64 |
| `LeftBracket` | 91 |
| `BackSlash` | 92 |
| `RightBracket` | 93 |
| `Caret` | 94 |
| `Underscore` | 95 |
| `Backquote` | 96 |
| `A` | 97 |
| `B` | 98 |
| `C` | 99 |
| `D` | 100 |
| `E` | 101 |
| `F` | 102 |
| `G` | 103 |
| `H` | 104 |
| `I` | 105 |
| `J` | 106 |
| `K` | 107 |
| `L` | 108 |
| `M` | 109 |
| `N` | 110 |
| `O` | 111 |
| `P` | 112 |
| `Q` | 113 |
| `R` | 114 |
| `S` | 115 |
| `T` | 116 |
| `U` | 117 |
| `V` | 118 |
| `W` | 119 |
| `X` | 120 |
| `Y` | 121 |
| `Z` | 122 |
| `LeftCurly` | 123 |
| `Pipe` | 124 |
| `RightCurly` | 125 |
| `Tilde` | 126 |
| `Delete` | 127 |
| `World0` | 160 |
| `World1` | 161 |
| `World2` | 162 |
| `World3` | 163 |
| `World4` | 164 |
| `World5` | 165 |
| `World6` | 166 |
| `World7` | 167 |
| `World8` | 168 |
| `World9` | 169 |
| `World10` | 170 |
| `World11` | 171 |
| `World12` | 172 |
| `World13` | 173 |
| `World14` | 174 |
| `World15` | 175 |
| `World16` | 176 |
| `World17` | 177 |
| `World18` | 178 |
| `World19` | 179 |
| `World20` | 180 |
| `World21` | 181 |
| `World22` | 182 |
| `World23` | 183 |
| `World24` | 184 |
| `World25` | 185 |
| `World26` | 186 |
| `World27` | 187 |
| `World28` | 188 |
| `World29` | 189 |
| `World30` | 190 |
| `World31` | 191 |
| `World32` | 192 |
| `World33` | 193 |
| `World34` | 194 |
| `World35` | 195 |
| `World36` | 196 |
| `World37` | 197 |
| `World38` | 198 |
| `World39` | 199 |
| `World40` | 200 |
| `World41` | 201 |
| `World42` | 202 |
| `World43` | 203 |
| `World44` | 204 |
| `World45` | 205 |
| `World46` | 206 |
| `World47` | 207 |
| `World48` | 208 |
| `World49` | 209 |
| `World50` | 210 |
| `World51` | 211 |
| `World52` | 212 |
| `World53` | 213 |
| `World54` | 214 |
| `World55` | 215 |
| `World56` | 216 |
| `World57` | 217 |
| `World58` | 218 |
| `World59` | 219 |
| `World60` | 220 |
| `World61` | 221 |
| `World62` | 222 |
| `World63` | 223 |
| `World64` | 224 |
| `World65` | 225 |
| `World66` | 226 |
| `World67` | 227 |
| `World68` | 228 |
| `World69` | 229 |
| `World70` | 230 |
| `World71` | 231 |
| `World72` | 232 |
| `World73` | 233 |
| `World74` | 234 |
| `World75` | 235 |
| `World76` | 236 |
| `World77` | 237 |
| `World78` | 238 |
| `World79` | 239 |
| `World80` | 240 |
| `World81` | 241 |
| `World82` | 242 |
| `World83` | 243 |
| `World84` | 244 |
| `World85` | 245 |
| `World86` | 246 |
| `World87` | 247 |
| `World88` | 248 |
| `World89` | 249 |
| `World90` | 250 |
| `World91` | 251 |
| `World92` | 252 |
| `World93` | 253 |
| `World94` | 254 |
| `World95` | 255 |
| `KeypadZero` | 256 |
| `KeypadOne` | 257 |
| `KeypadTwo` | 258 |
| `KeypadThree` | 259 |
| `KeypadFour` | 260 |
| `KeypadFive` | 261 |
| `KeypadSix` | 262 |
| `KeypadSeven` | 263 |
| `KeypadEight` | 264 |
| `KeypadNine` | 265 |
| `KeypadPeriod` | 266 |
| `KeypadDivide` | 267 |
| `KeypadMultiply` | 268 |
| `KeypadMinus` | 269 |
| `KeypadPlus` | 270 |
| `KeypadEnter` | 271 |
| `KeypadEquals` | 272 |
| `Up` | 273 |
| `Down` | 274 |
| `Right` | 275 |
| `Left` | 276 |
| `Insert` | 277 |
| `Home` | 278 |
| `End` | 279 |
| `PageUp` | 280 |
| `PageDown` | 281 |
| `F1` | 282 |
| `F2` | 283 |
| `F3` | 284 |
| `F4` | 285 |
| `F5` | 286 |
| `F6` | 287 |
| `F7` | 288 |
| `F8` | 289 |
| `F9` | 290 |
| `F10` | 291 |
| `F11` | 292 |
| `F12` | 293 |
| `F13` | 294 |
| `F14` | 295 |
| `F15` | 296 |
| `NumLock` | 300 |
| `CapsLock` | 301 |
| `ScrollLock` | 302 |
| `RightShift` | 303 |
| `LeftShift` | 304 |
| `RightControl` | 305 |
| `LeftControl` | 306 |
| `RightAlt` | 307 |
| `LeftAlt` | 308 |
| `RightMeta` | 309 |
| `LeftMeta` | 310 |
| `LeftSuper` | 311 |
| `RightSuper` | 312 |
| `Mode` | 313 |
| `Compose` | 314 |
| `Help` | 315 |
| `Print` | 316 |
| `SysReq` | 317 |
| `Break` | 318 |
| `Menu` | 319 |
| `Power` | 320 |
| `Euro` | 321 |
| `Undo` | 322 |
| `ButtonX` | 1000 |
| `ButtonY` | 1001 |
| `ButtonA` | 1002 |
| `ButtonB` | 1003 |
| `ButtonR1` | 1004 |
| `ButtonL1` | 1005 |
| `ButtonR2` | 1006 |
| `ButtonL2` | 1007 |
| `ButtonR3` | 1008 |
| `ButtonL3` | 1009 |
| `ButtonStart` | 1010 |
| `ButtonSelect` | 1011 |
| `DPadLeft` | 1012 |
| `DPadRight` | 1013 |
| `DPadUp` | 1014 |
| `DPadDown` | 1015 |
| `Thumbstick1` | 1016 |
| `Thumbstick2` | 1017 |

### KeyInterpolationMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `Constant` | 0 |
| `Linear` | 1 |
| `Cubic` | 2 |

### KeywordFilterType

- Item count: 2

| Item | Value |
| --- | ---: |
| `Include` | 0 |
| `Exclude` | 1 |

### Language

- Item count: 1

| Item | Value |
| --- | ---: |
| `Default` | 0 |

### LeftRight

- Item count: 3

| Item | Value |
| --- | ---: |
| `Left` | 0 |
| `Center` | 1 |
| `Right` | 2 |

### Limb

- Item count: 7

| Item | Value |
| --- | ---: |
| `Head` | 0 |
| `Torso` | 1 |
| `LeftArm` | 2 |
| `RightArm` | 3 |
| `LeftLeg` | 4 |
| `RightLeg` | 5 |
| `Unknown` | 6 |

### LineJoinMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `Round` | 0 |
| `Bevel` | 1 |
| `Miter` | 2 |

### ListDisplayMode

- Item count: 2

| Item | Value |
| --- | ---: |
| `Horizontal` | 0 |
| `Vertical` | 1 |

### ListenerType

- Item count: 4

| Item | Value |
| --- | ---: |
| `Camera` | 0 |
| `CFrame` | 1 |
| `ObjectPosition` | 2 |
| `ObjectCFrame` | 3 |

### LoadCharacterLayeredClothing

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Disabled` | 1 |
| `Enabled` | 2 |

### LoadDynamicHeads

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Disabled` | 1 |
| `Enabled` | 2 |

### MarkupKind

- Item count: 2

| Item | Value |
| --- | ---: |
| `PlainText` | 0 |
| `Markdown` | 1 |

### Material

- Item count: 45

| Item | Value |
| --- | ---: |
| `Plastic` | 256 |
| `SmoothPlastic` | 272 |
| `Neon` | 288 |
| `Wood` | 512 |
| `WoodPlanks` | 528 |
| `Marble` | 784 |
| `Basalt` | 788 |
| `Slate` | 800 |
| `CrackedLava` | 804 |
| `Concrete` | 816 |
| `Limestone` | 820 |
| `Granite` | 832 |
| `Pavement` | 836 |
| `Brick` | 848 |
| `Pebble` | 864 |
| `Cobblestone` | 880 |
| `Rock` | 896 |
| `Sandstone` | 912 |
| `CorrodedMetal` | 1040 |
| `DiamondPlate` | 1056 |
| `Foil` | 1072 |
| `Metal` | 1088 |
| `Grass` | 1280 |
| `LeafyGrass` | 1284 |
| `Sand` | 1296 |
| `Fabric` | 1312 |
| `Snow` | 1328 |
| `Mud` | 1344 |
| `Ground` | 1360 |
| `Asphalt` | 1376 |
| `Salt` | 1392 |
| `Ice` | 1536 |
| `Glacier` | 1552 |
| `Glass` | 1568 |
| `ForceField` | 1584 |
| `Air` | 1792 |
| `Water` | 2048 |
| `Cardboard` | 2304 |
| `Carpet` | 2305 |
| `CeramicTiles` | 2306 |
| `ClayRoofTiles` | 2307 |
| `RoofShingles` | 2308 |
| `Leather` | 2309 |
| `Plaster` | 2310 |
| `Rubber` | 2311 |

### MaterialPattern

- Item count: 2

| Item | Value |
| --- | ---: |
| `Regular` | 0 |
| `Organic` | 1 |

### MembershipType

- Item count: 5

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `BuildersClub` | 1 |
| `TurboBuildersClub` | 2 |
| `OutrageousBuildersClub` | 3 |
| `Premium` | 4 |

### MeshPartDetailLevel

- Item count: 6

| Item | Value |
| --- | ---: |
| `DistanceBased` | 0 |
| `Level00` | 1 |
| `Level01` | 2 |
| `Level02` | 3 |
| `Level03` | 4 |
| `Level04` | 5 |

### MeshPartHeadsAndAccessories

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Disabled` | 1 |
| `Enabled` | 2 |

### MeshScaleUnit

- Item count: 6

| Item | Value |
| --- | ---: |
| `Stud` | 0 |
| `Meter` | 1 |
| `CM` | 2 |
| `MM` | 3 |
| `Foot` | 4 |
| `Inch` | 5 |

### MeshType

- Item count: 12

| Item | Value |
| --- | ---: |
| `Head` | 0 |
| `Torso` | 1 |
| `Wedge` | 2 |
| `Sphere` | 3 |
| `Cylinder` | 4 |
| `FileMesh` | 5 |
| `Brick` | 6 |
| `Prism` | 7 |
| `Pyramid` | 8 |
| `ParallelRamp` | 9 |
| `RightAngleRamp` | 10 |
| `CornerWedge` | 11 |

### MessageType

- Item count: 4

| Item | Value |
| --- | ---: |
| `MessageOutput` | 0 |
| `MessageInfo` | 1 |
| `MessageWarning` | 2 |
| `MessageError` | 3 |

### ModelLevelOfDetail

- Item count: 3

| Item | Value |
| --- | ---: |
| `Automatic` | 0 |
| `StreamingMesh` | 1 |
| `Disabled` | 2 |

### ModelStreamingBehavior

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Legacy` | 1 |
| `Improved` | 2 |

### ModelStreamingMode

- Item count: 5

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Atomic` | 1 |
| `Persistent` | 2 |
| `PersistentPerPlayer` | 3 |
| `Nonatomic` | 4 |

### ModifierKey

- Item count: 4

| Item | Value |
| --- | ---: |
| `Shift` | 0 |
| `Ctrl` | 1 |
| `Alt` | 2 |
| `Meta` | 3 |

### MouseBehavior

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `LockCenter` | 1 |
| `LockCurrentPosition` | 2 |

### MoveState

- Item count: 5

| Item | Value |
| --- | ---: |
| `Stopped` | 0 |
| `Coasting` | 1 |
| `Pushing` | 2 |
| `Stopping` | 3 |
| `AirFree` | 4 |

### MuteState

- Item count: 2

| Item | Value |
| --- | ---: |
| `Unmuted` | 0 |
| `Muted` | 1 |

### NameOcclusion

- Item count: 3

| Item | Value |
| --- | ---: |
| `NoOcclusion` | 0 |
| `EnemyOcclusion` | 1 |
| `OccludeAll` | 2 |

### NetworkOwnership

- Item count: 3

| Item | Value |
| --- | ---: |
| `Automatic` | 0 |
| `Manual` | 1 |
| `OnContact` | 2 |

### NormalId

- Item count: 6

| Item | Value |
| --- | ---: |
| `Right` | 0 |
| `Top` | 1 |
| `Back` | 2 |
| `Left` | 3 |
| `Bottom` | 4 |
| `Front` | 5 |

### OrientationAlignmentMode

- Item count: 2

| Item | Value |
| --- | ---: |
| `OneAttachment` | 0 |
| `TwoAttachment` | 1 |

### OutfitSource

- Item count: 3

| Item | Value |
| --- | ---: |
| `All` | 1 |
| `Created` | 2 |
| `Purchased` | 3 |

### OutfitType

- Item count: 3

| Item | Value |
| --- | ---: |
| `All` | 1 |
| `Avatar` | 2 |
| `DynamicHead` | 3 |

### OutputLayoutMode

- Item count: 2

| Item | Value |
| --- | ---: |
| `Horizontal` | 0 |
| `Vertical` | 1 |

### OverrideMouseIconBehavior

- Item count: 3

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `ForceShow` | 1 |
| `ForceHide` | 2 |

### PackagePermission

- Item count: 6

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `NoAccess` | 1 |
| `Revoked` | 2 |
| `UseView` | 3 |
| `Edit` | 4 |
| `Own` | 5 |

### ParticleEmitterShape

- Item count: 4

| Item | Value |
| --- | ---: |
| `Box` | 0 |
| `Sphere` | 1 |
| `Cylinder` | 2 |
| `Disc` | 3 |

### ParticleEmitterShapeInOut

- Item count: 3

| Item | Value |
| --- | ---: |
| `Outward` | 0 |
| `Inward` | 1 |
| `InAndOut` | 2 |

### ParticleEmitterShapeStyle

- Item count: 2

| Item | Value |
| --- | ---: |
| `Volume` | 0 |
| `Surface` | 1 |

### ParticleFlipbookLayout

- Item count: 4

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `Grid2x2` | 1 |
| `Grid4x4` | 2 |
| `Grid8x8` | 3 |

### ParticleFlipbookMode

- Item count: 4

| Item | Value |
| --- | ---: |
| `Loop` | 0 |
| `OneShot` | 1 |
| `PingPong` | 2 |
| `Random` | 3 |

### ParticleFlipbookTextureCompatible

- Item count: 3

| Item | Value |
| --- | ---: |
| `NotCompatible` | 0 |
| `Compatible` | 1 |
| `Unknown` | 2 |

### ParticleOrientation

- Item count: 4

| Item | Value |
| --- | ---: |
| `FacingCamera` | 0 |
| `FacingCameraWorldUp` | 1 |
| `VelocityParallel` | 2 |
| `VelocityPerpendicular` | 3 |

### PartType

- Item count: 5

| Item | Value |
| --- | ---: |
| `Ball` | 0 |
| `Block` | 1 |
| `Cylinder` | 2 |
| `Wedge` | 3 |
| `CornerWedge` | 4 |

### PathStatus

- Item count: 6

| Item | Value |
| --- | ---: |
| `Success` | 0 |
| `ClosestNoPath` | 1 |
| `ClosestOutOfRange` | 2 |
| `FailStartNotEmpty` | 3 |
| `FailFinishNotEmpty` | 4 |
| `NoPath` | 5 |

### PathWaypointAction

- Item count: 3

| Item | Value |
| --- | ---: |
| `Walk` | 0 |
| `Jump` | 1 |
| `Custom` | 2 |

### PermissionLevelShown

- Item count: 5

| Item | Value |
| --- | ---: |
| `Game` | 0 |
| `RobloxGame` | 1 |
| `RobloxScript` | 2 |
| `Studio` | 3 |
| `Roblox` | 4 |

### PhysicsSimulationRate

- Item count: 3

| Item | Value |
| --- | ---: |
| `Fixed240Hz` | 0 |
| `Fixed120Hz` | 1 |
| `Fixed60Hz` | 2 |

### PhysicsSteppingMethod

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Fixed` | 1 |
| `Adaptive` | 2 |

### Platform

- Item count: 20

| Item | Value |
| --- | ---: |
| `Windows` | 0 |
| `OSX` | 1 |
| `IOS` | 2 |
| `Android` | 3 |
| `XBoxOne` | 4 |
| `PS4` | 5 |
| `PS3` | 6 |
| `XBox360` | 7 |
| `WiiU` | 8 |
| `NX` | 9 |
| `Ouya` | 10 |
| `AndroidTV` | 11 |
| `Chromecast` | 12 |
| `Linux` | 13 |
| `SteamOS` | 14 |
| `WebOS` | 15 |
| `DOS` | 16 |
| `BeOS` | 17 |
| `UWP` | 18 |
| `None` | 20 |

### PlaybackState

- Item count: 6

| Item | Value |
| --- | ---: |
| `Begin` | 0 |
| `Delayed` | 1 |
| `Playing` | 2 |
| `Paused` | 3 |
| `Completed` | 4 |
| `Cancelled` | 5 |

### PlayerActions

- Item count: 5

| Item | Value |
| --- | ---: |
| `CharacterForward` | 0 |
| `CharacterBackward` | 1 |
| `CharacterLeft` | 2 |
| `CharacterRight` | 3 |
| `CharacterJump` | 4 |

### PlayerChatType

- Item count: 3

| Item | Value |
| --- | ---: |
| `All` | 0 |
| `Team` | 1 |
| `Whisper` | 2 |

### PoseEasingDirection

- Item count: 3

| Item | Value |
| --- | ---: |
| `In` | 0 |
| `Out` | 1 |
| `InOut` | 2 |

### PoseEasingStyle

- Item count: 5

| Item | Value |
| --- | ---: |
| `Linear` | 0 |
| `Constant` | 1 |
| `Elastic` | 2 |
| `Cubic` | 3 |
| `Bounce` | 4 |

### PositionAlignmentMode

- Item count: 2

| Item | Value |
| --- | ---: |
| `OneAttachment` | 0 |
| `TwoAttachment` | 1 |

### PrivilegeType

- Item count: 5

| Item | Value |
| --- | ---: |
| `Banned` | 0 |
| `Visitor` | 10 |
| `Member` | 128 |
| `Admin` | 240 |
| `Owner` | 255 |

### ProductLocationRestriction

- Item count: 3

| Item | Value |
| --- | ---: |
| `AvatarShop` | 0 |
| `AllowedGames` | 1 |
| `AllGames` | 2 |

### ProductPurchaseDecision

- Item count: 2

| Item | Value |
| --- | ---: |
| `NotProcessedYet` | 0 |
| `PurchaseGranted` | 1 |

### PromptCreateAssetResult

- Item count: 6

| Item | Value |
| --- | ---: |
| `Success` | 1 |
| `PermissionDenied` | 2 |
| `Timeout` | 3 |
| `UploadFailed` | 4 |
| `NoUserInput` | 5 |
| `UnknownFailure` | 6 |

### PromptPublishAssetResult

- Item count: 6

| Item | Value |
| --- | ---: |
| `Success` | 1 |
| `PermissionDenied` | 2 |
| `Timeout` | 3 |
| `UploadFailed` | 4 |
| `NoUserInput` | 5 |
| `UnknownFailure` | 6 |

### PropertyStatus

- Item count: 3

| Item | Value |
| --- | ---: |
| `Ok` | 0 |
| `Warning` | 1 |
| `Error` | 2 |

### ProximityPromptExclusivity

- Item count: 3

| Item | Value |
| --- | ---: |
| `OnePerButton` | 0 |
| `OneGlobally` | 1 |
| `AlwaysShow` | 2 |

### ProximityPromptInputType

- Item count: 3

| Item | Value |
| --- | ---: |
| `Keyboard` | 0 |
| `Gamepad` | 1 |
| `Touch` | 2 |

### ProximityPromptStyle

- Item count: 2

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Custom` | 1 |

### QualityLevel

- Item count: 22

| Item | Value |
| --- | ---: |
| `Automatic` | 0 |
| `Level01` | 1 |
| `Level02` | 2 |
| `Level03` | 3 |
| `Level04` | 4 |
| `Level05` | 5 |
| `Level06` | 6 |
| `Level07` | 7 |
| `Level08` | 8 |
| `Level09` | 9 |
| `Level10` | 10 |
| `Level11` | 11 |
| `Level12` | 12 |
| `Level13` | 13 |
| `Level14` | 14 |
| `Level15` | 15 |
| `Level16` | 16 |
| `Level17` | 17 |
| `Level18` | 18 |
| `Level19` | 19 |
| `Level20` | 20 |
| `Level21` | 21 |

### R15CollisionType

- Item count: 2

| Item | Value |
| --- | ---: |
| `OuterBox` | 0 |
| `InnerBox` | 1 |

### RaycastFilterType

- Item count: 2

| Item | Value |
| --- | ---: |
| `Exclude` | 0 |
| `Include` | 1 |

### RejectCharacterDeletions

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Disabled` | 1 |
| `Enabled` | 2 |

### RenderFidelity

- Item count: 3

| Item | Value |
| --- | ---: |
| `Automatic` | 0 |
| `Precise` | 1 |
| `Performance` | 2 |

### RenderingTestComparisonMethod

- Item count: 2

| Item | Value |
| --- | ---: |
| `psnr` | 0 |
| `diff` | 1 |

### RenderPriority

- Item count: 5

| Item | Value |
| --- | ---: |
| `First` | 0 |
| `Input` | 100 |
| `Camera` | 200 |
| `Character` | 300 |
| `Last` | 2000 |

### ReplicateInstanceDestroySetting

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Disabled` | 1 |
| `Enabled` | 2 |

### ResamplerMode

- Item count: 2

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Pixelated` | 1 |

### ReservedHighlightId

- Item count: 4

| Item | Value |
| --- | ---: |
| `Standard` | 0 |
| `Active` | 131072 |
| `Hover` | 262144 |
| `Selection` | 524288 |

### RestPose

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `RotationsReset` | 1 |
| `Custom` | 2 |

### ReturnKeyType

- Item count: 6

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Done` | 1 |
| `Go` | 2 |
| `Next` | 3 |
| `Search` | 4 |
| `Send` | 5 |

### ReverbType

- Item count: 24

| Item | Value |
| --- | ---: |
| `NoReverb` | 0 |
| `GenericReverb` | 1 |
| `PaddedCell` | 2 |
| `Room` | 3 |
| `Bathroom` | 4 |
| `LivingRoom` | 5 |
| `StoneRoom` | 6 |
| `Auditorium` | 7 |
| `ConcertHall` | 8 |
| `Cave` | 9 |
| `Arena` | 10 |
| `Hangar` | 11 |
| `CarpettedHallway` | 12 |
| `Hallway` | 13 |
| `StoneCorridor` | 14 |
| `Alley` | 15 |
| `Forest` | 16 |
| `City` | 17 |
| `Mountains` | 18 |
| `Quarry` | 19 |
| `Plain` | 20 |
| `ParkingLot` | 21 |
| `SewerPipe` | 22 |
| `UnderWater` | 23 |

### RibbonTool

- Item count: 10

| Item | Value |
| --- | ---: |
| `Select` | 0 |
| `Scale` | 1 |
| `Rotate` | 2 |
| `Move` | 3 |
| `Transform` | 4 |
| `ColorPicker` | 5 |
| `MaterialPicker` | 6 |
| `Group` | 7 |
| `Ungroup` | 8 |
| `None` | 9 |

### RigScale

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Rthro` | 1 |
| `RthroNarrow` | 2 |

### RigType

- Item count: 3

| Item | Value |
| --- | ---: |
| `R15` | 0 |
| `Custom` | 1 |
| `None` | 2 |

### RollOffMode

- Item count: 4

| Item | Value |
| --- | ---: |
| `Inverse` | 0 |
| `Linear` | 1 |
| `LinearSquare` | 2 |
| `InverseTapered` | 3 |

### RotationOrder

- Item count: 6

| Item | Value |
| --- | ---: |
| `XYZ` | 0 |
| `XZY` | 1 |
| `YZX` | 2 |
| `YXZ` | 3 |
| `ZXY` | 4 |
| `ZYX` | 5 |

### RotationType

- Item count: 2

| Item | Value |
| --- | ---: |
| `MovementRelative` | 0 |
| `CameraRelative` | 1 |

### RtlTextSupport

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Disabled` | 1 |
| `Enabled` | 2 |

### RunContext

- Item count: 4

| Item | Value |
| --- | ---: |
| `Legacy` | 0 |
| `Server` | 1 |
| `Client` | 2 |
| `Plugin` | 3 |

### RuntimeUndoBehavior

- Item count: 3

| Item | Value |
| --- | ---: |
| `Aggregate` | 0 |
| `Snapshot` | 1 |
| `Hybrid` | 2 |

### SafeAreaCompatibility

- Item count: 2

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `FullscreenExtension` | 1 |

### SalesTypeFilter

- Item count: 3

| Item | Value |
| --- | ---: |
| `All` | 1 |
| `Collectibles` | 2 |
| `Premium` | 3 |

### SaveAvatarThumbnailCustomizationFailure

- Item count: 5

| Item | Value |
| --- | ---: |
| `BadThumbnailType` | 1 |
| `BadYRotDeg` | 2 |
| `BadFieldOfViewDeg` | 3 |
| `BadDistanceScale` | 4 |
| `Other` | 5 |

### SavedQualitySetting

- Item count: 11

| Item | Value |
| --- | ---: |
| `Automatic` | 0 |
| `QualityLevel1` | 1 |
| `QualityLevel2` | 2 |
| `QualityLevel3` | 3 |
| `QualityLevel4` | 4 |
| `QualityLevel5` | 5 |
| `QualityLevel6` | 6 |
| `QualityLevel7` | 7 |
| `QualityLevel8` | 8 |
| `QualityLevel9` | 9 |
| `QualityLevel10` | 10 |

### SaveFilter

- Item count: 3

| Item | Value |
| --- | ---: |
| `SaveWorld` | 0 |
| `SaveGame` | 1 |
| `SaveAll` | 2 |

### ScaleType

- Item count: 5

| Item | Value |
| --- | ---: |
| `Stretch` | 0 |
| `Slice` | 1 |
| `Tile` | 2 |
| `Fit` | 3 |
| `Crop` | 4 |

### ScopeCheckResult

- Item count: 8

| Item | Value |
| --- | ---: |
| `ConsentAccepted` | 0 |
| `InvalidScopes` | 1 |
| `Timeout` | 2 |
| `NoUserInput` | 3 |
| `BackendError` | 4 |
| `UnexpectedError` | 5 |
| `InvalidArgument` | 6 |
| `ConsentDenied` | 7 |

### ScreenInsets

- Item count: 3

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `DeviceSafeInsets` | 1 |
| `CoreUISafeInsets` | 2 |

### ScreenOrientation

- Item count: 5

| Item | Value |
| --- | ---: |
| `LandscapeLeft` | 0 |
| `LandscapeRight` | 1 |
| `LandscapeSensor` | 2 |
| `Portrait` | 3 |
| `Sensor` | 4 |

### ScrollBarInset

- Item count: 3

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `ScrollBar` | 1 |
| `Always` | 2 |

### ScrollingDirection

- Item count: 3

| Item | Value |
| --- | ---: |
| `X` | 1 |
| `Y` | 2 |
| `XY` | 4 |

### SelectionBehavior

- Item count: 2

| Item | Value |
| --- | ---: |
| `Escape` | 0 |
| `Stop` | 1 |

### SelectionRenderMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `Outlines` | 0 |
| `BoundingBoxes` | 1 |
| `Both` | 2 |

### SelfViewPosition

- Item count: 5

| Item | Value |
| --- | ---: |
| `LastPosition` | 0 |
| `TopLeft` | 1 |
| `TopRight` | 2 |
| `BottomLeft` | 3 |
| `BottomRight` | 4 |

### SensorMode

- Item count: 2

| Item | Value |
| --- | ---: |
| `Floor` | 0 |
| `Ladder` | 1 |

### SensorUpdateType

- Item count: 2

| Item | Value |
| --- | ---: |
| `OnRead` | 0 |
| `Manual` | 1 |

### ServerAudioBehavior

- Item count: 3

| Item | Value |
| --- | ---: |
| `Enabled` | 0 |
| `Muted` | 1 |
| `OnlineGame` | 2 |

### ServiceVisibility

- Item count: 3

| Item | Value |
| --- | ---: |
| `Always` | 0 |
| `Off` | 1 |
| `WithChildren` | 2 |

### Severity

- Item count: 4

| Item | Value |
| --- | ---: |
| `Error` | 1 |
| `Warning` | 2 |
| `Information` | 3 |
| `Hint` | 4 |

### SignalBehavior

- Item count: 4

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Immediate` | 1 |
| `Deferred` | 2 |
| `AncestryDeferred` | 3 |

### SizeConstraint

- Item count: 3

| Item | Value |
| --- | ---: |
| `RelativeXY` | 0 |
| `RelativeXX` | 1 |
| `RelativeYY` | 2 |

### SolverConvergenceVisualizationMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `Disabled` | 0 |
| `PerIsland` | 1 |
| `PerEdge` | 2 |

### SortDirection

- Item count: 2

| Item | Value |
| --- | ---: |
| `Ascending` | 0 |
| `Descending` | 1 |

### SortOrder

- Item count: 3

| Item | Value |
| --- | ---: |
| `Name` | 0 |
| `Custom` | 1 |
| `LayoutOrder` | 2 |

### SpecialKey

- Item count: 6

| Item | Value |
| --- | ---: |
| `Insert` | 0 |
| `Home` | 1 |
| `End` | 2 |
| `PageUp` | 3 |
| `PageDown` | 4 |
| `ChatHotkey` | 5 |

### StartCorner

- Item count: 4

| Item | Value |
| --- | ---: |
| `TopLeft` | 0 |
| `TopRight` | 1 |
| `BottomLeft` | 2 |
| `BottomRight` | 3 |

### Status

- Item count: 2

| Item | Value |
| --- | ---: |
| `Poison` | 0 |
| `Confusion` | 1 |

### StreamingIntegrityMode

- Item count: 4

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Disabled` | 1 |
| `MinimumRadiusPause` | 2 |
| `PauseOutsideLoadedArea` | 3 |

### StreamingPauseMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Disabled` | 1 |
| `ClientPhysicsPause` | 2 |

### StreamOutBehavior

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `LowMemory` | 1 |
| `Opportunistic` | 2 |

### StudioCloseMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `CloseStudio` | 1 |
| `CloseDoc` | 2 |

### StudioDataModelType

- Item count: 5

| Item | Value |
| --- | ---: |
| `Edit` | 0 |
| `PlayClient` | 1 |
| `PlayServer` | 2 |
| `Standalone` | 3 |
| `None` | 4 |

### StudioScriptEditorColorCategories

- Item count: 46

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Operator` | 1 |
| `Number` | 2 |
| `String` | 3 |
| `Comment` | 4 |
| `Keyword` | 5 |
| `Builtin` | 6 |
| `Method` | 7 |
| `Property` | 8 |
| `Nil` | 9 |
| `Bool` | 10 |
| `Function` | 11 |
| `Local` | 12 |
| `Self` | 13 |
| `LuauKeyword` | 14 |
| `FunctionName` | 15 |
| `TODO` | 16 |
| `Background` | 17 |
| `SelectionText` | 18 |
| `SelectionBackground` | 19 |
| `FindSelectionBackground` | 20 |
| `MatchingWordBackground` | 21 |
| `Warning` | 22 |
| `Error` | 23 |
| `Info` | 24 |
| `Hint` | 25 |
| `Whitespace` | 26 |
| `ActiveLine` | 27 |
| `DebuggerCurrentLine` | 28 |
| `DebuggerErrorLine` | 29 |
| `Ruler` | 30 |
| `Bracket` | 31 |
| `MenuPrimaryText` | 32 |
| `MenuSecondaryText` | 33 |
| `MenuSelectedText` | 34 |
| `MenuBackground` | 35 |
| `MenuSelectedBackground` | 36 |
| `MenuScrollbarBackground` | 37 |
| `MenuScrollbarHandle` | 38 |
| `MenuBorder` | 39 |
| `DocViewCodeBackground` | 40 |
| `AICOOverlayText` | 41 |
| `AICOOverlayButtonBackground` | 42 |
| `AICOOverlayButtonBackgroundHover` | 43 |
| `AICOOverlayButtonBackgroundPressed` | 44 |
| `IndentationRuler` | 45 |

### StudioScriptEditorColorPresets

- Item count: 4

| Item | Value |
| --- | ---: |
| `RobloxDefault` | 0 |
| `Extra1` | 1 |
| `Extra2` | 2 |
| `Custom` | 3 |

### StudioStyleGuideColor

- Item count: 124

| Item | Value |
| --- | ---: |
| `MainBackground` | 0 |
| `Titlebar` | 1 |
| `Dropdown` | 2 |
| `Tooltip` | 3 |
| `Notification` | 4 |
| `ScrollBar` | 5 |
| `ScrollBarBackground` | 6 |
| `TabBar` | 7 |
| `Tab` | 8 |
| `FilterButtonDefault` | 9 |
| `FilterButtonHover` | 10 |
| `FilterButtonChecked` | 11 |
| `FilterButtonAccent` | 12 |
| `FilterButtonBorder` | 13 |
| `FilterButtonBorderAlt` | 14 |
| `RibbonTab` | 15 |
| `RibbonTabTopBar` | 16 |
| `Button` | 17 |
| `MainButton` | 18 |
| `RibbonButton` | 19 |
| `ViewPortBackground` | 20 |
| `InputFieldBackground` | 21 |
| `Item` | 22 |
| `TableItem` | 23 |
| `CategoryItem` | 24 |
| `GameSettingsTableItem` | 25 |
| `GameSettingsTooltip` | 26 |
| `EmulatorBar` | 27 |
| `EmulatorDropDown` | 28 |
| `ColorPickerFrame` | 29 |
| `CurrentMarker` | 30 |
| `Border` | 31 |
| `DropShadow` | 32 |
| `Shadow` | 33 |
| `Light` | 34 |
| `Dark` | 35 |
| `Mid` | 36 |
| `MainText` | 37 |
| `SubText` | 38 |
| `TitlebarText` | 39 |
| `BrightText` | 40 |
| `DimmedText` | 41 |
| `LinkText` | 42 |
| `WarningText` | 43 |
| `ErrorText` | 44 |
| `InfoText` | 45 |
| `SensitiveText` | 46 |
| `ScriptSideWidget` | 47 |
| `ScriptBackground` | 48 |
| `ScriptText` | 49 |
| `ScriptSelectionText` | 50 |
| `ScriptSelectionBackground` | 51 |
| `ScriptFindSelectionBackground` | 52 |
| `ScriptMatchingWordSelectionBackground` | 53 |
| `ScriptOperator` | 54 |
| `ScriptNumber` | 55 |
| `ScriptString` | 56 |
| `ScriptComment` | 57 |
| `ScriptKeyword` | 58 |
| `ScriptBuiltInFunction` | 59 |
| `ScriptWarning` | 60 |
| `ScriptError` | 61 |
| `ScriptInformation` | 62 |
| `ScriptHint` | 63 |
| `ScriptWhitespace` | 64 |
| `ScriptRuler` | 65 |
| `DocViewCodeBackground` | 66 |
| `DebuggerCurrentLine` | 67 |
| `DebuggerErrorLine` | 68 |
| `DiffFilePathText` | 69 |
| `DiffTextHunkInfo` | 70 |
| `DiffTextNoChange` | 71 |
| `DiffTextAddition` | 72 |
| `DiffTextDeletion` | 73 |
| `DiffTextSeparatorBackground` | 74 |
| `DiffTextNoChangeBackground` | 75 |
| `DiffTextAdditionBackground` | 76 |
| `DiffTextDeletionBackground` | 77 |
| `DiffLineNum` | 78 |
| `DiffLineNumSeparatorBackground` | 79 |
| `DiffLineNumNoChangeBackground` | 80 |
| `DiffLineNumAdditionBackground` | 81 |
| `DiffLineNumDeletionBackground` | 82 |
| `DiffFilePathBackground` | 83 |
| `DiffFilePathBorder` | 84 |
| `ChatIncomingBgColor` | 85 |
| `ChatIncomingTextColor` | 86 |
| `ChatOutgoingBgColor` | 87 |
| `ChatOutgoingTextColor` | 88 |
| `ChatModeratedMessageColor` | 89 |
| `Separator` | 90 |
| `ButtonBorder` | 91 |
| `ButtonText` | 92 |
| `InputFieldBorder` | 93 |
| `CheckedFieldBackground` | 94 |
| `CheckedFieldBorder` | 95 |
| `CheckedFieldIndicator` | 96 |
| `HeaderSection` | 97 |
| `Midlight` | 98 |
| `StatusBar` | 99 |
| `DialogButton` | 100 |
| `DialogButtonText` | 101 |
| `DialogButtonBorder` | 102 |
| `DialogMainButton` | 103 |
| `DialogMainButtonText` | 104 |
| `InfoBarWarningBackground` | 105 |
| `InfoBarWarningText` | 106 |
| `ScriptEditorCurrentLine` | 107 |
| `ScriptMethod` | 108 |
| `ScriptProperty` | 109 |
| `ScriptNil` | 110 |
| `ScriptBool` | 111 |
| `ScriptFunction` | 112 |
| `ScriptLocal` | 113 |
| `ScriptSelf` | 114 |
| `ScriptLuauKeyword` | 115 |
| `ScriptFunctionName` | 116 |
| `ScriptTodo` | 117 |
| `ScriptBracket` | 118 |
| `AttributeCog` | 119 |
| `AICOOverlayText` | 128 |
| `AICOOverlayButtonBackground` | 129 |
| `AICOOverlayButtonBackgroundHover` | 130 |
| `AICOOverlayButtonBackgroundPressed` | 131 |

### StudioStyleGuideModifier

- Item count: 5

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Selected` | 1 |
| `Pressed` | 2 |
| `Disabled` | 3 |
| `Hover` | 4 |

### Style

- Item count: 3

| Item | Value |
| --- | ---: |
| `AlternatingSupports` | 0 |
| `BridgeStyleSupports` | 1 |
| `NoSupports` | 2 |

### SurfaceConstraint

- Item count: 4

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `Hinge` | 1 |
| `SteppingMotor` | 2 |
| `Motor` | 3 |

### SurfaceGuiShape

- Item count: 2

| Item | Value |
| --- | ---: |
| `Flat` | 0 |
| `CurvedHorizontally` | 1 |

### SurfaceGuiSizingMode

- Item count: 2

| Item | Value |
| --- | ---: |
| `FixedSize` | 0 |
| `PixelsPerStud` | 1 |

### SurfaceType

- Item count: 10

| Item | Value |
| --- | ---: |
| `Smooth` | 0 |
| `Glue` | 1 |
| `Weld` | 2 |
| `Studs` | 3 |
| `Inlet` | 4 |
| `Universal` | 5 |
| `Hinge` | 6 |
| `Motor` | 7 |
| `SteppingMotor` | 8 |
| `SmoothNoOutlines` | 10 |

### SwipeDirection

- Item count: 5

| Item | Value |
| --- | ---: |
| `Right` | 0 |
| `Left` | 1 |
| `Up` | 2 |
| `Down` | 3 |
| `None` | 4 |

### TableMajorAxis

- Item count: 2

| Item | Value |
| --- | ---: |
| `RowMajor` | 0 |
| `ColumnMajor` | 1 |

### Technology

- Item count: 5

| Item | Value |
| --- | ---: |
| `Legacy` | 0 |
| `Voxel` | 1 |
| `Compatibility` | 2 |
| `ShadowMap` | 3 |
| `Future` | 4 |

### TeleportMethod

- Item count: 5

| Item | Value |
| --- | ---: |
| `TeleportToSpawnByName` | 0 |
| `TeleportToPlaceInstance` | 1 |
| `TeleportToPrivateServer` | 2 |
| `TeleportPartyAsync` | 3 |
| `TeleportUnknown` | 4 |

### TeleportResult

- Item count: 8

| Item | Value |
| --- | ---: |
| `Success` | 0 |
| `Failure` | 1 |
| `GameNotFound` | 2 |
| `GameEnded` | 3 |
| `GameFull` | 4 |
| `Unauthorized` | 5 |
| `Flooded` | 6 |
| `IsTeleporting` | 7 |

### TeleportState

- Item count: 5

| Item | Value |
| --- | ---: |
| `RequestedFromServer` | 0 |
| `Started` | 1 |
| `WaitingForServer` | 2 |
| `Failed` | 3 |
| `InProgress` | 4 |

### TeleportType

- Item count: 3

| Item | Value |
| --- | ---: |
| `ToPlace` | 0 |
| `ToInstance` | 1 |
| `ToReservedServer` | 2 |

### TerrainAcquisitionMethod

- Item count: 12

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `Legacy` | 1 |
| `Template` | 2 |
| `Generate` | 3 |
| `Import` | 4 |
| `Convert` | 5 |
| `EditAddTool` | 6 |
| `EditSeaLevelTool` | 7 |
| `EditReplaceTool` | 8 |
| `RegionFillTool` | 9 |
| `RegionPasteTool` | 10 |
| `Other` | 11 |

### TerrainFace

- Item count: 3

| Item | Value |
| --- | ---: |
| `Top` | 0 |
| `Side` | 1 |
| `Bottom` | 2 |

### TextChatMessageStatus

- Item count: 8

| Item | Value |
| --- | ---: |
| `Unknown` | 1 |
| `Success` | 2 |
| `Sending` | 3 |
| `TextFilterFailed` | 4 |
| `Floodchecked` | 5 |
| `InvalidPrivacySettings` | 6 |
| `InvalidTextChannelPermissions` | 7 |
| `MessageTooLong` | 8 |

### TextDirection

- Item count: 3

| Item | Value |
| --- | ---: |
| `Auto` | 0 |
| `LeftToRight` | 1 |
| `RightToLeft` | 2 |

### TextFilterContext

- Item count: 2

| Item | Value |
| --- | ---: |
| `PublicChat` | 1 |
| `PrivateChat` | 2 |

### TextInputType

- Item count: 9

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `NoSuggestions` | 1 |
| `Number` | 2 |
| `Email` | 3 |
| `Phone` | 4 |
| `Password` | 5 |
| `PasswordShown` | 6 |
| `Username` | 7 |
| `OneTimePassword` | 8 |

### TextTruncate

- Item count: 2

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `AtEnd` | 1 |

### TextureMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `Stretch` | 0 |
| `Wrap` | 1 |
| `Static` | 2 |

### TextureQueryType

- Item count: 4

| Item | Value |
| --- | ---: |
| `NonHumanoid` | 0 |
| `NonHumanoidOrphaned` | 1 |
| `Humanoid` | 2 |
| `HumanoidOrphaned` | 3 |

### TextXAlignment

- Item count: 3

| Item | Value |
| --- | ---: |
| `Left` | 0 |
| `Right` | 1 |
| `Center` | 2 |

### TextYAlignment

- Item count: 3

| Item | Value |
| --- | ---: |
| `Top` | 0 |
| `Center` | 1 |
| `Bottom` | 2 |

### ThreadPoolConfig

- Item count: 11

| Item | Value |
| --- | ---: |
| `Auto` | 0 |
| `Threads1` | 1 |
| `Threads2` | 2 |
| `Threads3` | 3 |
| `Threads4` | 4 |
| `Threads8` | 8 |
| `Threads16` | 16 |
| `PerCore1` | 101 |
| `PerCore2` | 102 |
| `PerCore3` | 103 |
| `PerCore4` | 104 |

### ThrottlingPriority

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `ElevatedOnServer` | 1 |
| `Extreme` | 2 |

### ThumbnailSize

- Item count: 7

| Item | Value |
| --- | ---: |
| `Size48x48` | 0 |
| `Size180x180` | 1 |
| `Size420x420` | 2 |
| `Size60x60` | 3 |
| `Size100x100` | 4 |
| `Size150x150` | 5 |
| `Size352x352` | 6 |

### ThumbnailType

- Item count: 3

| Item | Value |
| --- | ---: |
| `HeadShot` | 0 |
| `AvatarBust` | 1 |
| `AvatarThumbnail` | 2 |

### TickCountSampleMethod

- Item count: 3

| Item | Value |
| --- | ---: |
| `Fast` | 0 |
| `Benchmark` | 1 |
| `Precise` | 2 |

### TopBottom

- Item count: 3

| Item | Value |
| --- | ---: |
| `Top` | 0 |
| `Center` | 1 |
| `Bottom` | 2 |

### TouchCameraMovementMode

- Item count: 4

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Classic` | 1 |
| `Follow` | 2 |
| `Orbital` | 3 |

### TouchMovementMode

- Item count: 6

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Thumbstick` | 1 |
| `DPad` | 2 |
| `Thumbpad` | 3 |
| `ClickToMove` | 4 |
| `DynamicThumbstick` | 5 |

### TrackerError

- Item count: 11

| Item | Value |
| --- | ---: |
| `Ok` | 0 |
| `NoService` | 1 |
| `InitFailed` | 2 |
| `NoVideo` | 3 |
| `VideoError` | 4 |
| `VideoNoPermission` | 5 |
| `VideoUnsupported` | 6 |
| `NoAudio` | 7 |
| `AudioError` | 8 |
| `AudioNoPermission` | 9 |
| `UnsupportedDevice` | 10 |

### TrackerExtrapolationFlagMode

- Item count: 4

| Item | Value |
| --- | ---: |
| `ForceDisabled` | 0 |
| `ExtrapolateFacsAndPose` | 1 |
| `ExtrapolateFacsOnly` | 2 |
| `Auto` | 3 |

### TrackerLodFlagMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `ForceFalse` | 0 |
| `ForceTrue` | 1 |
| `Auto` | 2 |

### TrackerLodValueMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `Force0` | 0 |
| `Force1` | 1 |
| `Auto` | 2 |

### TrackerMode

- Item count: 4

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `Audio` | 1 |
| `Video` | 2 |
| `AudioVideo` | 3 |

### TrackerPromptEvent

- Item count: 1

| Item | Value |
| --- | ---: |
| `LODCameraRecommendDisable` | 0 |

### TriStateBoolean

- Item count: 3

| Item | Value |
| --- | ---: |
| `Unknown` | 0 |
| `True` | 1 |
| `False` | 2 |

### TweenStatus

- Item count: 2

| Item | Value |
| --- | ---: |
| `Canceled` | 0 |
| `Completed` | 1 |

### UiMessageType

- Item count: 2

| Item | Value |
| --- | ---: |
| `UiMessageError` | 0 |
| `UiMessageInfo` | 1 |

### UITheme

- Item count: 2

| Item | Value |
| --- | ---: |
| `Light` | 0 |
| `Dark` | 1 |

### UsageContext

- Item count: 2

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Preview` | 1 |

### UserCFrame

- Item count: 4

| Item | Value |
| --- | ---: |
| `Head` | 0 |
| `LeftHand` | 1 |
| `RightHand` | 2 |
| `Floor` | 3 |

### UserInputState

- Item count: 5

| Item | Value |
| --- | ---: |
| `Begin` | 0 |
| `Change` | 1 |
| `End` | 2 |
| `Cancel` | 3 |
| `None` | 4 |

### UserInputType

- Item count: 21

| Item | Value |
| --- | ---: |
| `MouseButton1` | 0 |
| `MouseButton2` | 1 |
| `MouseButton3` | 2 |
| `MouseWheel` | 3 |
| `MouseMovement` | 4 |
| `Touch` | 7 |
| `Keyboard` | 8 |
| `Focus` | 9 |
| `Accelerometer` | 10 |
| `Gyro` | 11 |
| `Gamepad1` | 12 |
| `Gamepad2` | 13 |
| `Gamepad3` | 14 |
| `Gamepad4` | 15 |
| `Gamepad5` | 16 |
| `Gamepad6` | 17 |
| `Gamepad7` | 18 |
| `Gamepad8` | 19 |
| `TextInput` | 20 |
| `InputMethod` | 21 |
| `None` | 22 |

### VelocityConstraintMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `Line` | 0 |
| `Plane` | 1 |
| `Vector` | 2 |

### VerticalAlignment

- Item count: 3

| Item | Value |
| --- | ---: |
| `Center` | 0 |
| `Top` | 1 |
| `Bottom` | 2 |

### VerticalScrollBarPosition

- Item count: 2

| Item | Value |
| --- | ---: |
| `Right` | 0 |
| `Left` | 1 |

### VibrationMotor

- Item count: 6

| Item | Value |
| --- | ---: |
| `Large` | 0 |
| `Small` | 1 |
| `LeftTrigger` | 2 |
| `RightTrigger` | 3 |
| `LeftHand` | 4 |
| `RightHand` | 5 |

### ViewMode

- Item count: 4

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `GeometryComplexity` | 1 |
| `Transparent` | 2 |
| `Decal` | 3 |

### VirtualCursorMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `Default` | 0 |
| `Disabled` | 1 |
| `Enabled` | 2 |

### VirtualInputMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `Recording` | 1 |
| `Playing` | 2 |

### VoiceChatState

- Item count: 7

| Item | Value |
| --- | ---: |
| `Idle` | 0 |
| `Joining` | 1 |
| `JoiningRetry` | 2 |
| `Joined` | 3 |
| `Leaving` | 4 |
| `Ended` | 5 |
| `Failed` | 6 |

### VolumetricAudio

- Item count: 3

| Item | Value |
| --- | ---: |
| `Disabled` | 0 |
| `Automatic` | 1 |
| `Enabled` | 2 |

### VRSafetyBubbleMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `NoOne` | 0 |
| `OnlyFriends` | 1 |
| `Anyone` | 2 |

### VRScaling

- Item count: 2

| Item | Value |
| --- | ---: |
| `World` | 0 |
| `Off` | 1 |

### VRSessionState

- Item count: 5

| Item | Value |
| --- | ---: |
| `Undefined` | 0 |
| `Idle` | 1 |
| `Visible` | 2 |
| `Focused` | 3 |
| `Stopping` | 4 |

### VRTouchpad

- Item count: 2

| Item | Value |
| --- | ---: |
| `Left` | 0 |
| `Right` | 1 |

### VRTouchpadMode

- Item count: 3

| Item | Value |
| --- | ---: |
| `Touch` | 0 |
| `VirtualThumbstick` | 1 |
| `ABXY` | 2 |

### WaterDirection

- Item count: 6

| Item | Value |
| --- | ---: |
| `NegX` | 0 |
| `X` | 1 |
| `NegY` | 2 |
| `Y` | 3 |
| `NegZ` | 4 |
| `Z` | 5 |

### WaterForce

- Item count: 5

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `Small` | 1 |
| `Medium` | 2 |
| `Strong` | 3 |
| `Max` | 4 |

### WeldConstraintPreserve

- Item count: 3

| Item | Value |
| --- | ---: |
| `All` | 0 |
| `None` | 1 |
| `Touching` | 2 |

### WrapLayerAutoSkin

- Item count: 3

| Item | Value |
| --- | ---: |
| `Disabled` | 0 |
| `EnabledPreserve` | 1 |
| `EnabledOverride` | 2 |

### WrapLayerDebugMode

- Item count: 14

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `BoundCage` | 1 |
| `LayerCage` | 2 |
| `BoundCageAndLinks` | 3 |
| `Reference` | 4 |
| `Rbf` | 5 |
| `OuterCage` | 6 |
| `ReferenceMeshAfterMorph` | 7 |
| `HSROuterDetail` | 8 |
| `HSROuter` | 9 |
| `HSRInner` | 10 |
| `HSRInnerReverse` | 11 |
| `LayerCageFittedToBase` | 12 |
| `LayerCageFittedToPrev` | 13 |

### WrapTargetDebugMode

- Item count: 9

| Item | Value |
| --- | ---: |
| `None` | 0 |
| `TargetCageOriginal` | 1 |
| `TargetCageCompressed` | 2 |
| `TargetCageInterface` | 3 |
| `TargetLayerCageOriginal` | 4 |
| `TargetLayerCageCompressed` | 5 |
| `TargetLayerInterface` | 6 |
| `Rbf` | 7 |
| `OuterCageDetail` | 8 |

### ZIndexBehavior

- Item count: 2

| Item | Value |
| --- | ---: |
| `Global` | 0 |
| `Sibling` | 1 |

