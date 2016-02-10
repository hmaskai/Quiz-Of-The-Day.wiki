#Quiz of the day:
Our team has chosen to implement the project “Quiz of the day”. In the project, everyday professor asks quiz to all enrolled students. Based on the response of student and its previous performance in the system, recommendations, feedback's and other students’ performance graphs would be displayed to him. Project has been divided into modules. The modules are as follows:
-	UI Design
-	Content Crawling and Indexing
-	Data Gathering
-	Profile building for user and professor
-	Generating recommendations and statistic visualization 
-	Back-end Design

We have started to gather reference materials for each of the above modules.

-------------------------------------------------------------------------------------------------------------------------

The main portal for Quiz of the Day application will be built as a Restful API so the users have the freedom to solve the quiz via mail or via visiting the portal. We have decided to separate the front end from the back end, so that front end developers and backend developers can work independently. Data Visualization is important part of this application, thus allowing front-end developers to show various patterns independent of the backend code is necessary. The modularity of the architecture is also advantageous as we can crawl the user data asynchronously when user uses the application and provide recommendations. Final advantage of this architecture is one failing model won’t cause failure of the whole system as the modules are separated.

-------------------------------------------------------------------------------------------------------------------------

#### Data Crawling & Indexing:
The tasks identified till now are
-	Deciding the source of data. Eg. (OCA/OCP Java SE 7 Programmer I & II Study Guide)
-	Crawling the data from the source and storing it in the system.
-	Identifying tags for the content to link it with the questions for providing recommendation.
-	Crawling the questions provided by the professor and identifying tags for it.
-	Indexing the data for performance optimization.

------------------------------------------------------------------------------------------------------------
#### Data visualization:
In the system, each student can see his own progress and the overall progress of all students taking that quiz. Students own progress can be seen in various forms, 
- His progress in the course based on all quizzes given by him till date (Quiz1, Quiz2, Quiz3…) 
- His progress in the current quiz vs overall progress of all other students. 
- His progress based on the topics covered in all quizzes till now. (Poor, Average, Best)
- Notes written by all students who have written notes after attempting that quiz.

#### Recommendation:
Recommendation will be based on the following three areas:
1) Learning resources: Material or books that have been already crawled and indexed
2) Domain Ontology : Covered concepts, Difficulty level
3) User model: Student's competency level, learning objective or preference	

We have decided to include following recommendations:
1) Recommended readings from the given learning resources based on student's performance
2) Recommended problems on similar or higher difficulty based user's preference  
3) Recommended prerequisites for given quiz if user has not given previous quizzes 
4) Recommend readings based on similar users.

Since we are using limited learning resources, we will be focusing on implementing closed corpus adaptive recommendation system