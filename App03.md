# App03: Grade Calculator
## Description
This app allows the user to enter students and their marks to calculate their grades. They can then also display all the students with their marks and their grades, display the average, minimum and maximum marks, and display a grade profile.

## Features 
This app allows you to:

* Enter a students name and their grade, and calculate their grade
* Display of list of students with their marks and grades
* Display the average, minimum and maximum mark of the students
* Display a grade profile showing what percentage of students got what grades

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
### Exit App
![Exit App](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App01/Exit.png)

### Black Box Testing
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Grade Calculator | mark = 95 | A | A | ok |
| 02 | Grade Calculator | mark = 85 | A | A | ok |
| 03 | Grade Calculator | mark = 75 | A | A | ok |
| 04 | Grade Calculator | mark = 65 | B | B | ok |
| 05 | Grade Calculator | mark = 55 | C | C | ok |
| 06 | Grade Calculator | mark = 45 | D | D | ok |
| 06 | Grade Calculator | mark = 45 | D | D | ok |

## Evaluation
1. The app will crash if letters or symbols are entered when entering the distance
2. The app can only convert between three units
3. I could improve the app by adding an option to convert to multiple different units at the same time