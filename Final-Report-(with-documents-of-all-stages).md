# Executive Summary
## Need
Currently, on the website, there is a comment system where users can leave their thoughts and opinions about the article or post below. However, this is not an interactive comment system so it does not allow for the user to interact with the other users. The main goal of SRHub is to educate the community about the different types of sustainability initiatives that are happening in their area. By improving user interaction on the website it will raise engagement rates and also ensure that the user spends more time on the website compared to usual. Therefore there is a need for adding functionality for increased interaction with community members and users of the site, as well as the added ability to get active feedback from the users of the site.

## Approach
In order to improve the website we used a two-prong approach, firstly we focused on improving the comments system. We created a forum category that was focused on the different topics that users would be interested in talking about and implemented a post and commenting system for that. This would allow the users to have continuing discussions about the topics and regularly bring the user back to the website thus raising engagement and retention rates. Secondly, we added in surveys that users can take which will allow them to learn more about the topic and provide valuable information. The surveys themselves are also categorized into different topics so users can search for the specific surveys they will be interested in. This data will then be condensed into an easy to read graph so that the results can be analyzed for future references.

## Benefits
One of our main goals was to increase user activity on the NJSRHub website, so we decided to create forums and surveys. With these two implementations, users will be more engaged with the site. With the added interactive functionality of the posts and comments, users will be more inclined to be regular users of the site and check back frequently to check for updates. The user interface is also improved with more visually appealing graphics, and is user-friendly with three accessible tabs of Home, Sign In/Sign Up, Surveys. The interface also has an option for the user to go to the SR Hub site by clicking a button on the home page. Furthermore, with the option of signing up or logging in, the user will gain a more personalized experience from the site. 

## Cost
To implement this website you would need to combine it with the current website in order for it to work the best. The reasoning behind this is that the goal of this website is to keep all the users on the same site and prevent them from leaving the website so as a result having all of these additions on the main site would be the best. The site is an extension of the current website.

# Project Proposal and Specifications
## Problem Statement: 
The issue that Civic Story mentioned was the lack of interaction the website has with its users. There is no section where users can voice their thoughts on sustainability, reach out to the community, and actively make a change. After reading an article, or visiting the website, we want to leave the users inspired to make a difference. Civic Story already has implemented good ideas into their website such as videos of forums they host where they talk about recent issues and stories throughout New Jersey and there is even the possibility to add comments to the videos, however, there are currently no comments on any videos, proving that there is a lack of interactivity from the users.

## Objective: 
The objective is to create an interactive place for users of the website NJSR hub to communicate their ideas/thoughts. The members of the community will be engaged through discussions about topics such as the environment, community news as well as other things that relate to the mission and goals of SRhub. The forum will also include surveys to engage the members of the community and to relay news of what others in the community are doing in relation to sustainability.

## Description of End Product: *has been updated*
Our final product is a web page that will have forums, surveys, posts, and comments from users. The forum topics include Environment, Community, Logistics, etc. The front page of the website lists all the forum titles, posts, and comments. It also has a button that takes the user to the SR Hub website. The user has the option of logging into the site or signing up for an account. Once they do this, they will be taken to a page where they can insert posts and comments to interact with the various forums. There will also be a tab called Surveys, that will allow members of the community and users of the site to answer questions about how they are impacting the community. For each topic, there will be a survey category with related questions. A sample question is, “To what level have you integrated reusable products into your daily life? (i.e. reusable water bottles,  reusable straws, recycled grocery bags, etc)”. We will have different levels of users, with different authorization levels. Unregistered users will not be able to take surveys or to insert posts/comments.

## Description of the Need/Importance for the Module:*has been updated*
In order to have more interaction from the user, we need to keep the users on the site longer and have them coming back more often. By having users engage frequently it can lead to a more engaging community around the site. By having all the users supporting a similar cause and sharing their own ideas and plans we hope that they will be checking the forums often and therefore be more engaged. The option of taking a survey, is an added feature that will engage users. 

## Plan for How to Research the Problem Domain and Obtain Data Needed: *has been updated*
Users will generate most of the database data as they create new accounts and also post on the forum. At first, we may need to create our own data by having fake users in order to generate engagement. A way we can improve SRHub is by picking valuable tools from external social media sources that seem to be successful. The more interaction the website has with users, wanting them to reference the platform more often, is the final objective of this project. Survey titles will not be generated from the users, and instead will have to be inputted, along with the survey questions.

## Other Similar Systems that Exist and How Our Solution is Different:
Wordpress does have a forum system that can be used, however, WordPress does have a lot of vulnerabilities. Additionally, there is other open source forum software that does exist however we are confident that our solution will be made leaner than other solutions that currently are on the market. Lastly, we are taking into account the specific needs of SRHub do when designing the software we will ensure that it will work best for them.

## Possible Other Applications of the System (How it can be modified/reused): *has been updated*
This forum software can also be used on the CivicStory website as it can be easily modified and changed for the other websites if need be. Thus far, the website only has static images where users can pull data and information. In the future, this can be modified to include videos and graphical/numerical representation of data where users have the option to explore the data differently. The system can be modified in the future to have the results of surveys be represented graphically for users to see what percentages of users are responding to the same surveys they are taking and what they are doing, without knowing the other users. This graphical representation will make the website more appealing. 

## Security:
For security, all passwords and sensitive information will be salted and hashed using either SHA-2 or MD5 which are well known in the security sphere. Additionally, in the future, nothing important will be stored in plaintexts such as passwords and emails so even if a hacker gains access to the database they will not be able to do anything as it will be salted and hashed. 

## Backup/ Recovery:
Once a week, a backup will be made of the tables and stored in a separate database so in the instance that something is broken, there is the option of backing up from the other database that has all the information.
Technologies/Database concepts Team Will Need to Learn: 
HTML, CSS, JavaScript, PHP, Postgres, GitHub




## Diagrammatic Representation of Data to be Modeled and Queries to be Implemented:
# NJ Forum Implementation *has been updated*

Objective
Diagram
Develop a practical and cost-effective solution to SRHub’s lack of engagement on the community website
To have others around New Jersey be more active and charitable towards their neighborhoods
Will be creating a forum as well as other features to benefit the website that will include articles and relevant information that is of interest to the user ; will include topics such as environment, community, etc.

##  Approach
Milestones
Find the correct type of Database needed for the implementations
Have enough storage to store User Data
Collaborate with the JPW students as well as the CSC student to effectively design and execute this project
Utilize php, html and css to create a web based interface
Link the database to the web interface for easy implementation of queries for users

Basic outline of Project
2/20/2020
In detail description of the project
2/24/2020
Database Model
3/9/2020
Design of Project
3/26/2020
Full Implementation
4/27/2020

# Design
Stage IV
1.)

TABLES
BCNF (yes/no)
REASON
CHANGES
Survey
no
Survey_ID can be derived by Title, but Title is non-prime
Make Title the primary key and delete the Survey_ID (including foreign key references) 
           User
yes
The third normal form is met and the superkey Username derives all  the other non-prime attributes

Posts 
no
post_ID can be derived by pAuthor and pTime which are non-prime attributes
Remove Post_ID and make pAuthor  + pTime the superkey
Comments 
no
comment_ID can be derived by cAuthor and cTime which are non-prime attributes
Remove Comment_ID and make cAuthor and cTime together the  superkey 
Responses
no
Data is not a valid primary key because it references the question being answered and every question has many responses
pAuthor + pTime to make the superkey
Forum_Categories
yes
Follows third normal form and no functional dependency is present in which an attribute is derived from an attribute other than the superkey 
(there are no functional dependencies)


Questions
yes
Follows third normal form as the two keys are superkeys and cannot be derived by the keys.
Design Change (Not BCNF change)= Get rid of Topic (Questions will only have the one topic that is associated with Survey)
Interacts
yes
F_title and Username are both keys 


Takes
no
Survey_ID can not be derived from the key Username
Make Survey_Title + Username the super key

2. )  Define the different views required. For each view list the data and transaction requirements. Give a few examples of queries, in English, to illustrate. 

Non-registered User: Users that only have the permission to view articles, documents, comments of an article, and posts. They can not take surveys, create posts or comment on posts.  

Their queries include, search forum categories, search posts, search comments, search surveys, etc.

Registered User: A user that has made an account with a username and password. This user has the above-mentioned capabilities as well as can take surveys, create posts and comment on posts. Once a survey is started, the responses are not stored until the entire survey is submitted, (same for posts and comments).

Their queries include search forum categories, search posts, search surveys, insert comments, insert posts, take surveys, insert responses, etc. 

Moderator: Users that will be in charge of overseeing the user generated content that is on the website. This user inherits the above mentioned powers and also has the ability to remove and/or ban users.

Their queries are: search forum categories, search posts, insert comments, insert posts, take surveys, insert responses, delete users, etc.

Admin/Superuser: Authorized users that have the permission to access to edit and alter the database schema. These users would have overall access to the functionality of the website. These users have all of the functionalities of the other three types of users. 

Their queries are: create/delete users, create/delete surveys, create/delete posts, delete comments, etc.


3. ) Design a complete set of queries to satisfy the transaction requirements identified in the previous stages. 

Non-Registered User:
SELECT * FROM SURVEYS WHERE Title = "---";
SELECT * FROM SURVEYS WHERE Topic = "---";

SELECT * FROM FORUM_CATEGORIES WHERE Title = “---”;

SELECT * FROM POSTS WHERE Category = "---";
SELECT * FROM POSTS WHERE pAuthor = "---";
SELECT * FROM POSTS WHERE fTitle = "---";

Registered User (inherits queries from Non-registered users):

INSERT Data INTO POSTS VALUES();
INSERT fTitle INTO POSTS VALUES();

INSERT cData INTO COMMENTS VALUES();


Moderator (inherits queries from Non-Registered Users and Registered Users): 

DELETE FROM POSTS WHERE Category =”---”;
DELETE FROM POSTS WHERE fTtile = "---";
DELETE FROM POSTS WHERE Data = "---";
DELETE FROM POSTS WHERE pAuthor = "---";

DELETE FROM COMMENTS WHERE pAuthor = "---";
DELETE FROM COMMENTS WHERE cAuthor = "---";
DELETE FROM COMMENTS WHERE cData = "---";

Admin/Superuser (inherits queries from Non-registered users, Registered users, and Moderator):

CREATE TABLE...; 

INSERT INTO USER VALUES();
DELETE FROM USER WHERE Username = "---";
ALTER TABLE USER ALTER COLUMN newColumn;


INSERT INTO SURVEY VALUES();
DELETE FROM SURVEY WHERE Title = "---";
ALTER TABLE SURVEY ALTER COLUMN Title;
INSERT INTO SURVEY newColumn;

DELETE FROM FORUM_CATEGORIES WHERE Title = "---";
INSERT INTO FORUM_CATEGORIES VALUES();
INSERT INTO FORUM_CATEGORIES newColumn;

INSERT INTO QUESTIONS VALUES();
DELETE FROM QUESTIONS WHERE…;

DROP TABLE SURVEY;
DROP TABLE USER;
DROP TABLE COMMENTS;
DROP TABLE POSTS;
DROP TABLE RESPONSES;
DROP TABLE FORUM_CATEGORIES;
DROP TABLE QUESTIONS;
DROP TABLE INTERACTS;
DROP TABLE TAKES;	

# Tables, Queries, User Interface
Stage V(a)
Creating Tables
DROP TABLE INTERACTS;
DROP TABLE TAKES;
DROP TABLE SURVEY;
DROP TABLE USERS;
DROP TABLE COMMENTS;
DROP TABLE POSTS;
DROP TABLE RESPONSES;
DROP TABLE FORUM_CATEGORIES;
DROP TABLE QUESTIONS;

CREATE TABLE SURVEY (
Title char(50),
Length varchar(3),
Topic char(30),
Date_made TIMESTAMP,
PRIMARY KEY (Title));

CREATE TABLE USERS(
Username char(25),
Password char(25),
Length varchar(3),
fName char(30),
lName char(30),
PRIMARY KEY (Username));

CREATE TABLE FORUM_CATEGORIES (
Title char(50) PRIMARY KEY);

CREATE TABLE POSTS (
postAuthor char(25) UNIQUE,
postTime TIMESTAMP UNIQUE,
fTitle text REFERENCES FORUM_CATEGORIES (Title),
Data text NOT NULL,
Category char(30),
pDay TIMESTAMP,
pMonth TIMESTAMP,
PRIMARY KEY (postAuthor, postTime));

CREATE TABLE COMMENTS (
pAuthor char(25) REFERENCES POSTS (postAuthor) UNIQUE,
pTime TIMESTAMP REFERENCES POSTS (postTime) UNIQUE,
cAuthor char(30),
cTime TIMESTAMP,
cDay TIMESTAMP,
cMonth TIMESTAMP,
cData text,
PRIMARY KEY (cAuthor, cTime));

CREATE TABLE TAKES (
Username char(25) REFERENCES SURVEY(Title),
Survey_title char(50) REFERENCES SURVEY(Title),
PRIMARY KEY (Username, Survey_title));

CREATE TABLE INTERACTS(
fTitle char(30) REFERENCES FORUM_CATEGORIES (Title),
Username char(25) REFERENCES USERS (Username),
PRIMARY KEY (fTitle, Username));

CREATE TABLE QUESTIONS (	
qData char(200),
Survey_title char(50),
PRIMARY KEY (qData));

CREATE TABLE RESPONSES(
rAuthor char(30),
rTime TIMESTAMP,
qData text REFERENCES QUESTIONS (qData),
Answer_choice char(1),
rDay TIMESTAMP,
rMonth TIMESTAMP,
PRIMARY KEY (rAuthor, rTime));

Populating the Database:
INSERT INTO SURVEY (Title, Length, Topic, Date_made)
VALUES ('Environmental Concerns', '15', 'Environment', '2020-04-11 14:00 ');
INSERT INTO SURVEY (Title, Length, Topic, Date_made)
VALUES ('Best Practices', '15', 'Sustainability', '2020-04-11 15:30');
INSERT INTO COMMENTS (cAuthor, cTime, cData)
VALUES ('Bill John', '04-02-2019', 'This post was really interesting!');
INSERT INTO COMMENTS (cAuthor, cTime, cData) VALUES ('Walter White', STR_TO_DATE('07-25-2012','%m-%d-%Y'), 'I agree with this post!!')
INSERT INTO USERS (Username, Password, fName, lName)
VALUES ('Jane123', 'CsIsFun', 'Jane', 'Doe');
INSERT INTO USERS (Username, Password, fName, lName)
VALUES ('smithj8', 'password', 'John', 'Smith');
INSERT INTO POSTS (postAuthor, postTime, Data, Category)
VALUES ( 'ron91', STR_TO_DATE('12-11-31','%h-%i-%s'), 'There is a reusable bag initiative at Bajwa Supermarkets', 'Environment');
INSERT INTO RESPONSES (rAuthor, rTime, Answer_choice)
VALUES ('stan83', STR_TO_DATE('07-25-2012','%m-%d-%Y'), 'B');
INSERT INTO FORUM_CATEGORIES
VALUES ('Environment');
INSERT INTO FORUM_CATEGORIES
VALUES (‘Sustainability’);
INSERT INTO QUESTIONS (qData, Survey_title)
VALUES ('How often do you use plastic?', 'Pollution in New Jersey');
INSERT INTO SURVEY (Title, Length, Topic, Date_made)
VALUES ('Grocery Practices', '15', 'Local Problems', '2020-04-12 16:30');

INSERT INTO SURVEY (Title, Length, Topic, Date_made)
VALUES ('Self-care In Quarantine', '15', 'Quarantine Practices', '2020-04-13 16:30');

INSERT INTO SURVEY (Title, Length, Topic, Date_made)
VALUES ('School Organizations', '10', 'Schools in Area', '2020-04-17 16:30');

Query Examples: **added these**
Select * From Survey Where Title = 'Grocery Practices';
Select Title From Survey Where Topic = 'Local Problems';
Select * From  Survey Where Length = 15;
Select * From Posts Where fTitle = 'Environment';
Select * From Forum_Categories Where Title = 'Environment';
Select * From Questions Where Survey_title = 'Pollution in New Jersey';

Non-registered User: 


CREATE ROLE NonRegUser;

GRANT SELECT ON
SURVEY TO NonRegUser;

GRANT SELECT ON COMMENTS
TO NonRegUser;

GRANT SELECT ON POSTS 
TO NonRegUser;

GRANT SELECT ON FORUM_CATEGORIES
TO NonRegUser;

Registered User:

CREATE ROLE RegUser;

GRANT SELECT ON
SURVEY TO RegUser;

GRANT SELECT ON COMMENTS
TO RegUser;

GRANT SELECT ON POSTS 
TO RegUser;

GRANT SELECT ON FORUM_CATEGORIES
TO RegUser;

GRANT INSERT ON USERS 
TO RegUser;

GRANT INSERT ON RESPONSES 
TO RegUser;

GRANT SELECT, INSERT ON COMMENTS 
TO RegUser;

GRANT INSERT ON POSTS 
TO RegUser;

Moderator:
All the above, as well as:

CREATE ROLE Moderator;

GRANT SELECT ON
SURVEY TO Moderator;

GRANT SELECT ON COMMENTS
TO Moderator;

GRANT SELECT ON POSTS 
TO Moderator;

GRANT SELECT ON FORUM_CATEGORIES
TO Moderator;

GRANT INSERT ON USERS 
TO Moderator;

GRANT INSERT ON RESPONSES 
TO Moderator;

GRANT SELECT, INSERT ON COMMENTS 
TO Moderator;

GRANT INSERT ON POSTS 
TO Moderator;

GRANT INSERT, DELETE ON COMMENTS TO Moderator;

GRANT INSERT, DELETE ON USERS TO Moderator;

CREATE VIEW ModUser AS
SELECT Username, fName, lName
FROM USERS;

GRANT INSERT, DELETE ON ModUser TO Moderator;

GRANT INSERT, DELETE ON POSTS To Moderator;

Admin/SuperUser:

CREATE ROLE Admin;

GRANT ALL ON *.* TO Admin
WITH GRANT OPTION;

GRANT ALL PRIVILEGES ON DATABASE "NJSRhub" TO Admin;

Stage V(b)
We implemented a user interface utilizing html, php, javascript, postGres, and some css. Our database was connected to the interface which integrated the data queries within it. Github was updated to include all the source code files for the user interface. In addition, we streamlined team communication to effectively ensure that our project was on track and that we were meeting the goals outlined before. We also worked to expand on the front and backend of the website to provide for a more user friendly UI and experience. Also, the implementation of the open source CSS library Bootstrap was monumental to allow us to more effectively beautify the website as we did not have to spend more time writing the CSS code from scratch. Instead we had the ability to pull from the widely used open source library to better our website and make the user experience one to remember. 


