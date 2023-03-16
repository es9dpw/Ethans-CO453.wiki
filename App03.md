# App03: Grade Calculator
## Description
This app allows the user to enter students and their marks to calculate their grades. They can then also display all the students with their marks and their grades, display the average, minimum and maximum marks, and display a grade profile.

## Features 
This app allows you to:

* Enter a students name and their mark, and calculate their grade
* Display of list of students with their marks and grades
* Display the average, minimum and maximum marks of the students
* Display a grade profile showing what percentage of students got what grades

## UML Design
### Activity Diagram
![Activity Diagram](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App03/UML_Design.png)

## Testing Screen Shots
### App Start
![App Start](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App03/App_Start.png)
### Menu Choice 1
![After Menu Choice 1](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App03/After_1.png)
### After Student Name
![After Student Name](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App03/After_Student.png)
### Grade A
![Grade A](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App03/Grade_A.png)
### Grade B
![Grade B](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App03/Grade_B.png)
### Grade C
![Grade C](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App03/Grade_C.png)
### Grade D
![Grade D](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App03/Grade_D.png)
### Grade F
![Grade F](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App03/Grade_F.png)
### Menu Choice 2 Before Adding A New Student
![Menu Choice 2 Before Adding A New Student](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App03/Before_New_Student.png)
### Menu Choice 2 After Adding A New Student
![Menu Choice 2 After Adding A New Student](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App03/After_New_Student.png)
### Menu Choice 3
![Menu Choice 3](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App03/After_3.png)
### Menu Choice 4
![Menu Choice 4](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App03/After_4.png)
### Menu Choice 2, 3 And 4 Before Entering Student Marks
![Menu Choice 2 Before Entering Student Marks](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App03/Early_2.png)

![Menu Choice 3 Before Entering Student Marks](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App03/Early_3.png)

![Menu Choice 4 Before Entering Student Marks](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App03/Early_4.png)
### Exit App
![Exit App](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App03/After_5.png)

### Black Box Testing
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Menu | menu choice = 1 | Enter student data | Enter student data | ok |
| 02 | Grade Calculator | mark = 95 | A | A | ok |
| 03 | Grade Calculator | mark = 85 | A | A | ok |
| 04 | Grade Calculator | mark = 75 | A | A | ok |
| 05 | Grade Calculator | mark = 65 | B | B | ok |
| 06 | Grade Calculator | mark = 55 | C | C | ok |
| 07 | Grade Calculator | mark = 45 | D | D | ok |
| 08 | Grade Calculator | mark = 35 | F | F | ok |
| 09 | Grade Calculator | mark = 25 | F | F | ok |
| 10 | Grade Calculator | mark = 15 | F | F | ok |
| 11 | Grade Calculator | mark = 5 | F | F | ok |
| 12 | Menu | menu choice = 2 | Display student list | Display student list | ok |
| 13 | Menu | menu choice = 3 | Display average, minimum and maximum marks | Display average, minimum and maximum marks | ok |
| 14 | Menu | menu choice = 4 | Display grade profile | Display grade profile | ok |
| 15 | Menu | menu choice = 5 | Exit App | Exit App | ok |
| 16 | Menu | menu choice = 7 | Error | Error | ok |

## Evaluation
1. The app will crash if letters or symbols are entered for marks
2. I could display the grade profile as a pie chart