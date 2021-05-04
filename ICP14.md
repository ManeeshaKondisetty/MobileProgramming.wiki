# Mobile Programming-ICP14

***

# Task:  Working with Calendar View feature to create an event

***
In this ICP I have gained hands-on experience with the Calendar View feature in android.

Using calendar view, the date selected by the user can be extracted easily with getDate() method.

In this application, the user can select the date on which the event should be created on the calendar. 

Initially, Today's Date will be displayed above the calendar.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP14/Notification/app/src/main/res/drawable/ss1.png)

When the date selection is made, the Date selected will be displayed above the calendar.

```
calendar.setOnDateChangeListener(new CalendarView.OnDateChangeListener() {
            @Override
            public void onSelectedDayChange(@NonNull CalendarView calendarView, int year, int month, int dayOfMonth) {
                String DateSelected
                        = (month + 1) + "/"
                        + dayOfMonth + "/" + year;
                dateTimeDisplay.setText(DateSelected);
                description.setText("Date Selected:");
            }
        });
```

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP14/Notification/app/src/main/res/drawable/ss2.png)

For example, let us consider the date to be May 31st,2021.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP14/Notification/app/src/main/res/drawable/ss3.png)

After selecting a date, the user can click on the Add Event button below. Available calendar options on the device will be shown.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP14/Notification/app/src/main/res/drawable/ss4.png)

Once the desired calendar is picked, the User will be routed to the create event page of the calendar with the selected date. Some other fields are pre-filled in the code like event name, location, etc.

Code snippet to retrieve the date and formatting is provided below.

```
dateTimeDisplay = (TextView) findViewById(R.id.date);
        description=(TextView) findViewById(R.id.datetext);
        calendar = (CalendarView)
                findViewById(R.id.calendarView);
        dateFormat = new SimpleDateFormat("MM/dd/yyyy");
        String selectedDate = dateFormat.format(new Date(calendar.getDate()));
        dateTimeDisplay.setText(selectedDate);

```

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP14/Notification/app/src/main/res/drawable/ss5.png)

After the details are verified or updated user can vie the created event on the calendar.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP14/Notification/app/src/main/res/drawable/ss6.png)

**Generating APK**

Select Build → Generate Signed APK(Android Packaging Kit) from your Android studio. Choose create a new key store to store your application.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP14/Notification/app/src/main/res/drawable/apk4.png)

After completing the above step-by-step procedure, and build is successful, you will see a pop up on the bottom of your screen.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP14/Notification/app/src/main/res/drawable/apk5.png)

APK file and Key file will be generated and can be viewed in your designated location.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP14/Notification/app/src/main/res/drawable/apk3.png)



