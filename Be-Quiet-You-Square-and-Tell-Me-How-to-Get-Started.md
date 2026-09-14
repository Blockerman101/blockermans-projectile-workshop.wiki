# OSTW
## Importing BMPW
1. Download the latest BMPW.zip from [releases](https://github.com/Blockerman101/blockermans-projectile-workshop/releases/).
2. Import the indexer into your project. This will look something like `import "BMPW/index.ostw";`.

## Making and Storing a Projectile
1. Make a data structure with type `ProjArgs`, and fill out the fields. If you're unsure what to put, try filling out the args with `..ProjArgs.Default()`.
2. Call `CreateCustomProjectile(<yourProjArgsHere>);`. Feel free to implement `<yourProjArgsHere>.CommonPatches()` instead, which fixes some things such as gimbal locking.
3. Store `lastProjID` somewhere.

# In-Game Workshop
## Making and Storing a Projectile
1. Set `Global.projArgs` according to [ProjArgs](https://github.com/Blockerman101/blockermans-projectile-workshop/wiki/ProjArgs).
2. `Call Subroutine(CreateCustomProjectile);`
3. Store `Global.lastProjID` somewhere.

In-Game, it looks like the following:

<img width="730" height="376" alt="image" src="https://github.com/user-attachments/assets/8727848b-f9f8-4f18-bde6-25b16e966309" />

> Note the `... <= -89.8` and `... >= 89.8` checks to fix gimbal locking, done by default with `ProjArgs.CommonPatches()`

