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

## Testing Screen Shots
### App Start
![App Start](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App02/Initial.png) 
### After Imperial Chosen
![After Imperial Chosen](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App02/After_Imperial.png)
### After Imperial Height
![After Imperial Height](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App02/After_Inches.png) 
### After Imperial Weight & Underweight BMI
![After Imperial Weight & Underweight BMI](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App02/Underweight_BMI.png)
### After Metric Chosen
![After Metric Chosen](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App02/After_Metric.png)
### After Metric Height
![After Metric Height](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App02/After_Metres.png) 
### After Metric Weight & Normal BMI
![After Metric Weight & Normal BMI](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App02/Normal_BMI.png)
### Overweight BMI
![Overweight BMI](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App02/Overweight_BMI.png)
### Obese Class I BMI
![Obese Class I BMI](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App02/Obese1_BMI.png)
### Obese Class II BMI
![Obese Class II BMI](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App02/Obese2_BMI.png)
### Obese Class III BMI
![Obese Class III BMI](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App02/Obese3_BMI.png)
### Invalid Unit System Choice
![Invalid Unit System Choice](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App02/Invalid_Option.png)
### Exit App
![Exit App](https://github.com/es9dpw/Ethans-CO453/blob/master/Screenshots/App02/Exit.png)
    
### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box Testing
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