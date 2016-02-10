Quiz of the day:
Our team has chosen to implement the project “Quiz of the day”. In the project, everyday professor asks quiz to all enrolled students. Based on the response of student and its previous performance in the system, recommendations, feedbacks and other students’ performance graphs would be displayed to him. Project has been divided into modules. The modules are as follows:
1.	UI design
2.	Content crawling and indexing
3.	Data gathering
4.	Profile building for user and professor
5.	Generating recommendations and statistic visualization 
6.	Backend design
We have started to gather reference materials for each of the above modules.

--------------------------------------------------------------------------------------------------------------------------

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
Data visualization:
In the system, each student can see his own progress and the overall progress of all students taking that quiz. Students own progress can be seen in various forms, 
1. His progress in the course based on all quizzes given by him till date (Quiz1, Quiz2, Quiz3…) 
2. His progress in the current quiz vs overall progress of all other students. 
3. His progress based on the topics covered in all quizzes till now. (Poor, Average, Best)
4. Notes written by all students who have written notes after attempting that quiz.
