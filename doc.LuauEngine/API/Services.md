### `workspace`
- **Méthodes :**
    - `Raycast(origin: Vector3, direction: Vector3, params: RaycastParams?)` $\rightarrow$ _RaycastResult?_
### `RunService`
- **Événements :**
    - `RenderStepped(deltaTime: number)` : Exécuté à chaque frame, idéal pour les boucles de gameplay et la caméra.
### `UserInputService`
- **Événements :**
    - `InputBegan(keyCode: string, device: string)` : Se déclenche quand une touche ou un bouton de souris est pressé.
    - `InputEnded(keyCode: string, device: string)` : Se déclenche au relâchement.
### `TweenService`
- **Méthodes :**
    - `Create(instance: Instance, info: TweenInfo, properties: table)` $\rightarrow$ _Tween_
        - _Objet Tween retourné_ : Possède les méthodes `Play()`, `Pause()`, `Cancel()` et l'événement `Completed`.
### `PhysicsService`
- **Méthodes :**
    - `RegisterCollisionGroup(name: string)`
    - `CollisionGroupSetCollidable(group1: string, group2: string, collidable: bool)`