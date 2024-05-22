# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

[2022 Example of Partial Refactor](https://github.com/BNU-CO453/ConsoleAppAnswer)    
[Friday 24/03 2023 Example Refactor](https://github.com/BNU-CO453/FridayApps/tree/13Clock)    


You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Basic Features
The application must be re-factored to use inheritance in order to avoid unecessary code duplication as shown in the class diagram.

The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with likes
4. Use inheritance for all posts
## Advanced Features
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Outstanding Features
9. Web Version or Web Front End
10. Save posts in a database
## Design
### UML: Use Case Diagram 
*to be replaced by the student*      
[Example Use Case Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Diagrams/App04%20UseCaseDiagram.pdf)

### UML: Class Diagram
*to be replaced by the student*      
![Class Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Inheritance.jpg)

## Testing
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/9ff31f49-4a3c-4ffd-8764-1bbfab28a9c6)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/be8a5346-9ea4-463c-b488-21b7432ccd61)

![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/bb25b436-998b-4d4a-ae9a-715dc3c5638d)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/0562c2e3-3691-407b-9793-3b4f00931ad5)

![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/e43c5d8f-615e-4db1-9cfc-9ceb603fb01e)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/5c77aef6-bc2a-4673-ac4e-867f90b568b1)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/023fd2d5-c4fb-4063-ba8e-189639783c8f)

![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/d5bd7f11-3061-4583-82d7-7edfc08addb0)

![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/f14e753b-8cb0-42a2-8084-04c7cb1c5eb5)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/caa38f97-e0f4-433e-9b89-eb93fb474770)
![image](https://github.com/N0nomynous/C0453---C-/assets/145754875/f7ebcae5-e47e-42a4-86cb-dae28282982d)


### Black Box Testing
*NONE*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. There could be a features asking the user to input another comment if he wants
2. more file formats could be supported
3. emoji support can be considered for reaction
4. notifications for post owners would be a very good addition
5. be able to post or comment multiple things simultaneously

