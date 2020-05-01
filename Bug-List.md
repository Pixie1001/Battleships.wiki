# DEFUNCT! Do not use.
## Use the issue tracker for new bugs. The issues below have been moved already; this document is kept only for posterity.
***

Below is a list of bugs found in the prototype's codebase alongside the team's recommended action.

### ERROR 1
**Description:** Selecting the easy difficulty will instead set the AI difficulty to hard.

**Location:** GameController.vb, line 79

**Recommended Action:** A new class called AIEasyPlayer should be created, with impaired strategy compared to AIMediumPlayer, and assigned to the _ai variable.

### ERROR 2
**Description:** During the deployment screen, ship placement is offset, causing the ship to appear 3 grid spaces below where the player clicked.

**Location:** DeploymentController.vb, line 68

**Recommended Action:** When calculating the input for Math.Floor, FIELD-TOP should be subtracted from mouse.Y.

### ERROR 3
**Description:** The up-down button doesn’t respond when click.

**Location:** DeploymentController.vb, line 92

**Recommended Action:** The variable _currentDirection should be set to equal Direction.UpDown instead of Direction.LeftRight.

### ERROR 4
**Description:** Ships appear offset to the right during deployment.

**Location:** UtilityFunctions.vb, lines 151-152

**Recommended Action:** Both the rowTop and colLeft variables should have their totals reduced by 2 in order to offset the problem. This seems to lead to the ships to appearing slightly too far forward, so it might be recommended to alter these offsets based on the ship’s orientation (specifically by only altering the colLeft value for vertical ships and vice versa) rather than making a static change, pending review of new results.

### ERROR 5
**Description:** When up-down is selected, ships are oriented from their tip instead of their base, like they are when placed horizontally.

**Location:** SeaGrid.vb, line 142 and UtilityFunctions.vb, line 151

**Recommended Action:** The line at SeaGrid.vb should be changed to subtract the dRow instead of adding it. This will alter how the ship is tracked by the game’s internal logic.
The section of code in UtilityFunctions.vb should be altered to check if the current ship’s direction is vertical. If the check returns true, rowTop’s value should be reduced by (s.Size - 1) * (cellGap + cellHeight) for that loop. This will ensure the ship is drawn in the correct position in the UI.
