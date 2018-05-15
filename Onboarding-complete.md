
| Physical name                                                | Logical name | Format       | Comment   |
| -------------------------------------------------------------|:-------------|:-------------|:----------|
| onboarding_complete                                          | Is onboarding completed mark | boolean |           |

## Description
Mark for whether user has completed onboarding or skipped during any of the input stages. 
* If the user has exited the onboarding, the onboarding will show up the next time the user opens the app.
* If the user has completed all parts of the input steps, the onboarding will not appear on reopening of the app.

### Example

## Value Set 

| Value  | Description | Comment   |
| -------|:------------|:----------|
| false  |             | *default* |        
| true   |             |           |         

## Where in the code
<Add link to the code where this information is being used>

* DashboardFragment.java [https://github.com/frksteenhoff/ClimApp/blob/master/ClimApp/app/src/main/java/com/example/android/climapp/dashboard/DashboardFragment.java](https://github.com/frksteenhoff/ClimApp/blob/master/ClimApp/app/src/main/java/com/example/android/climapp/dashboard/DashboardFragment.java)