**The global user ID identifying the user in the database.**

----


| Physical name                                                | Logical name | Format       | Comment   |
|---|---|---|---|
| `GUID`                                                        | Global user ID | String     |           |


## Description
A global device ID generated within the app to distinguish the different records based on the user that provided them.

## Value Set 
* Alpha-numeric values maximum of 50 characters.
* The value is unique for the device used.
* Full description from the Android Developers [here](https://developer.android.com/training/articles/user-data-ids). 

## Where in the code
* DashboardFragment.java [https://github.com/frksteenhoff/ClimApp/blob/master/ClimApp/app/src/main/java/com/android/climapp/dashboard/DashboardFragment.java](https://github.com/frksteenhoff/ClimApp/blob/master/ClimApp/app/src/main/java/com/android/climapp/dashboard/DashboardFragment.java)
* FeedbackActivity.java [https://github.com/frksteenhoff/ClimApp/blob/master/ClimApp/app/src/main/java/com/android/climapp/settings/FeedbackActivity.java](https://github.com/frksteenhoff/ClimApp/blob/master/ClimApp/app/src/main/java/com/android/climapp/settings/FeedbackActivity.java)
* SetAcclimatizationActivity.java [https://github.com/frksteenhoff/ClimApp/blob/master/ClimApp/app/src/main/java/com/android/climapp/settings/SetAcclimatizationActivity.java](https://github.com/frksteenhoff/ClimApp/blob/master/ClimApp/app/src/main/java/com/android/climapp/settings/SetAcclimatizationActivity.java)
* SetHeightActivity.java [https://github.com/frksteenhoff/ClimApp/blob/master/ClimApp/app/src/main/java/com/android/climapp/settings/SetHeightActivity.java](https://github.com/frksteenhoff/ClimApp/blob/master/ClimApp/app/src/main/java/com/android/climapp/settings/SetHeightActivity.java)
* SetAgeActivity.java [https://github.com/frksteenhoff/ClimApp/blob/master/ClimApp/app/src/main/java/com/android/climapp/settings/SetAgeActivity.java](https://github.com/frksteenhoff/ClimApp/blob/master/ClimApp/app/src/main/java/com/android/climapp/settings/SetAgeActivity.java)
* SetWeightActivity.java [https://github.com/frksteenhoff/ClimApp/blob/master/ClimApp/app/src/main/java/com/android/climapp/settings/SetWeight.java](https://github.com/frksteenhoff/ClimApp/blob/master/ClimApp/app/src/main/java/com/android/climapp/settings/SetWeightActivity.java)
* SettingsFragment.java [https://github.com/frksteenhoff/ClimApp/blob/master/ClimApp/app/src/main/java/com/android/climapp/settings/SettingsFragment.java](https://github.com/frksteenhoff/ClimApp/blob/master/ClimApp/app/src/main/java/com/android/climapp/settings/SettingsFragment.java#L260)
* APIConnection.java [https://github.com/frksteenhoff/ClimApp/blob/master/ClimApp/app/src/main/java/com/android/climapp/utils/APIConnection.java](https://github.com/frksteenhoff/ClimApp/blob/master/ClimApp/app/src/main/java/com/android/climapp/utils/APIConnection.java#L253)