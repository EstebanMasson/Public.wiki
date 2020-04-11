Non-registered User: 
GRANT SELECT ON
SURVEY TO NonRegUser;

GRANT SELECT ON COMMENTS
TO NonRegUser;

GRANT SELECT ON POSTS 
TO NonRegUser;

GRANT SELECT ON FORUM_CATEGORIES (Title)
TO NonRegUser;


Registered User:
All the above, as well as:

GRANT INSERT ON USER (Username, Password) 
TO RegUser;

GRANT INSERT ON RESPONSES  (Answer_choice)
TO RegUser;

GRANT SELECT, INSERT ON COMMENTS 
TO RegUser;

GRANT INSERT ON POSTS 
TO RegUser;

Moderator:
All the above, as well as:

GRANT INSERT, DELETE ON COMMENTS TO Moderator;

GRANT INSERT, DELETE ON USERS TO Moderator;

CREATE VIEW ModUser AS
SELECT Username, fName, lName
FROM USER;

GRANT INSERT, DELETE ON ModUser TO Moderator;

GRANT INSERT, DELETE ON POSTS To Moderator;

 
Admin/SuperUser:
GRANT ALL ON *.* TO Admin
WITH GRANT OPTION;


	
