This page documents all the different shared user preferences within the app, read more from the documentation [here](https://developer.android.com/reference/android/content/SharedPreferences). This overview was made in order to create a better overview of what information that is stored based on user input and in what format. The preferences lets the app store user information locally on the user's phone without having to share the information with anyone else. Using this information elsewhere is not part of the initial work. All preferences are stored in `Shared Preferences` under the name `ClimApp`. All content is private to the app.

To see the value set for each of the preferences and to get a description of the related content, click the name of the desired preference.

All shared preferences are stored in [ApplicationConstants.java](https://github.com/frksteenhoff/ClimApp/blob/master/ClimApp/app/src/main/java/com/android/climapp/utils/ApplicationConstants.java) together with some other constants that are used throughout the app for consistency.

## Preference overview
| Physical name                                                | Logical name | Format       | Comment   |
| -------------------------------------------------------------|:-------------|:-------------|:----------|
| [`GUID`](https://github.com/frksteenhoff/ClimApp/wiki/GUID)  | Global user ID| String          |           || [`GUID`](https://github.com/frksteenhoff/ClimApp/wiki/Unit)  | Measuring unit      | int          |           |
| [`Age`](https://github.com/frksteenhoff/ClimApp/wiki/Age)    | User age            | int          |           |
| [`Age_onboarding`](https://github.com/frksteenhoff/ClimApp/wiki/Age_onboarding)    | User age input at onboarding                         | string | <DMMYYYY> |    
| [`gender`](https://github.com/frksteenhoff/ClimApp/wiki/Gender) | User gender      | int          |           |
| [`Acclimatization`](https://github.com/frksteenhoff/ClimApp/wiki/Acclimatization)  | Acclimatization  | int   |        |
| [`activity_level`](https://github.com/frksteenhoff/ClimApp/wiki/Activity-level)    | Activity level | string  |        |
| [`Height_value`](https://github.com/frksteenhoff/ClimApp/wiki/Height-value) | Height in `Unit` | int       |           |
| [`Weight`](https://github.com/frksteenhoff/ClimApp/wiki/Weight) | Weight in `Unit` | missing      |           |
| [`Notification`](https://github.com/frksteenhoff/ClimApp/wiki/Notification) | Notification preferences | int  | Under development |
| [`Notification_sent`](https://github.com/frksteenhoff/ClimApp/wiki/Notification-sent) | Has notification been sent                           | boolean | Under development |
| [`WBGT`](https://github.com/frksteenhoff/ClimApp/wiki/WBGT) | Wet Bulb Globe Temperature without solar irradiation | float  |          |
| [`WBGT_solar`](https://github.com/frksteenhoff/ClimApp/wiki/WBGT_solar) | Wet Bulb Globe Temperature with solar irradiation | float |          |
| [`onboarding_complete`](https://github.com/frksteenhoff/ClimApp/wiki/onboarding-complete)       | Onboarding completed mark | boolean |          |

----
### [Preference template](https://github.com/frksteenhoff/ClimApp/wiki/preference-template) 

