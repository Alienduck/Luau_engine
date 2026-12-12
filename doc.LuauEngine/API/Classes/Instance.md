# Description

Main classes of all object
# Properties

- `Name` *string*: Nom de l'instance
- `ClassName` *string read-only*: Le type de classe
- `Parent`: *Instance?*: L'instance parente. 
# Evènements

- `Destroying`: Déclenché juste avant que l'instance et ses enfants ne soient supprimés
# Méthodes

- `Clone()` $\rightarrow$ _Instance_ : Duplique l'instance et tous ses descendants.
- `Destroy()` : Détruit l'instance (nettoie la mémoire Luau et despawn l'entité Bevy).
- `GetChildren()` $\rightarrow$ _{Instance}_ : Retourne une table des enfants directs.
- `GetDescendants()` $\rightarrow$ _{Instance}_ : Retourne une table de tous les descendants (récursif).
- `FindFirstChild(name: string)` $\rightarrow$ _Instance?_ : Cherche un enfant par son nom.
- `IsA(className: string)` $\rightarrow$ _bool_ : Vérifie si l'instance hérite d'une certaine classe.