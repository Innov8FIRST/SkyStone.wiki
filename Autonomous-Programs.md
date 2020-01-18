## Starting from Loading Zone

**blueNoBase:**
* Checks if the Skystone is the first, second, or third block
     - moves right along the row of stones
* Picks up the Skystone (or the third stone in line)
* Turns left and drives into the building zone
* Deposits Skystone in the building zone
* Drives back to park under the bridge

**straightRight**
* Goes straight 28" 
* turns -90 degrees
* Goes straight 30"

**straightLeft**
* Goes straight 28" 
* turns 90 degrees
* Goes straight 30"
**redNoBase:**
* Checks if the Skystone is the first, second, or third block
     - moves left along the row of stones
* Picks up the Skystone (or the third stone in line)
* Turns right and drives into the building zone
* Deposits Skystone in the building zone
* Drives back to park under the bridge

**blueFull:**
* Checks if the Skystone is the first, second, or third block
     - moves right along the row of stones
* Picks up the Skystone (or the third stone in line)
* Turns left and drives into the building zone
* Assuming the foundation has not been moved, the robot will drop the Skystone on the foundation
* Moves foundation to the corner
     - pulls/pushes it to the left
* Drives back to park under bridge

**redFull:**
* Checks if the Skystone is the first, second, or third block
     - moves left along the row of stones
* Picks up the Skystone (or the third stone in line)
* Turns right and drives into the building zone
* Assuming the foundation has not been moved, the robot will drop the Skystone on the foundation
* Moves foundation to the corner
     - pulls/pushes it to the right
* Drives back to park under bridge

**blueFull2:**
* Checks if the Skystone is the first, second, or third block
* Picks up the Skystone (or the third stone in line)
* Turns left and drives into the building zone
* Assuming the foundation is already in corner, the robot will drop the Skystone on the foundation
     - moves left before depositing stone
* Drives back to park under bridge

**redFull2:**
* Checks if the Skystone is the first, second, or third block
* Picks up the Skystone (or the third stone in line)
* Turns right and drives into the building zone
* Assuming the foundation is already in corner, the robot will drop the Skystone on the foundation
     - moves right before depositing stone
* Drives back to park under bridge

## Starting from anywhere

**autoSimple:**
* drives straight to park under the bridge

## Starting from Building Zone

**blueBaseOnly:**
* Drives forward to be next to foundation
* Grabs foundation with baseMover
* Pulls foundation backward into corner
* Moves right until on the line

**redBaseOnly:**
* Drives forward to be next to foundation
* Grabs foundation with baseMover
* Pulls foundation backward into corner
* Moves left until on the line