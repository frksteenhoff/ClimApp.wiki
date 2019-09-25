## Database server setup

The overall setup on the server looks similar to this (fetched from this website: [https://www.simplifiedcoding.net/android-mysql-tutorial-to-perform-basic-crud-operation/](https://www.simplifiedcoding.net/android-mysql-tutorial-to-perform-basic-crud-operation/)

![](https://github.com/frksteenhoff/ClimApp/blob/master/Conceptual%20drawings/server/app_server_setup.png)

The mobile application sends an HTTP request to the server through the PHP API. If the request is a valid API request the data is either stored or retrieved from the database.

## Changes
*When changing database structure or API remember the dependencies to the PHP API and the code of the devices using it.*

**Code:**
* Database (on server)
* [Java API string](https://github.com/frksteenhoff/ClimApp/blob/dev_heste/ClimApp/app/src/main/java/com/android/climapp/data/Api.java) (and related classes that implement URL, any or all of [these](https://github.com/frksteenhoff/ClimApp/tree/dev_heste/ClimApp/app/src/main/java/com/android/climapp/settings))
* PHP code (on server)
  * `ClimAppAPI.php` (create new version)
  * `DbOperation.php`

**Documentation:**
* [[Database]] 
  * Generate new ER diagram and add in [[Database]] 
* [[Database API]] (this)
* Visio 
  * [API calls and parameters](https://github.com/frksteenhoff/ClimApp/blob/dev_heste/Conceptual%20drawings/ClimApp_DatabaseUpdates.vsdx)
* [[Database update triggers]]

## API
**Current API version** `v1`

Created on the server hosted by DTU Byg. All parameters are [shared preferences](https://github.com/frksteenhoff/ClimApp/wiki/Shared-preferences), each parameter links to the related preference description.

Base URL: `https://climapp.byg.dtu.dk/ClimAppAPI/v1/ClimAppApi.php`

| **URL** | **Method** | **Parameter(s)** |
|---|---|---|
| https://climapp.byg.dtu.dk/ClimAppAPI/v1/ClimAppApi.php?apicall=createUserRecord | `POST` | [_id](https://github.com/frksteenhoff/ClimApp/wiki/GUID), [age](https://github.com/frksteenhoff/ClimApp/wiki/Age), [gender](https://github.com/frksteenhoff/ClimApp/wiki/Gender), [height](https://github.com/frksteenhoff/ClimApp/wiki/Height-value), [weight](https://github.com/frksteenhoff/ClimApp/wiki/Weight), [unit](https://github.com/frksteenhoff/ClimApp/wiki/Unit)  |
| https://climapp.byg.dtu.dk/ClimAppAPI/v1/ClimAppApi.php?apicall=getUsers      | `GET`  |   |
| https://climapp.byg.dtu.dk/ClimAppAPI/v1/ClimAppApi.php?apicall=updateUser       | `POST` | [_id](https://github.com/frksteenhoff/ClimApp/wiki/GUID), [age](https://github.com/frksteenhoff/ClimApp/wiki/Age), [gender](https://github.com/frksteenhoff/ClimApp/wiki/Gender), [height](https://github.com/frksteenhoff/ClimApp/wiki/Height-value), [weight](https://github.com/frksteenhoff/ClimApp/wiki/Weight), [unit](https://github.com/frksteenhoff/ClimApp/wiki/Unit)  |
| https://climapp.byg.dtu.dk/ClimAppAPI/v1/ClimAppApi.php?apicall=updateUserAge    | `POST` | [_id](https://github.com/frksteenhoff/ClimApp/wiki/GUID), [age](https://github.com/frksteenhoff/ClimApp/wiki/Age) |
| https://climapp.byg.dtu.dk/ClimAppAPI/v1/ClimAppApi.php?apicall=updateUserGender | `POST` | [_id](https://github.com/frksteenhoff/ClimApp/wiki/GUID), [gender](https://github.com/frksteenhoff/ClimApp/wiki/Gender)  |
| https://climapp.byg.dtu.dk/ClimAppAPI/v1/ClimAppApi.php?apicall=updateUserHeight | `POST` | [_id](https://github.com/frksteenhoff/ClimApp/wiki/GUID), [height](https://github.com/frksteenhoff/ClimApp/wiki/Hight-value) |
| https://climapp.byg.dtu.dk/ClimAppAPI/v1/ClimAppApi.php?apicall=updateUserWeight | `POST` | [_id](https://github.com/frksteenhoff/ClimApp/wiki/GUID), [weight](https://github.com/frksteenhoff/ClimApp/wiki/Weight)  |
| https://climapp.byg.dtu.dk/ClimAppAPI/v1/ClimAppApi.php?apicall=deleteUser&_id= `userId`       | `GET` |  [_id](https://github.com/frksteenhoff/ClimApp/wiki/GUID) |
| https://climapp.byg.dtu.dk/ClimAppAPI/v1/ClimAppApi.php?apicall=createWeatherRecord | `POST` |   [_id](https://github.com/frksteenhoff/ClimApp/wiki/GUID), longitude, latitude, city, temperature, wind_speed, humidity, cloudiness, [activity_level](https://github.com/frksteenhoff/ClimApp/wiki/Activity-level), [acclimatization](https://github.com/frksteenhoff/ClimApp/wiki/Acclimatization), temp_min, temp_max |
| https://climapp.byg.dtu.dk/ClimAppAPI/v1/ClimAppApi.php?apicall=getWeather         | `GET`  |    |
| https://climapp.byg.dtu.dk/ClimAppAPI/v1/ClimAppApi.php?apicall=createFeedbackRecord  | `POST` |   [user_id](https://github.com/frksteenhoff/ClimApp/wiki/GUID), question_combo_id, rating1, rating2, rating3, txt  |
| https://climapp.byg.dtu.dk/ClimAppAPI/v1/ClimAppApi.php?apicall=getFeedback        | `GET`  |    |
| https://climapp.byg.dtu.dk/ClimAppAPI/v2/ClimAppApi.php?apicall=getIndoorPrediction | `POST`  |  wo, trv, cy, fa, no, tao, rho, sr  |

Localhost has been replaced by the DNS provided by DTU Byg IT.