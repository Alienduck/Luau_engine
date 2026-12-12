
- Vector2 : `X`, `Y`
- Vector3 : `X`, `Y`, `Z`, `Magnitude`, `Unit`
- Color3 : `R`, `G`, `B` (valeurs de 0.0 à 1.0). Constructeurs : `Color3.new(r,g,b)`, `Color3.fromRGB(r,g,b)`.
- CFrame : `Position` (Vector3), `LookVector`, `RightVector`, `UpVector`. Méthodes : `Inverse()`, `Lerp(goal, t)`.
- UDim2 : `X.Scale`, `X.Offset`, `Y.Scale`, `Y.Offset`.
- RaycastParams : `FilterDescendantInstances` (table), `FilterType` (Enum), `RespectCollider` (bool), `CollisionGroup` (string).
- TweenInfo : `Time`, `EasingStyle`, `EasingDirection`, `RepeatCount`, `Reverses`, `DelayTime`.
	- Enums : `Shape`, `Material`, `CollisionFidelity`, `EasingStyle`, `EasingDirection`, `RaycastFilterType`, `ColliderRenderMode`.