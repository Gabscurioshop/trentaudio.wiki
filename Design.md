**BCNF Diagram**
![Stage III - BCNF](https://user-images.githubusercontent.com/33849234/117521814-cec93e00-af7d-11eb-8cc1-fe955da0bb5b.png)

**Views**

**Keyword Search:**
* Data = keywords entered by user
* Requirement = list audio file table information for each audio file that contains (or pattern matches) the keywords entered as display the audio file title, date published, and some lines of file description.
* Select from the keywords table, the audio file IDs of files that have the keyword (do this for each keyword entered sans words like ‘the’ or ‘a’ and order by best match). Take the union of the results of each keyword search (from the temporary view created) to get all relevant audio file IDs (or select via pattern matching where the keywords are OR’d together), then join the union with the audio files table to get the information of all audio files with those keywords. We may also do something along the lines of finding files that contain more of the keywords than others (like a file that has ‘blue whale’ and a file that has ‘blue’ so for the search ‘big blue whale’, the first file will appear first) by finding the intersection of the results of the keyword searches.
* Example = select audio_ID where keywords = ‘blue’ OR ‘whale’ OR ‘big’ from keywords 

**Interviewer Search:**
* Data = interviewer name from user search
* Requirements = display all audio files that have an interviewer with the name that was searched
* Select from the interviewer table all interviewer IDs that have a name matching that which was searched and create a temporary view of these results. Then join these interviewer IDs with the interview_by table to get the audio file IDs of all files by that interviewer and store in a view. Then join the audio IDs with the audio file table to get the information of all the relevant files, similarly to the previous table.
* Example = select interviewer_ID where name = ‘Cindy Smith’ from interviewer; 
    * select audio_ID where interviewer_ID = searched_IDs from interview_by
    * Select audio information from audio files where interviewer is Cindy Smith

**Interviewee Search:**
* Data = interviewee name searched by user
* Requirements = display all audio files that have an interviewee with the name that was searched
* Select from the interviewee table all interviewee IDs that have a name matching that which was searched and create a temporary view of these results. Then join these interviewee IDs with the interview_of table to get the audio file IDs of all files of that interviewee and store in a view. Then join the audio IDs with the audio file table to get the information of all the relevant files, similarly to the previous table.
* Example = select interviewee_ID where name = ‘Bob Ross’ from interviewee; 
    * select audio_ID where interviewee_ID = searched_IDs from interview_of
    * Select audio information from audio files where interviewee is Bob Ross

**Race Search:**
* Data = race searched by user
* Requirements = display all audio files information (the same information displayed as in the other views) with interviewee race that matches what was searched; the race options are listed like checkboxes to prevent someone entering a race not found in the database
* Select the interviewee IDs that have a race matching what was searched from the interviewee_race table and save the results as a view. Then use a join (or optionally a nested select) of the interviewee IDs with the interview_of table to get the audio file information of these interviewees and store the audio IDs in a view. Then use a join of these audio IDs and the audio file table to get the information of the relevant audio files.
* Example = select interviewee_ID where race = ‘Native American’ from interviewee_race; 
    * select audio_ID where interviewee_ID = searched_IDS from interview_of
    * Select audio information from audio files where interviewee is Native American

**City/State Search:**
* Data = city and/or state selected from a checkbox list by the user
* Requirements = display only the information about audio files in which the person being interviewed is from the searched city and/or state
* In the case of the city or state only search, select the interviewee ID from the interviewee table when the city or state matches what was searched. If both a city and state are searched, select the interviewee ID when city and state both match what was searched. Store this as a view and perform a join with the interview_of table to get the audio_IDs that apply to the given search city/state (this could also be done with the IN operation, it depends on what is most efficient). Store these results in a view and perform a join of the view with the audio file table to get the information about the relevant audio files.
* Example = select interviewee_ID where city = ‘Trenton’ AND state = ‘NJ’ from interviewee; 
    * select audio_ID where interviewee_ID = searched_IDs from interview_of
    * Select audio information from audio files where interviewee is from Trenton, NJ

**Reports:**
* Data = administrator decided to click a button to display reports and selected which type of report they would like to view; optionally, may allow administrator to view reports from a searched user (by username) or only users who have not been blocked, but we haven’t decided yet.
* Requirements = display the reports, the username and email of the reporter, and part of the description of the report.
* Select from the reports table all reports that match the selected type and store the report numbers in a view. Use this view in a join, IN operation, etc. with the table that matched the report type (either metadata edit or transcript error) and then project the desired information from the report so that the administrator can see it.
* Example = select report_num where type = ‘edit’ from report; 
    * join the reports view with metadata_edit table; project user_email, user_username, description, and decision
    * Select report information from report where type is edit

**Blocked Users:**
* Data = administrator clicks a button to view a list of blocked users, no other data is entered
* Requirements = show the username, user email, and administrator email or username who blocked the user
* Select from the list of users the user emails of those who have is_Blocked set to true and store it as a view. Join this view with the blocked table to get the administrator email of the one who blocked them. Project the user information and administrator information for the administrator who wanted to view the blocked users.
* Example = select user_email where is_blocked = ‘true’ from users; 
    * select admin_email, user_email, user_username where user_email = (IN) blocked_emails from block table
    * Select block information from user where block is true

**Delete Report**
* Data = administrator selects a report number to delete
* Requirements = report number must exist in report table and the report should be deleted from both the report and specific report type tables
* Select the report type for the chosen report number and get the corresponding specific report record (from either metadata_edit_request or transcript_error table) and delete the specific report. Then delete the tuple in the report table. To maintain referential integrity, cascade will have to be used to change invalid foreign keys after the delete to null.
* Example = delete report #123 from metadata_edit_request; delete report #123 from report table
    * Delete report #123 from report table
   

**Sample Queries Formatted to Fulfill Transaction Requirements**

**SELECT**
* SELECT audio_file_id FROM KEYWORDS WHERE search = keyword;
* SELECT title, date_published, audio_file_id, description FROM AUDIO_FILE WHERE audio_file_id IN RETURNED_FILES;

* SELECT interviewer_id FROM INTERVIEWER WHERE search_name = name;
* SELECT audio_file_id FROM INTERVIEW_BY WHERE interviewer_id IN Interviewers_Results;
* SELECT title, date_published, audio_file_id, description FROM AUDIO_FILE WHERE audio_file_id IN SELECTED_FILE;

* SELECT interviewee_id FROM INTERVIEWEE WHERE search_name = name;
* SELECT audio_file_id FROM INTERVIEW_OF WHERE interviewee_id IN interviewee_results;
* SELECT title, date_published, audio_file_id, description FROM AUDIO_FILE WHERE audio_file_id IN files;

* SELECT interviewee_id FROM INTERVIEWEE_RACE WHERE searched_race = race;
* SELECT audio_file_id FROM INTERVIEW_OF WHERE interviewee_id IN interviewees;
* SELECT title, date_published, audio_file_id, description FROM AUDIO_FILE WHERE audio_file_id IN files;

* SELECT interviewee_id FROM INTERVIEWEE WHERE searched_city = city AND searched_state = state;
* SELECT audio_file_id FROM INTERVIEW_OF WHERE interviewee_id IN interviewees;
* SELECT title, date_published, audio_file_id, description FROM AUDIO_FILE WHERE audio_file_id IN files;

* SELECT report_num FROM REPORT WHERE searched_type = type;

* SELECT report_num, user_email, user_username, description, decision FROM (reports NATURAL JOIN METADATA_EDIT_REQUEST);

* SELECT user_email, user_username FROM (USER NATURAL JOIN BLOCK);
* SELECT user_email, user_username, a_email, a_username WHERE user_email IN blocked_users;
* SELECT title, date_published, audio_file_id, description FROM AUDIO_FILE;

**INSERT**
* INSERT INTO AUDIO_FILE VALUES (date_published, publisher, a_language, date_interviewed, title, description, file);
* INSERT INTO INTERVIEWER VALUES (gender, age, name);
* INSERT INTO INTERVIEWEE VALUES (gender, age, name, city, state);
* INSERT INTO REPORT VALUES (type, user_email, a_email, decision);
* INSERT INTO USER VALUES (user_email, user_username, user_password, FALSE);
* INSERT INTO TRANSCRIPT VALUES (audio_file_id, transcriber, t_language, file);
* INSERT INTO KEYWORDS VALUES (audio_file_id, keyword);
* INSERT INTO INTERVIEWER_RACES VALUES (interviewer_id, race);
* INSERT INTO INTERVIEWEE_RACES VALUES (interviewee_id, race);
* INSERT INTO TRANSCRIPT_ERROR VALUES (report_num, error_description);
* INSERT INTO METADATA_EDIT_REQUEST VALUES (report_num, metadata_edit_description, metadata_name);

**DELETE**
* DELETE FROM AUDIO_FILE WHERE audio_file_id = id_to_del;
* DELETE FROM INTERVIEWER WHERE interviewer_id = int_id_to_del;
* DELETE FROM INTERVIEWEE WHERE interviewee_id = int_id_to_del;
* DELETE FROM REPORT WHERE report_num = rnum_to_del;
* DELETE FROM USER WHERE user_email = u_email_to_del;
* DELETE FROM TRANSCRIPT WHERE audio_file_id = id_to_del;
* DELETE FROM KEYWORDS WHERE audio_file_id = id_to_del;
* DELETE FROM INTERVIEWER_RACES WHERE interviewer_id = int_id_to_del;
* DELETE FROM INTERVIEWEE_RACES WHERE interviewee_id = int_id_to_del;
* DELETE FROM TRANSCRIPT_ERROR WHERE report_num = rnum_to_del;
* DELETE FROM METADATA_EDIT_REQUEST WHERE report_num = rnum_to_del;

**UPDATE**
* UPDATE AUDIO_FILE SET (title = new_title, description = new_descrip)WHERE audio_file_id = desired_id;
* UPDATE INTERVIEWER SET (name = new_name, gender = new_gender)WHERE interviewer_id = desired_id;
* UPDATE INTERVIEWEE SET (name = new_name, gender = new_gender) WHERE interviewee_id = desired_id;
* UPDATE USER SET (user_username = new_username, user_password = new_password, is_blocked = new_blocked_status)WHERE user_email = desired_email;
* UPDATE ADMINISTRATOR SET (a_username = new_username, a_password = new_password) WHERE a_email = desired_email;
* UPDATE TRANSCRIPT SET (transcriber = new_transcriber, t_language = new_language) WHERE audio_file_id = desired_id;
* UPDATE KEYWORDS SET (keyword = new_keyword) WHERE audio_file_id = desired_id;
* UPDATE INTERVIEWER_RACES SET (race = new_race) WHERE interviewer_id = desired_id;
* UPDATE INTERVIEWEE_RACES SET (race = new_race) WHERE interviewee_id = desired_id;
