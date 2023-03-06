# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Features 
This app allows you to:

* Enter whether you would like to use the metric or imperial system
* Enter your height in your chosen unit system
* Enter your weight in your chosen unit system
* Calculate your BMI and display it and which BMI category you fit into

## UML Design
### Activity Diagram
![Activity Diagram](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App02/UML_Design.png)

## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace this example console screen shot*    

![BMI Calculator](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Console-BMI.jpg)    
    
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 |  |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |

*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Evaluation
1. The app will crash if letters or symbols are entered when entering the height and weight when using the metric system
2. The app will crash if the height and weight are not entered in the correct format when using the imperial system
3. I could improve the app by adding adjustments for BAME and children