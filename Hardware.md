## Learning Outcome

_"Design thinking is a process for creative problem-solving."_

In this learning outcome, which is **Hardware**, I have to show that I can employ relevant mobile hardware.

![L255-512](uploads/b39f0461d90c4b660aaf29dadec2acf3/L255-512.webp)


# Duo Project #2 - UXD and Android

Our second Duo project was all about the world of **Android** and how we can apply UXD theories (for example gamification) in our own Android app! This project lasted 4 weeks and in these weeks we went through all the steps of **Design Thinking**, so we can create a good app.

For this learning outcome I will go through the hardware features we added to the app and also show some code snippets!

Because we had to create an android app for this project, we of course used **Android Studio** for this!
It was a such a great opportunity to see what goes into creating an android app and how the coding process is. I had fun coding the pages and see how I can use the GPS to see my own location.

![android-studio-logo-hero_ITvLb9SXwyXu](uploads/14cdd56bc6fa5c2a7e0d711633cc1a9f/android-studio-logo-hero_ITvLb9SXwyXu.webp)

We coded 3 pages of Travel Pal, so we could concentrate on hardware because it was something new for us. 
With Travel Pal, the user can see their location, and they can get notified if an ongoing event is near them!

So in short, the hardware we implemented into our Android app are:

- LocationManager
- NotificationManager
- VibratorManager

```
 if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
                notificationChannel = NotificationChannel(channelId, description, NotificationManager.IMPORTANCE_HIGH)
                notificationChannel.enableLights(true)
                notificationChannel.lightColor = Color.GREEN
                notificationChannel.enableVibration(true)
                notificationManager.createNotificationChannel(notificationChannel)

                builder = Notification.Builder(this, channelId)
                    .setSmallIcon(R.drawable.ic_launcher_background)
                    .setContentText("There is an event close by!")


```
Above, we can see the code which enables one of the features of the app: a notification manager that warns the user when an event is close by. I hardcoded the location of a fictional event so when I am close to the event a notification will pop up saying: "There is an event close by!". The phone also vibrates if the user turned on sound and vibration on in their phone. 

Below you can see the **harcoded location of the event**:

```
 var targetlocation = Location(LocationManager.GPS_PROVIDER)
        targetlocation.latitude = 51.44654555
        targetlocation.longitude = 5.5034751
        targetLocationText= findViewById(R.id.nearestEventLocationText)
```

We had to calculate the distance between the user and the event so that if the user is close to the event, it will send the notification!

If you want to see more of the code, you can check it out in the Android Project > UserLocation (Kotlin Class file).

#### GIT Repository

To see the code and how the app works, please check out our GIT project and check the **TravelPalFinal folder**.  

[GIT Repository](https://git.fhict.nl/I428457/t-r-a-v-e-l-p-a-l-duo-project-2.git)

#### Download Process of the app

Are you interested in the downloading process?   
  
Click the link below to view the screenshots of the installing process and the application itself.   
[Android Application - Screenshots](https://drive.google.com/drive/folders/1tm2O-8CnpnSp-jo9pue9mAs4SLCOfAgA?usp=sharing)
   
Screenshots Explanation:

1. **Step 1 till Step 4** (of the screenshots) are about the download - and installation phase of the application.
1. **Step 5** shows the Homepage.
1. **Step 6 and Step 7** show the LocationManager at work. I apologize for the misplaced longitude and latitude on the Android device I used. Maybe the longitude and latitude are perfectly centered on your Android device.
1. **Step 8** shows where the notifications would be for the Notificationmanager, but as you can see, I didn't receive any notifications because I'm too far from the nearest event.
1. **Step 9 and Step 10** show the Group Activity Page, and on Step 10 specifically, you can see how the filtering works when the *Sports* category was clicked.