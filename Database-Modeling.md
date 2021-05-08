**EER Diagram:**

![Stage III - EER Diagram](https://user-images.githubusercontent.com/33849234/117521826-dee11d80-af7d-11eb-8899-a30b8283af18.png)

**Relational Schema:**

![Stage III - Relational Diagram](https://user-images.githubusercontent.com/33849234/117521837-e7395880-af7d-11eb-8ba6-85162e32713c.png)

**Database Initial Size**= 200 audio records 
Based upon size of trentoniana (74 audio records) and other databases, which are typically larger.

**Types of Queries**= SELECT by keyword (for searches), PROJECT specific data (like certain metadata for the files), SORT files by things like date or alphabetical order, ADD/DELETE/UPDATE record by Administrator, & submission of changes/errors by users

**Numbers of Queries** = likely 10-50 searches a day (SELECT and PROJECT and SORT operations), and likely initially many adding/updating records (but then only around 5 add/delete/update record operations every few weeks since the audio files would not change a lot and not many users would frequently submit metadata changes or transcript errors)
