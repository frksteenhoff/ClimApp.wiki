| Physical name                                                | Logical name | Type         | Comment   |
| -------------------------------------------------------------|:-------------|:-------------|:----------|
| Weight                                                       | User's weight| double       |           |

## Description
Setting the user's weight in the chosen unit. The weight will always be converted to SI-unit, kg, in order to be used in other calculations.

### Example
User inputs weight 147 in his preferred unit pounds(lbs), this is stored as 67 kg, but converted into 147 lbs in all views for the user to see.

## Value Set 

Floating point values in range 50kg - 350kg

## Where in the code?
* OnboardingFragment_Weight.java [https://github.com/frksteenhoff/ClimApp/blob/master/ClimApp/app/src/main/java/com/example/android/climapp/onboarding/OnBoardingFragment_Weight.java](https://github.com/frksteenhoff/ClimApp/blob/master/ClimApp/app/src/main/java/com/example/android/climapp/onboarding/OnBoardingFragment_Weight.java)
* SetWeightActivity.java [https://github.com/frksteenhoff/ClimApp/blob/master/ClimApp/app/src/main/java/com/example/android/climapp/settings/SetWeightActivity.java](https://github.com/frksteenhoff/ClimApp/blob/master/ClimApp/app/src/main/java/com/example/android/climapp/settings/SetWeightActivity.java)