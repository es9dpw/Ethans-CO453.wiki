# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## Features 
This app allows you to:

* Enter whether you would like to convert from miles, metres or feet
* Enter whether you would like to convert to miles, metres or feet
* Enter the distance in your given unit
* Convert that distance to a given unit and display it back

## UML Design
### Activity Diagram
![Activity Diagram](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App01/UML_Design.png)

## Testing Screen Shots
### App Start
![App Start](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App01/Initial.png)
### After From unit
![After From unit](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App01/After_From.png)
### After To Unit
![After To Unit](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App01/After_To.png)
### Miles To Metres
![Miles To Metres](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App01/Miles_To_Metres.png)
### Miles To Feet
![Miles To Feet](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App01/Miles_To_Feet.png)
### Metres To Miles
![Metres To Miles](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App01/Metres_To_Miles.png)
### Metres To Feet
![Metres To Feet](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App01/Metres_To_Feet.png)
### Feet To Miles
![Feet To Miles](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App01/Feet_To_Miles.png)
### Feet To Metres
![Feet To Metres](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App01/Feet_To_Metres.png)
### Invalid From Unit
![Invalid From Unit](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App01/Invalid_From.png)
### Invalid To Unit
![Invalid To Unit](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App01/Invalid_To.png)
### Exit Program
![Exit Program](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App01/Exit.png)

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2.0 | 10560 |  | |
| 02 | Feet to Miles | feet = 10560 | 2.0 |  | |
| 03 | Miles to Metres | metres = 2.0 | 3218.69 |  | |
| 04 | Metres to Miles | metres = 3218.69 | 2.0 |  | |
| 05 | Metres to Feet | metres = 2.0 | 6.56168 |  | |
| 06 | Feet to Metres | feet = 6.56168 | 2.0 |  | |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat|  | |
| 02 | Invalid distance | miles = -50 | Error Message & repeat |  | |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat |  | |

## Evaluation
1. The app will crash if letters or symbols are entered when entering the distance
2. The app can only convert between three units
3. I could improve the app by adding an option to convert to multiple different units at the same time