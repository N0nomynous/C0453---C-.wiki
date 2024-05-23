# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements 
### Basic Features (45%)
The application should:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
5. Input a distance in feet and convert it to miles     
6. Input a distance in miles and convert it to metres     

The input and output should accept numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

 7. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
 8. Prompt the user to select which unit to convert to (Miles, feet or Metres)
 9. Convert the from distance entered into the to distance using the selected units.
10. Output the distance in the to distance units.     
11. Output an error message when an invalid distance is entered
12. Output an error message when an invalid unit choice is entered

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

13. A Mobile Phone App version of the distance converter or
14. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/5e0bff5c-96d9-4c1f-973e-1e7e1c1b2310)

### Activity Diagram
*The student should replace this diagram with their own activity or use case diagram using a different colour other than blue.*
![Screenshot 2024-05-03 094157](https://github.com/N0nomynous/C0453---C-/assets/145754875/89de5145-7439-4772-a896-4fbbcf37c33c)

### Class Diagram
*The student should add a Class diagram of their completed App01 here*

## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data
*The student must replace this screen shot with a similar one containing their name.*

![Screen Shot](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01%203%20Conversion.png)
### Screen Shot 2 
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.

![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/3b9d8ed0-b94b-42ce-9120-4b64f5f8f800)

### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.

![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/c6f0813f-d0f7-4d08-8eda-ad5c68570788)

### Screen Shot 4
Screen shots showing that the outstanding features are working

#### App 1

![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/95046efd-b9f1-486f-8f70-63aed8196fad)

#### App 2

![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/6cd837a4-4528-4fe2-aada-d48a0d28b970)

#### App 3

![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/abdbabe7-35af-4883-967f-820d9d78e117)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/26741e44-c586-4b5d-80ce-aeea1bf8fd60)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/d57f66ea-73ab-484f-9a14-4ffc886325e7)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/74feb95e-120e-4495-9b9a-8dc5eb34eb3f)

#### App 4

![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/4b3d4abc-9e60-4549-a8bc-192418d0e642)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/3947303e-507d-45b4-bb53-382fef053d4c)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/874ce4dc-c92a-4b21-b2c0-9eae1216328c)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/4d059991-be1f-4f33-b344-da0ccfa4b406)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/20cad547-bed7-4ac3-a8d7-e2de8d14c63e)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/7224a632-3455-44a7-9f5d-787c1df6970b)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/0c44e69a-f1db-4fbe-acc9-dd85c2bdccc4)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/881b0c0d-c086-4c11-bef7-7bfa8384f27c)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/3f978dec-b985-4e4c-a8df-41daa174ab5b)


## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/37b072c7-d7a7-4af3-ae03-e4e2ad2e547d)

*This screen shot needs replacing by the students own unit testing*

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2.0 | 10560 | 10560 | Test has been successful |
| 02 | Miles to Feet | miles = 4.0 | 21120 | 21120 | Test has been successful |
| 03 | Feet to Miles | feet = 10560 | 2.0 | 2.0 | Test has been successful |
| 04 | Feet to Miles | feet = 32211 | 6.1 | 6.1 | Test has been successful |
| 05 | Miles to Metres | metres = 12 | 19312.08 | 19312.08 | Test has been successful |
| 06 | Miles to Metres | metres = 4.0 | 6437.36 | 6437.36 | Test has been successful |
| 07 | Metres to Miles | metres = 7655.98 | 4.76 | 4.76 | Test has been successful |
| 08 | Metres to Miles | metres = 3218.69 | 2.0 | 2.0 | Test has been successful |
| 09 | Metres to Feet | metres = 22 | 72.18 | 72.18 | Test has been successful |
| 10 | Metres to Feet | metres = 1.0 | 3.28 | 3.28 | Test has been successful |
| 11 | Feet to Metres | feet = 6.56168 | 2.0 | 2.0 | Test has been successful |
| 12 | Feet to Metres | feet = 3.3 | 1.01 | 1.01 | Test has been successful |

![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/d9732065-0e5f-40ae-ab9d-aee63f488cfa)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/897eb9fd-f829-49e7-b87b-514ac2b5996d)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/6cf53f19-39cd-4dd0-b7e6-fcab12d66d62)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/8fe0d6ff-8091-4afc-aa20-21d3fef7400a)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/2606021f-9fc5-4a05-989d-68278258d0b1)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/8e07b379-f4d0-4de1-98fc-18d09ca2f5b7)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/fb6e21df-042e-44a5-8f66-a5c4bee48712)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/67ddc17d-02fe-452e-a9e6-9f2e248d65c3)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/b69bd650-d490-4b95-a7e6-09774041d8fd)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/f28cf775-f635-4452-8c1e-de5e7f8db606)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/10e8a0be-44ab-4c86-8a7e-dedd74c5d2a0)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/33b099ef-c510-4cf4-8c28-666d2ddb36bb)




### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat| "Invalid Input! Please enter a valid number" | Test has been completed successfully |
| 02 | Invalid distance | miles = -50 | Error Message & repeat | "Invalid Input! Please enter a valid number" | Test has been completed successfully |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat | "Invalid Input! Please enter a valid number" | Test has been completed successfully |

#### Invalid Test 1 & 2
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/5c1139f6-be66-4e56-b86c-c2428a53d61c)

#### Invalid Test 3
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/11c88c14-74f8-4705-a4a7-12bfe0037e5b)

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. One improvement could be a better User-interface.
2. One improvement could be to add more units to converter. 
3. One improvement could be that the program could potentially be able to calculate multiple units simultaneously.
4. One improvement could be to add an option at the end where it asks the user if he wants to convert again.
5. This App does not have a Web Version.