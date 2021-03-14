# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.
## Features
1. Output a heading and a introduction explaining the application
1. Allow the use a choice of imperial (weight in stones and pounds, height in feet and inches) or metric units (weight in Kg, and height in metres)
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below
5. Displays a message explaining to BAME groups their extra risks.
6. A Mobile Phone App version of the calculator

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |
## Design
### UML Activity Diagram
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02_ActivityDiagram.jpg)
### UML Class Diagram (10 Marks)
![Class Diagram](https://github.com/hakeel-khan/ConsoleApps15-NEW/blob/master/ConsoleAppProject/Images/BMI%20Calculator%20Diagram.JPG)
## Testing
### Console Screen Shots (12 Marks)
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace these examples*    
![BMI Calculator](https://github.com/hakeel-khan/ConsoleApps15-NEW/blob/master/ConsoleAppProject/Images/BMI.JPG)    
### Web Screen Shots (12 Marks)
*Please replace these examples*    

<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Input.jpg" width="400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Menu.jpg" width=400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Output.jpg" width=400" />     
    
### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)
### Black Box **OR** Unit Tests (48 Marks)
*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Imperial | stones = 0 pounds = 2 feet = 2 inches = 2 | BMI result 2.44/ you are underweight | BMI result 1/ you are underweight | ok |
| 02 | Imperial| stones = 0 pounds = 8 feet = 7 inches = 3  | BMI result 0.74/ you are underweight | BMI result 0.74/ you are underweight | ok |
| 03 | Imperial| stones = 3 pounds = 5 feet = 3 inches = 2  | BMI result 22.88/ you are Normal | BMI result 22.88/ you are Normal | ok |
| 04 | Imperial| stones = 3 pounds = 5 feet = 3 inches = 3  | BMI result 21.72/ you are Normal | BMI result 21.72/ you are Normal | ok |
| 05 | Imperial| stones = 4 pounds = 2 feet = 3 inches = 3  | BMI result 26.81/ you are overweight | BMI result 26.81/ you are overweight | ok |
| 06 | Imperial| stones = 8 pounds = 5 feet = 4 inches = 5  | BMI result 29.28 / you are overweight| BMI result 29.28 / you are overweight| ok |
| 07 | Imperial| stones = 8 pounds = 7 feet = 4 inches = 3  | BMI result 32.16/ you are Obese Class I | BMI result 32.16/ you are Obese Class I | ok |
| 08 | Imperial| stones = 9 pounds = 8 feet = 4 inches = 7  | BMI result 31.14/ you are Obese Class I | BMI result 31.14/ you are Obese Class I | ok |
| 09 | Imperial| stones = 9 pounds = 10 feet = 4 inches = 3  | BMI result 36.76/ you are Obese Class II| BMI result 36.76/ you are Obese Class II| ok |
| 10 | Imperial| stones = 10 pounds = 11 feet = 4 inches = 5  | BMI result 37.79/ you are Obese Class II| BMI result 37.79/ you are Obese Class II| ok |
| 11 | Imperial| stones = 14 pounds = 34 feet = 3 inches = 4  | BMI result 99.3/ you are Obese Class III | BMI result 99.3/ you are Obese Class III| ok |
| 12 | Imperial| stones = 15 pounds = 16 feet = 7 inches = 3  | BMI result 0.74/ you are Obese Class III | BMI result 0.74/ you are Obese Class III| ok |
| 13 | Metric | kg = 2 metres = 2 | BMI result 0.5/ you are underweight | BMI result 0.5/ you are underweight | ok |
| 14 | Metric | kg = 3 metres = 4 | BMI result 0.19/ you are underweight | BMI result 0.19/ you are underweight | ok |
| 15 | Metric | kg = 90 metres = 2 | BMI result 22.5/ you are Normal | BMI result 22.5/ you are Normal | ok |
| 16 | Metric | kg = 200 metres = 3 | BMI result 22.22/ you are Normal | BMI result 22.22/ you are Normal| ok |
| 17 | Metric | kg = 115 metres = 2 | BMI result 28.75/ you are Overweight| BMI result 28.75/ you are Overweight| ok |
| 18 | Metric | kg = 110 metres = 2 | BMI result 27.5/ you are Overweight| BMI result 27.5/ you are Overweight| ok |
| 19 | Metric | kg = 270 metres = 3 | BMI result 30/ you are Obese Class I| BMI result 30/ you are Obese Class I	| ok |
| 20 | Metric | kg = 290 metres = 3 | BMI result 32.22/ you are Obese Class I| BMI result 32.22/ you are Obese Class I	| ok |
| 21 | Metric | kg = 330 metres = 3 | BMI result 36.67/ you are Obese Class II| BMI result 36.67/ you are Obese Class II| ok |
| 22 | Metric | kg = 340 metres = 3 | BMI result 37.78/ you are Obese Class II| BMI result 37.78/ you are Obese Class II| ok |
| 23 | Metric | kg = 300 metres = 2 | BMI result 75/ you are Obese Class III| BMI result 75/ you are Obese Class III| ok |
| 24 | Metric | kg = 390 metres = 3| BMI result 43.33 / you are Obese Class III| BMI result 43.33 / you are Obese Class III| ok |


## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation