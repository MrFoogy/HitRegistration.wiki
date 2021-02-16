By default, Unreal Engine simulates replicated clients through extrapolation.

Movement is replicated through the `ReplicatedMovement` property from `Actor.cpp`. There is a function `OnRep_ReplicatedMovement()` which has a default implemented in `ActorReplication.cpp`.
In its base implementation, it sets the actor location and rotation. Upon receiving an update, the position of the player actor is instantly snapped to the new transform. Smoothing is then performed by putting an offset on only the mesh and gradually removing this offset. The offset is added in the `SmoothCorrection()` function in `CharacterMovementComponent.cpp` which is called from `PostNetReceiveLocationAndRotation()`. This function is only run for simulated proxies, and saves the current offsets in a `ClientData()` struct. The function `SmoothClientPosition()` in `CharacterMovementComponent.cpp` takes care of gradually lessening the offset each tick.

In each tick, the player movement is simulated for the replicated clients using the latest velocity information. This is done in `MoveSmooth()` which is called by `SimulateMovement()` in `CharacterMovementComponent.cpp`. 

A simple disabling of the default extrapolation can thus be done by overriding `SmoothCorrection()`, `MoveSmooth()` and `SmoothClientPosition()` in `CharacterMovementComponent.cpp`.
