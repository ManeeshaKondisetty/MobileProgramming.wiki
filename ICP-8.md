# Mobile Programming-ICP8

***

# Task: Build a simple login application 

I have designed a basic login application on Android Studio using Kotlin.

Login Screen consists of two text fields where the user should enter username and password respectively.

After entering the details user can click on the Login button to land on the Home Screen. If a user forgot the password, the user can click on "Password hint". If the user has to sign up, the user can click on "Sign up". Below is the screenshot of the Login Screen.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP8/app/src/main/res/drawable/ss1.png)

If the user enters an incorrect username or password, a toast message will be displayed.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP8/app/src/main/res/drawable/SS2.png)

When a user forgets the password, he can use the "Password hint" option. Then the hint will be displayed as a toast message.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP8/app/src/main/res/drawable/ss3.png)

After entering the correct username and password, the user will land on the home screen with a welcome message and logout button. 

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP8/app/src/main/res/drawable/ss5.png)

I have used Intent for Activity routing.

```
                var navigate:Intent= Intent(this,HomeScreen::class.java)
```

 I have used data bundling to send the username from MainActivity to HomeScreen activity. Username is used to display a welcome message which will personalize the application.

```
                var dataBundle:Bundle= Bundle()
                dataBundle.putString("alpha", usernamecheck)
                navigate.putExtras(dataBundle)
```
