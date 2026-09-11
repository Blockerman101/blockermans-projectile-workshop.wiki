Here are the projectile args, in order:
```
 idx |   arg name    |       type        | notes
-------------------------------------------------
[0]  | _ProjID       | Number            | internal, set to null!
[1]  | ProjFX        | ProjFX            | a number 0 through 29 denoting what ProjFX to use.
[2]  | Color         | (Color|Team)      | the color of effects or strings.
[3]  | String        | String            | what string or TX to use, if ProjFX = ProjfX.String.
[4]  | VisualRadius  | Number            | wont impact collision. Projectile Effects have their oversize normalized internally.
     |               |                   | e.g., VisualRadius = 3 will attempt to make a projectile with a radius of 3m regardless of the actual Proj Effect.
     |               |                   | (roadhog scrap typically scales differently than firestrike, but BMPW fixes that)
[5]  | VisibleTo     | (Player|Player[]) | 
[6]  | FriendlyTo    | (Player|Player[]) | 
[7]  | StartPosition | Vector            | 
[8]  | Direction     | Vector            | 
[9]  | Speed         | Number            | 
[10] | Gravity       | Vector            | *must be a vector (not null!), or type errors will break the projectile.
[11] | Targets       | Player[]          | an array of players to try for collision.
[12] | Radius        | Number            | size is universal/normalized, like in VisualRadius.
[13] | Lifetime      | Number            | in seconds.
[14] | SaveDataTicks | Number            | save this projectiles ProjData for this number of ticks (capped internally at ~600).
     |               |                   | i.e., ProjState wont transition from ProjState.Inactive -> ProjState.Unsafe for <SaveDataTicks> ticks
[15] | _TimeOfCall   | Number            | internal, set to null or exclude index!
```
[View the ProjFX page here](https://github.com/Blockerman101/blockermans-projectile-workshop/wiki/ProjFX).