# 📜 BwBEX Functions
> If it helps, you can also mess with some of the internal values inside of each function to help better tune the effect.

## `:vibrate(dictionary, threshold)`
Causes the parts in a specified dictionary to vibrate granularly, starting at the specified threshold. Higher inflation = more vibration.

| Parameter  | Description                                                                                                                                       |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| dictionary | `table` A dictionary of contents describing what parts to vibrate and how intensely they should be affected                                       |
| threshold  | `number` A percentage (number from 0 to 1) of the inflation meter that must be filled before this effect becomes noticable. Default is 0.6 (60%). |

**Example of dictionary layout:**
```lua
local Parts = {
    [2] = { -- intensity = {parts}
        modelpaths.HighBelly,
        modelpaths.MidBelly,
        modelpaths.LowBelly,
    },
    [0.5] = {
        modelpaths.Butt
    },
    [1] = {
        modelpaths.Head.BloatFeatures.RightMawCheek,
        modelpaths.Head.BloatFeatures.LeftMawCheek,
    }
}
```

[Demonstration](https://github.com/user-attachments/assets/f51149d3-1f28-46d6-98f6-6dc4df056ab8)
## `:float(model, blacklist, threshold, intensity, offset)`
Causes your body to start floating at the specified threshold.

| Parameter | Description                                                                                                                                                               |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| model     | `modelpart` A model part on your model that should correspond to the *root* of the model, so that the entire model is rendered floating.                                  |
| blacklist | `boolean` A true/false statement that asks if the effect blacklist should be referenced. If you have the juiced or waterlogged effects, you won't float.                  |
| threshold | `number` A percentage (number from 0 to 1) of the inflation meter that must be filled before this effect becomes noticable. Default is 0.2 (20%).                         |
| intensity | `number` A value that determines how intense this effect appears. Default is 1.                                                                                           |
| offset    | `number` A value to determine the original offset of your model. This will help you keep the model from clipping into the floor when this module is active! Default is 0. |

[Demonstration](https://github.com/user-attachments/assets/bfb45fc9-bbfd-405d-bc27-9d8e1d88f38c)
## `.smoothInflate:new(anim, smoothing)`
Smooths out the inflation animation of your model using the specified smoothing value.

| Parameter | Description                                                                              |
| --------- | ---------------------------------------------------------------------------------------- |
| anim      | `Animation` The inflation animation of your model.                                       |
| smoothing | `number` A smoothing value for the inflation animation. *Lower = more immediate effect.* |

This function also possesses attributes!!

| Parameter                  | Description                                                                                           |
| -------------------------- | ----------------------------------------------------------------------------------------------------- |
| `smoothInflate.targetTime` | `number` The internal target time on the provided animation that needs to be reached by this function. |
| `smoothInflate.anim`       | `Animation` The animation you gave to this function.                                                  |

[Demonstration](https://github.com/user-attachments/assets/7306866f-c419-49a3-887f-08c1456ce674)

## `.scraps:new(model, scraps, threshold)`
**Requires [Confetti](https://github.com/Manuel-3/figura-scripts/tree/main/src/confetti) somewhere in your model!**
Particle logic cloned from the original Honest John model. Causes your body to explode into scraps on death following the provided threshold!

| **Parameter** | **Description**                                                                                                                                  |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| model         | `ModelPart OR table` The path to the primary player model (or otherwise, all models that must be temporarily hidden) while dead.                                |
| scraps        | `ModelPart` The path to your SCRAPS model. Check out Honest John for a proper format.                                                            |
| threshold     | `number` A percentage (number from 0 to 1) of the inflation meter that must be filled before death causes scraps to spawn. Default is 0.5 (50%). |

No demonstration available

## `.pressureLink:new(threshold, linkFunc)`
Runs the provided function every world tick so long as your inflation value is around or above the specified threshold of the meter.

| **Parameter** | **Description**                                                                                                                           |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| threshold     | `number` A percentage (number from 0 to 1) of the inflation meter that must be filled before this function starts firing. **No default.** |
| linkFunc      | `function` A function you want to run on every WORLD tick                                                                                 |

No demonstration available