INSERT INTO SURVEY (Title, Length, Topic, Date_made)
VALUES ('Environmental Concerns', '15', 'Environment', '2020-04-11 14:00 ');

INSERT INTO SURVEY (Title, Length, Topic, Date_made)
VALUES ('Best Practices', '15', 'Sustainability', '2020-04-11 15:30');

INSERT INTO COMMENTS (cAuthor, cTime, cData)
VALUES ('Bill John', '04-02-2019', 'This post was really interesting!');

INSERT INTO COMMENTS (cAuthor, cTime, cData)
VALUES ('Walter White', '08-21-2019', 'I agree with this post!!');

INSERT INTO USERS (Username, Password, fName, lName)
VALUES ('Jane123', 'CsIsFun', 'Jane', 'Doe');

INSERT INTO USERS (Username, Password, fName, lName)
VALUES ('smithj8', 'password', 'John', 'Smith');

INSERT INTO POSTS (postAuthor, postTime, Data, Category)
VALUES ( 'ron91', '02-09-2020', 'There is a new reusable bag initiative at Bajwa Supermarkets. Go to their website to learn more', 'Environment');

INSERT INTO RESPONSES (rAuthor, rTime, Answer_choice)
VALUES ('stan83', '03-23-2020', 'B');

INSERT INTO FORUM_CATEGORIES
VALUES ('Environment');

INSERT INTO QUESTIONS (qData, Survey_title)
VALUES ('How often do you use plastic?', 'Pollution in New Jersey');

