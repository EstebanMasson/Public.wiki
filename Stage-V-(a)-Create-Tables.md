DROP TABLE SURVEY;
DROP TABLE USER;
DROP TABLE COMMENTS;
DROP TABLE POSTS;
DROP TABLE RESPONSES;
DROP TABLE FORUM_CATEGORIES;
DROP TABLE QUESTIONS;
DROP TABLE INTERACTS;
DROP TABLE TAKES;

CREATE TABLE SURVEY (
Title char(30),
Length varchar(3),
Topic char(30),
Date_made TIMESTAMP(),
PRIMARY KEY (Title));
CREATE TABLE USER(
Username char(25),
Length varchar(3),
fName char(30),
lName char(30),
PRIMARY KEY (Username));

CREATE TABLE POSTS (
pAuthor char(25),
cTime TIMESTAMP,
fTitle char(30) REFERENCES FORUM_CATEGORIES (Title),
Data text NOT NULL,
Category char(30),
pTime TIMESTAMP(),
pDay TIMESTAMP(),
pMonth TIMESTAMP(),
PRIMARY KEY (pAuthor, cTime)
);

CREATE TABLE COMMENTS (
pAuthor char(25) REFERENCES POSTS (pAuthor),
pTime TIMESTAMP() REFERENCES POSTS (pTime),
cDay TIMESTAMP(),
cMonth TIMESTAMP(),
cData text,
PRIMARY KEY (cAuthor, cTime));

CREATE TABLE TAKES (
Username char(25) REFERENCES SURVEY(Title),
Survey_title char(30) REFERENCES SURVEY(Title),
PRIMARY KEY (Username, Survey_title));
CREATE TABLE FORUM_CATEGORIES (
Title char(30), 
);

CREATE TABLE INTERACTS(
fTitle char(30) REFERENCES FORUM_CATEGORIES (Title),
Username char(25) REFERENCES USER (Username),
PRIMARY KEY (fTitle, Username));

CREATE TABLE QUESTIONS (
qData text,
Survey_title char(30),
PRIMARY KEY (qData));

CREATE TABLE RESPONSES(
rAuthor char(30),
rTime TIMESTAMP(),
qData text REFERENCES QUESTIONS (qData),
Answer_choice char(1),
rDay TIMESTAMP(),
rMonth TIMESTAMP()
);
