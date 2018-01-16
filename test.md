# Users
Table needed to store all data related with users. And this table contains:
* **id**
* **name**
* **login**
* **bio**
* **email**
* **password**
* **country**
* **city**
* **phone**
* **role**
# Followers
Since users can subscribe to each other it is logical to keep the followers in this table.
Table Followers consist of:
* **id**
* **user_id**
* **follower_id**
# Notification
Users can receive notifications about different events. All of this notifications saved in table Notification.
This table contains:
* **id**
* **user_id**
* **type**
* **message**
# Skills
Skills is the main entity on the platform. Because all data of skills stores in table Skills. This table contains of:
* **id**
* **title**
* **image**
* **description**
# Users_Skills
This is intermediate table which bind tables Users and Skills. Table consist of:
* **id**
* **user_id**
* **skill_id**
# Vacancy_Number
The table contains the number of entries for a certain period of time. This table have next fields: 
* **id**
* **skill_id**
* **last_count_vacancy**