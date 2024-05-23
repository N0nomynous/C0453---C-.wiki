# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
6. Outputs the WHO (World Health Organisation) weight status as illustrated below

| Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
4. Allows users a choice of imperial units or metric units        
**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres
5. Calculates and displays their BMI value in imperial or metric.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.
9. Outputs error message when an invalid number is entered
10. Outputs an error message when an invalid choice is entered

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
11. A Mobile Phone App version of the calculator or
12. Adding adjustments for BAME, and Children

## Design
### UML Activity Diagram
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/4dbfad98-6b4e-4ff9-a085-c21b70e0a226)

### UML Class Diagram
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/29cff90e-7ce5-4bbb-8e4b-82e98db4c13d)

## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace this example console screen shot*    

![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/b1761f72-2624-4b8f-a6b8-3c5280edbbc2)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/c5797e0b-8b78-4106-8886-4a9f118f25d9)

### Web Screen Shots 
*Please replace or remove these web example screen shots*    

<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Input.jpg" width="400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Menu.jpg" width=400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Output.jpg" width=400" />     
    
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 | 17 | Successful |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 | 18 | Successful |
| 03 | Normal weight | height = 1.7, weight = 60 | BMI = 18 | 18 | Successful |
| 04 | Normal weight | height = 1.6, weight = 62 | BMI = 24.22 | 24.22 | Successful |
| 05 | Overweight | height = 1.6, weight = 70 | BMI = 27.34 | 27.34 | Successful |
| 06 | Overweight | height = 1.67, weight = 72 | BMI = 25.82 | 25.82 | Successful |
| 07 | Obese Class I | height = 1.6, weight = 78 | BMI = 30.47 | 30.47 | Successful |
| 08 | Obese Class I | height = 1.5, weight = 77 | BMI = 34.22 | 34.22 | Successful |
| 09 | Obese Class 2| height = 1.5, weight = 88 | BMI = 39.11 | 39.11 | Successful |
| 10 | Obese Class 2 | height = 1.65, weight = 99 | BMI = 36.36 | 36.36 | Successful |
| 11 | Obese Class 3 | height = 1.7, weight = 120 | BMI = 41.52 | 41.52 | Successful |
| 12 | Obese Class 3 | height = 1.8, weight = 133 | BMI = 41.05 | 41.05 | Successful |

![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/83042c46-9d4b-4099-b23f-7de192b8c7b5)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/6458623e-160b-4a03-9ea8-91da2137790d)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/83c97b41-cbeb-4389-9154-3c4a0a64b386)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/ef983608-0e50-4b87-9a00-a4e327d5367b)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/6dd3da97-31a4-4ff1-be91-85699f275219)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/a3b788fa-aff6-4c01-a048-375eafcbb7f4)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/d273d1bc-017b-413a-a8b4-9b0713bbe303)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/fec037a9-1a9f-4c66-8fc5-a70b811fe8d3)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/83bce50a-0031-488b-b743-a96e7be6378a)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/7e556dee-c1f2-4a06-b885-dfcf518d688e)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/b136c08d-7416-4f82-9dd6-0b3cfdfb6cc2)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/b8da97d4-d8d5-438b-82df-c3b5a1a3a1d2)



*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Program should display more detail about the user
2. Calculate more accurately
3. define custom BMI to suit the users needs
4. save feature
5. better gui