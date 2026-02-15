# 📜 BwBEX Functions
> If it helps, you can also mess with some of the internal values inside of each function to help better tune the effect.

## `:vibrate(dictionary, threshold)`

| Parameter  | Description                                                                                                                                       |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| dictionary | `table` A dictionary of contents describing what parts to vibrate and how intensely they should be affected                                       |
| threshold  | `number` A percentage (number from 0 to 1) of the inflation meter that must be filled before this effect becomes noticable. Default is 0.6 (60%). |

**Example of dictionary layout:**
```lua
local Parts = {
    [2] = { -- intensity, parts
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
## `:float(model, threshold, intensity, offset)`

| Parameter | Description                                                                                                                                                               |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| model     | `modelpart` A model part on your model that should correspond to the *root* of the model, so that the entire model is rendered floating.                                  |
| threshold | `number` A percentage (number from 0 to 1) of the inflation meter that must be filled before this effect becomes noticable. Default is 0.2 (20%).                         |
| intensity | `number` A value that determines how intense this effect appears. Default is 1.                                                                                           |
| offset    | `number` A value to determine the original offset of your model. This will help you keep the model from clipping into the floor when this module is active! Default is 0. |

[Demonstration](https://github.com/user-attachments/assets/bfb45fc9-bbfd-405d-bc27-9d8e1d88f38c)
## `.smoothInflate:new(anim, smoothing)`

| Parameter | Description                                                                                                                                           |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| anim      | `Animation` An animation on your model that best corresponds to an inflation value that should be linked to the NBT inflation values provided by BwB. |
| smoothing | `number` A smoothing value for the inflation animation. Be sure to provide this!                                                                      |

This function also possesses attributes!!

| Parameter                  | Description                                                                                           |
| -------------------------- | ----------------------------------------------------------------------------------------------------- |
| `smoothInflate.targetTime` | `number` The internal target time on the provide animation that needs to be reached by this function. |
| `smoothInflate.anim`       | `Animation` The animation you gave to this function.                                                  |

[Demonstration](https://github.com/user-attachments/assets/7306866f-c419-49a3-887f-08c1456ce674)