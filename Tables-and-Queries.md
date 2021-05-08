**TABLES With Sample Data**

AUDIO_FILE

| AUDIO_FILE_ID | DATE_PUBLISHED| PUBLISHER     | A_LANGUAGE    | DATE_INTERVIEWED |       TITLE.  |   DESCRIPTION | FILE          |
| ------------- | ------------- | ------------- | ------------- | -------------    | ------------- | ------------- | ------------- |
| 'JHS01'       | '2016-02-03'  | 'Pub_name1'   | 'English'     | '1990-10-22'     | 'Joe Schmoe'  | 'desc1'       | 'http://link-to-JHS01.mp3' |
| 'JHS02'       | '2010-01-04'  | 'Pub_name2'   | 'English'     | '2002-09-12'     | 'Ida Know'    | 'desc2'       | 'http://link-to-JHS02.mp3'  |
| 'JHS03'       | '2019-02-15'  | 'Pub_name3'   | 'English'     | '2004-06-11'     | 'JHS 03'      | 'desc3'        | ''http://link-to-JHS03.mp3''  |

INTERVIEWER
| INTERVIEWER_ID| GENDER        | AGE           | NAME          | 
| ------------- | ------------- | ------------- | ------------- | 
| 1             | 'M'           |  65           | 'John Doe'    | 
| 2             | 'F'           |  32           | 'Jane Flo'    |
| 3             | 'M'           |  54           | 'Ron Amino'   | 

INTERVIEWEE
| INTERVIEWEE_ID| GENDER        | AGE           | NAME          | CITY          |       STATE   |          
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | 
| 1             | 'F'           | 78            |'Sally Sheesh' | 'trenton'     | 'NJ'          |      
| 2             | 'F'           | 64            |'Sheila Sea'   | 'trenton'     | 'NJ'          | 
| 3             | 'M'           | 35            |'Doug Duckler' | 'ewing'       | 'NJ'          | 

USR
| USR_EMAIL                 | USR_USERNAME    | USR_PASSWORD  | ROLE          |
| -------------             | -------------   | ------------- | ------------- | 
| 'shanson@university.com'  | 'Salley Hanson' | *encrypted*   | 'user'        | 
| 'csanders@university.com' | 'Collin Sanders'| *encrypted*   | 'admin'       | 
| 'mdonald@university.com'  | 'Mac Donald'    | *encrypted*   | 'sadmin'      | 

CASUAL_USR
| USR_EMAIL                  | IS_BLOCKED    |
| -------------              | ------------- | 
| 'shanson@university.com'   | 'N'           |

ADMIN
| A_EMAIL                    |
| -------------              | 
| 'csanders@university.com'  | 

S_ADMIN
| SA_EMAIL                   |
| -------------              | 
| 'mdonald@university.com'   | 


REPORT
| REPORT_NUM    | AUDIO_ID      | TYPE          | USR_EMAIL                 | A_EMAIL                    |   DECISION    |  DATE_CREATED |
| ------------- | ------------- | ------------- | -------------             | -------------              | ------------- | ------------- | 
| 1             | 'JHS01'       | 'trans_error' | 'shanson@university.com'  | 'csanders@university.com'  | 'approved'    | '2020-05-03'  | 
| 2             | 'JHS02'       | 'md_edit'     | 'shanson@university.com'  | NULL                       | 'pending'     | '2020-08-14'  |
| 3             | 'JHS03'       | 'md_edit'     | 'shanson@university.com'  | 'csanders@university.com'  | 'disapproved' | '2020-10-12'  |

TRANSCRIPT
| AUDIO_FILE_ID   | TRANSCRIBER   | T_LANGUAGE    | FILE          | 
| -------------   | ------------- | ------------- | ------------- | 
| 'JHS01'         | 'May UpName'  | 'English'     |'link_to_text1'| 
| 'JHS02'         | 'Sarah Megumi'| 'English'     |'link_to_text2'|
| 'JHS03'         | 'Conrad Cell' | 'English'     |'link_to_text3'|

BLOCKED
| USR_EMAIL                | A_EMAIL                  |  
| -------------            | -------------            | 
|'shanson@university.com'  | 'csanders@university.com'| 


INTERVIEWED_BY
| AUDIO_FILE_ID   | INTERVIEWER_ID| 
| -------------   | ------------- | 
| 'JHS01'         | 1             | 
| 'JHS02'         | 2             | 
| 'JHS03'         | 3             | 

INTERVIEW_OF
| AUDIO_FILE_ID   | INTERVIEWEE_ID| 
| -------------   | ------------- | 
| 'JHS01'         | 1             | 
| 'JHS02'         | 2             | 
| 'JHS03'         | 3             |  

KEYWORDS
| AUDIO_FILE_ID | KEYWORDS                        | 
| ------------- | -------------                   | 
| 'JHS01'       | ARRAY['Jewish', 'oral history'] | 
| 'JHS02'       | ARRAY['bakery', 'Jewish']       | 
| 'JHS03'       | ARRAY['tailor']                 | 

INTERVIEWER_RACES
| INTERVIEWER_ID| RACES         |
| ------------- | ------------- |
| 1             | 'black'       | 
| 2             | 'white'       |
| 3             | 'hispanic'    | 

INTERVIEWEE_RACES
| INTERVIEWEE_ID| RACES         |
| ------------- | ------------- |
| 1             | 'white'       |
| 2             | 'asian'       |
| 3             | 'black'       | 

TRANSCRIPT_ERROR
| REPORT_NUM    |ERROR_DESCRIPTION        |
| ------------- | -------------           |
| 1             | 'typo at 12 minute mark'| 


METADATA_EDIT_REQUEST
| REPORT_NUM    | EDIT_METADATA_DESCRIPTION                   | METADATA_NAME|
| ------------- | -------------                               | -------------| 
| 2             | 'The interview takes place in Princeton, NJ'| 'city'       | 
| 3             | 'This was interviewed on May 1, 1999'       | 'date'       | 

CHANGE_ROLE
| SA_EMAIL      |USER_EMAIL               |
| ------------- | -------------           |