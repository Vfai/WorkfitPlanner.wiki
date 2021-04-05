# Welcome to the WorkfitPlanner wiki!
Overview of Project 
	
Many people don’t exercise every day or even once a week. One in four people don’t engage in physical activity, putting such individuals at a possible health risk (Molina, 2018). Individuals don’t understand the importance of exercising and the positive effects it has on your body. The other issue people struggle with is knowing what exercises to do and how to accomplish their workout goals such as losing weight from working out. Fitness goals can be hard to accomplish if an individual is unsure how to meet that goal. To assist users with this issue the WorkFit website is a free application made to help users plan their weekly workouts. The users will be able to record information such as exercises, calorie count, and other important information that will be utilized to help the user meet their workout goals. The application’s simple design will allow users to create and customize their workout plans. 

For this project, Major technologies include:
* Java: version 11
* IDE Visual Studio Code version: 1.50.1
* MongoDB Atlas: version 4.2.10
* Spring Boot: version 2.3.4
* AWS: version 2
* Heroku: version 1
* Maven version: 4.0.0
* React: 17.0.1
* NodeJS: version 12.19.0
* NPM: version 6.14.8

    The applications are deployed on two different cloud services. React is deployed on AWS and Spring Boot is on Heroku. Best practices that were utilized in the project were logging and global expectations in spring boot. Logging helped when deploying the applications to cloud services because it made locating the errors easier. To manage, the code changes both applications when deploying were creating using the build pipelines that the applications offered. By doing so it made git commits easier to manage when deploying the applications. DevOps principle applied is continuous testing. Through the process of creating the application, multiple tests were conducted on each functionality and module that the applications utilized.
    
    A variety of function requirements were created to determine what functionality and aspect were vital to the project. An example of requirements that were added is that a user should be able to login into their account. Due to the vagueness of that functionality, the concept was broken down into how to level functional requirements outlined what that specific feature entailed such as being a member to log in, have a username and password that meets specific validation requirements.
    The non-functional requirement was focused on providing page security that would limit user access to pages without logging in or having the correct credentials. 

    3 primary new technologies introduced in this project were React and Spring Boot frameworks as well as mongoDB Atlas for the database. These technologies were chosen due to their popularity and challenging components makes working with the different technologies enjoyable and a great experience to learn new technologies.
    A few diagrams and artifacts that played a key role in the development were sitemap, UML, and wireframes.
    UMLs provided the spring boot logic that will be needed for the application to run. It provides methods, classes, and variables that will be used in the application based on modules. This also was utilizing when understanding what type of rest service calls will be made in the application related to modules. 
![CST-451 UMLs-User v2](https://user-images.githubusercontent.com/37851294/113533712-6e606e80-9583-11eb-80db-8660b06cfb09.png)   
    The wireframes provide are just two of the pages that the application has create workout and profile. Creating the wireframes was a large aspect of the design approach because it added a visual component of what methods and functions were needed to implement a user-friendly design.
(![Senior Project Wireframes-Create Workout](https://user-images.githubusercontent.com/37851294/113532825-2e988780-9581-11eb-99a9-7da0264fe6e2.png))
	Sitemap the sitemap provided another visual component for designing the application, but the role of the sitemap was related to organizing pages and access. As shown in the sitemap the blue lines and boxes show the access users will have when they log in as well as the admin capabilities some users will have. 
![CST-451 Sitemap (1)](https://user-images.githubusercontent.com/37851294/113533843-cb5c2480-9583-11eb-914d-2ba0f0217bb1.png)
	The risks and challenges that the project had were related to deployment and newfound technologies. When developing the application there were many challenges when using react due to the unfamiliarity of the technology. However, utilizing resources provided and personal research to overcome such challenges were possible. Deploying the applications created unknown risks that couldn’t be accounted for. Risk management was utilized because it provided backup options and contingency plans that were needed in case the known risks occurred. Create timelines ahead of developing the project were create to assist with the challenges of new technology and the risk related to deployment.	

      The application has minimal issues that interfere with the applications. Minor issues with the application exist but are overall were minimal. One minor issue includes the lack of responsiveness for different screens. 