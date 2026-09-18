# GOLDEN RULES
1. Don't mess with variables that start with an underscore, `_`. They are internal and not meant for the user.
2. Do not write to projData, it's read-only.
3. As of v1.0, a projectile's position is not continually stored. ProjData.Position() is a macro, not a field.




# OSTW
## Importing BMPW
1. Download the latest BMPW.zip from [releases](https://github.com/Blockerman101/blockermans-projectile-workshop/releases/).
2. Import the indexer into your project. This will look something like `import "BMPW/index.ostw";`.

## Making and Storing a Projectile
1. Make a data structure with type `ProjArgs`, and fill out the fields. If you're unsure what to put, try filling out the args with `..ProjArgs.Default()`.
2. Call `CreateCustomProjectile(<yourProjArgsHere>);`. Feel free to implement `CreateCustomProjectile(<yourProjArgsHere>.CommonPatches())` instead, which fixes some things such as gimbal locking.
3. Store `lastProjID` somewhere.

## Handling Projectiles
There are several ways to handle projectiles depending on the situation, but the most common is going to be checking if `ProjData.Get(<yourProjIDHere>).ProjState == ProjState.Inactive`. 

Then, you'll likely want to reference `ProjData.Get(<yourProjIDHere>).Hit.{Player, Position, Time}` to handle the projectile.

After handling, you may want to remove the proj ID from your list, depending on your system.




# In-Game Workshop
## Importing BMPW
1. Get the most recent game code from [workshop.codes](https://workshop.codes/blockermans-projectile-workshop).
2. Copy all rules. (or, all rules that start with "[BMPW]" as well as the "Initial Global" rule)
3. Paste into your custom game mode. If you are on PC it may be easier to import if you edit the variable indices so they are not conflicting with your own.

## Making and Storing a Projectile
1. Set `Global.projArgs` according to [ProjArgs](https://github.com/Blockerman101/blockermans-projectile-workshop/wiki/ProjArgs).
2. `Call Subroutine(CreateCustomProjectile);`
3. Store `Global.lastProjID` somewhere.

In-Game, it looks like the following:

<img width="730" height="376" alt="image" src="https://github.com/user-attachments/assets/8727848b-f9f8-4f18-bde6-25b16e966309" />

> Note the `... <= -89.8` and `... >= 89.8` checks to fix gimbal locking, done by default with `ProjArgs.CommonPatches()`

## Handling Projectiles
To check if a projectile is inactive, do the following (check the projectile's [ProjState](https://github.com/Blockerman101/blockermans-projectile-workshop/wiki/Structs-and-Enums#projstate)):

<img width="729" height="120" alt="image" src="https://github.com/user-attachments/assets/82e52e16-7293-446e-a0ec-5583a7aba531" />

Then you can, for example, freeze the hit player using `Global.projData_Hit` / [ProjData.Hit](https://github.com/Blockerman101/blockermans-projectile-workshop/wiki/ProjData):

<img width="735" height="110" alt="image" src="https://github.com/user-attachments/assets/77f1f92d-7457-4ee8-be69-81d87b0187e6" />

Finally, you will likely want to remove the ID from your list, or set your stored ID to 0:

<img width="733" height="58" alt="image" src="https://github.com/user-attachments/assets/a92cf1a8-cf91-4b9b-b623-e0809da13e98" />
