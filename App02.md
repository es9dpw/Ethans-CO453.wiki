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

### Black Box Testing Metric
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 | 17.23076923076923 | ok |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 | 17.836686390532545 | ok |
| 03 | Normal min | height = 1.625, weight = 50.0 | BMI = 18 | 18.93491124260355 | ok |
| 04 | Normal max | height = 1.625, weight = 65.9 | BMI = 24 | 24.95621301775148 | ok |
| 05 | Overweight min | height = 1.625, weight = 68.2 | BMI = 25 | 25.827218934911244 | ok |
| 06 | Overweight max | height = 1.625, weight = 77.3 | BMI = 29 | 29.27337278106509 | ok |
| 07 | Obese min | height = 1.524, weight = 70.5 | BMI = 30 | 30.354227375121415 | ok |
| 08 | Obese max | height = 1.524, weight = 90.9 | BMI = 39 | 39.13757827515655 | ok |
| 09 | Extremely Obese min | height = 1.524, weight = 93.2 | BMI = 40 | 40.127858033493844 | ok |
| 10 | Extremely Obese max | height = 1.524, weight = 97.7 | BMI = 42 | 42.06536190850159 | ok |

### Black Box Testing Imperial
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 5'4", weight = 100 | BMI = 17 | 17.1630859375 | ok |
| 02 | Underweight max | height = 5'4", weight = 105 | BMI = 18 | 18.021240234375 | ok |
| 03 | Normal min | height = 5'4", weight = 110 | BMI = 18 | 18.87939453125 | ok |
| 04 | Normal max | height = 5'4", weight = 145 | BMI = 24 | 24.886474609375 | ok |
| 05 | Overweight min | height = 5'4", weight = 150 | BMI = 25 | 25.74462890625 | ok |
| 06 | Overweight max | height = 5'4", weight = 170 | BMI = 29 | 29.17724609375 | ok |
| 07 | Obese min | height = 5'0", weight = 155 | BMI = 30 | 30.268055555555556 | ok |
| 08 | Obese max | height = 5'0", weight = 200 | BMI = 39 | 39.05555555555556 | ok |
| 09 | Extremely Obese min | height = 5'0", weight = 205 | BMI = 40 | 40.03194444444444 | ok |
| 10 | Extremely Obese max | height = 5'0", weight = 215 | BMI = 42 | 41.984722222222224 | ok |

## Evaluation
1. The app will crash if letters or symbols are entered when entering the height and weight when using the metric system
2. The app will crash if the height and weight are not entered in the correct format when using the imperial system
3. I could improve the app by adding adjustments for BAME and children