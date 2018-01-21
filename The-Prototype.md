## Requirements
* A first draft on the layout/desgin of the app
  * Screen shots at the bottom of this page
* Basic user setup step (getting the required user information)
  * Age/date of birth (input)
  * Gender (input)
  * BMI (calculated field)
  * Height (input, in meter)
  * Weight (input, in kg)
  * More fields will be added to the beta-version of the app for user-testing
* Login with social media (Single-sign-on, OAuth2 and social logins)
  * [Google](https://developers.google.com/identity/sign-in/android/start) 
  * Facebook
  * [Single sign-on](https://github.com/auth0-blog/blog-android-social-login-sample)
* Connecting the app to climate information
  * [Deutsche Wetterdienst Open Data](https://www.dwd.de/EN/ourservices/opendata/opendata.html) 
  * [Open Weather Map](http://www.openweathermap.org/)
  * [Asynchronous tasks in Android](http://abhiandroid.com/programming/asynctask)
* User-specific model calculations based on user input

To start out, the app will be developed in Java. As we get to the final version, the app should be available for both Android and iOS devices. In order to make it easy to work with both platforms, the recommended Kotlin, will be used as the bridge for conversion between Android and iOS.

### Links
The current status on the project is logged in [Projects](https://github.com/frksteenhoff/ClimApp/projects/1). This Kan-Ban Board shows what is in pipeline in "to do", what is currently being worked on "in progress" and what is done, "done". Under [Issues](https://github.com/frksteenhoff/ClimApp/issues), you can find the current status on impediments, if any.

#### Technical
* An introduction to [Android Studio](https://developer.android.com/studio/intro/index.html)
* [Preference settings in you app](https://www.101apps.co.za/index.php/articles/preference-settings.html)
* [Social Logins](https://auth0.com/blog/how-to-authenticate-on-android-using-social-logins/)
* [Android Developer Documentation](https://developer.android.com/index.html)
* [Kotlin for Android Development](https://kotlinlang.org/docs/reference/android-overview.html)
* [Kotlin tutorial](https://try.kotlinlang.org/#/Examples/Hello,%20world!/Simplest%20version/Simplest%20version.kt)
* Book on APIs (only licensed to Henriette)
* [Fetching URL content in Java](https://docs.oracle.com/javase/tutorial/networking/urls/readingURL.html)
* [Open Weather Data API](https://openweathermap.org/api)
* [App Prototyping](https://www.invisionapp.com/)
  * [Public share link](https://invis.io/W3EQCCGSN) - FOR YOU

#### Design/Inspiration
* [Google's Material Icons](https://material.io/icons/)
* [Google Cards](https://developer.android.com/training/material/lists-cards.html)



<img src="https://github.com/frksteenhoff/ClimApp/blob/master/img/android.svg"     alt="android" width="40"  height="60">
<img src="https://github.com/frksteenhoff/ClimApp/blob/master/img/kotlin-2.svg"    alt="kotlin"  width="120" height="60">
<img src="https://github.com/frksteenhoff/ClimApp/blob/master/img/GitHub-Mark.png" alt="github"  width="60"  height="60">

## Status
<img src=https://github.com/frksteenhoff/ClimApp/blob/master/Conceptual%20drawings/Conceptual%20drawing%20-%20fragments.png alt="github"  width="800"  height="700">

#### Short description of work 
I have now implemented the connection and retrieval of weather data from Open Weather Map. The app is using dummy coordinates (hard coded values) until the coordinates of the phones is implemented. 

I have created login for different social media accounts and the layout for the user to input his/her own characteristics such as age, gender, weight, fitness level etc. These will get icons to match their description and each of the settings will be clickable such that the user can set the different values. Some of them will have a default value (at least in the different models, if nothing is set).

One of my focus areas right now is the dashboard, where the most important information for the user will be displayed.

The layout is definitely open for discussion, please write me if you have some good ideas or improvements.

#### Screen shots of some of the screens in the app.

Get a more thorough description in the InVision app preview [ClimApp project in Invision](https://invis.io/W3EQCCGSN)


<img src="https://github.com/frksteenhoff/ClimApp/blob/master/img/Screenshot_1516567726.png" alt="Splash Screen" width="220">
<img src="https://github.com/frksteenhoff/ClimApp/blob/master/img/Screenshot_1516571426.png" alt="Settings_gender" width="220">
<img src="https://github.com/frksteenhoff/ClimApp/blob/master/img/Screenshot_1516571452.png" alt="Settings_start" width="220">

<img src="https://github.com/frksteenhoff/ClimApp/blob/master/img/Screenshot_1516572431.png" alt="Navigation" width="220"><img src="https://github.com/frksteenhoff/ClimApp/blob/master/img/Screenshot_1516573934.png" alt="Navigation" width="220">