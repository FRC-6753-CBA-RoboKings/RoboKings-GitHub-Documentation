# Template.java
> Documentation for parameters for src/main/Template.java

| Parameter | Value | Unit(s) | Purpose | Reason Chosen |
| --- | --- | --- | --- | --- |
| autonDriveSpeed | 0.99 | Percentage of autonMaxDriveSpeed | Sets the max drivetrain speed for PathPlanner robot auton | 0.99 instead of 1.00 prevents potential edge cases if the value weren't allowed to be greater than OR equal to 1 | 
| maxAutonDriveSpeed | 4.5 | meters/second | Sets the max speed for PathPlanner robot auton | Ensures we can have different speeds for different auton sections if the percent error of navigation is too high when it is navigating complex paths | 