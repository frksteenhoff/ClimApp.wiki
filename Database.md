This page gives an overview of all the tables in the ClimApp database.

## Changes
*When changing database structure or API remember the dependencies to the PHP API and the code of the devices using it.*

**Code:**
* Database (on server)
* [Java API string](https://github.com/frksteenhoff/ClimApp/blob/dev_heste/ClimApp/app/src/main/java/com/android/climapp/data/Api.java) (and related classes that implement URL, any or all of [these](https://github.com/frksteenhoff/ClimApp/tree/dev_heste/ClimApp/app/src/main/java/com/android/climapp/settings))
* PHP code (on server)
  * `ClimAppAPI.php` (create new version)
  * `DbOperation.php`

**Documentation:**
* [[Database]] (this)
  * Generate new ER diagram and add in [[Database]] (here)
* [[Database API]]
* Visio 
  * [API calls and parameters](https://github.com/frksteenhoff/ClimApp/blob/dev_heste/Conceptual%20drawings/ClimApp_DatabaseUpdates.vsdx)
* [[Database update triggers]]

## Entity Relationship Diagram
![Relationships between tables](https://github.com/frksteenhoff/ClimApp/blob/master/img/snap_er_diagram.PNG)

### Generating ER diagram in PHPMyAdmin
* Log in to PHPMyAdmin
* In the side bar to the left, choose `climapp` (see image below if something is unclear)
* In the view that open, click on `Designer`
* Below the database overview is shown, rearrange the table and choose `Save page as` to save an image
* Add the file to the [Coneptual drawings folder](https://github.com/frksteenhoff/ClimApp/tree/master/Conceptual%20drawings) and change the link to the file on this page to match (or overwrite to minimize work).

![How to](https://github.com/frksteenhoff/ClimApp/blob/master/Conceptual%20drawings/er_diagram_how_to.PNG)
* 

## Tables
This section includes all tables in the database their relations to other tables is shown above in the entity relationship diagram.

### Overview
* :key: - primary key
* :microphone: - foreign key
* :exclamation: - important comment

### `user`
| Field name | Type | Description |
|--|--|--|
| _id :key: | Varchar(50) | Global user id generated from device ID on Android |
| age | int(2) |  |
| gender | int(1) | 0 - Male, 1 - Female |
| height | decimal(3,2) | Stored in meters |
| weight | decimal(5,2) | Stored in kg |
| unit | int(1) | 0 - SI units, 1 - US 2 - UK imperial |
| created_on | timestamp | Time when user first used the app |
| last_updated | timestamp | Last time user changed a user setting |


### `weather`
| Field name | Type | Description |
|--|--|--|
| _id :key: :microphone: | Varchar(50) | Global user id generated from device ID on Android from `user` table  |
| created_on :key: | timestamp |  |
| longitude | decimal(11,8) |  |
| latitude | decimal(11,8) |  |
| city | Varchar(30) | City name related to lon/lat pair |
| temperature | decimal(5,2) | Stored in the database in Celcius (from new version). |
| wind_speed | decimal(6,3) | m/s |
| humidity | decimal(3,2) | Value between 0 and 1 |
| cloudiness |decimal(3,2)  | Value between 0 and 1 |
| activity_level | Text | Values: "low", "very low" "medium" "high" "very high" |
| acclimatization | int(1)| 0 - not acclimatized, 1 - acclimatized (0 as default) |
| temp_min | decimal(5,2) | Calculated minimal temperature. Stored in the database in Kelvin. |
| temp_max | decimal(5,2) | Calculated minimal temperature. Stored in the database in Kelvin.  |

### `feedback`
| Field name | Type | Description |
|--|--|--|
| user_id :key:  | Varchar(50)| Global user id generated from device ID on Android from `user` table |
| created_on :key: | timestamp  | Server time when user access app first time |
| question_combo_id :microphone: | int | The reference to the question id in `feedback_questions` |
| rating1    | int(1)      | Rating from 1-5 |
| rating2    | int(1)      | Rating from 1-5 |
| rating3    | int(1)      | Rating from 1-5 |
| txt        | Text        | Additional (optional) free-text comment from user |
| predicted  | Double(3,2) | Predicted thermal score |
| perceived  | Double(3,2) | Perceived thermal score (a correction of the predicted score) |
| mode       | Text        | Heat or cold mode |

### `feedback_questions`
Table of the different question combination the user can be presented with. 3 is standard, but the number of question can be less.

| Field name | Type | Description |
|--|--|--|
| id :key: :microphone: | int(100) | The ID of the question combination |
| num_questions | int(1)  |  |
| q1 | Text | 1st question to ask user |
| q2 | Text | 2nd question to ask user |
| q3 | Text | 3rd question to ask user |


### `config`
Table holding the value of the production API key.

| Field name | Type | Description |
|--|--|--|
| prod | text  | A read-only key |


