## Learning Outcome

_"Design thinking is a process for creative problem solving."_

In this learning outcome, which is **Software**, I have to show that I can implement high quality applications using designs and programming languages on both (mobile) client and server side.

![coding-project-1884980-1597918](uploads/c8c36b49dde4d13acebed3913133fbac/coding-project-1884980-1597918.png)


# Duo Project #1 - PWA and HCD
Our first real challenge for this semester as Duo group was to create a **PWA** (Progressive Web Application) while applying knowledge about Human Centered Design **(HCD)**.

After we were done with the **Design** phase (if you are curious to see more about it, please refer to [Design Page](Design) in the wiki) our next step was to implement our idea using the languages: HTML, CSS, JAVASCRIPT and to transform the website into a <b>PWA</b> (Progressive Web Application)!

#### Our process

As I mentioned before, our task was to create a <b>PWA</b> from our design. But before we could transform it, we had to first create a website version of our app concept! Nikita and I decided we should code the most important pages of our app because of the short time we have left, so we can truly confirm our app's purpose. 

##### The coded pages are:

- Homepage (From here users have access to a button that directs them to the most important feature of the app, the Map page, they also have a discount section, the latest news section, the schedule of the mall and a "Request an Uber" button)
- Map Page (Here users can find a specific store's location, find stores)
- Profile Page (Users can see their favorite stores, friends and personal info)
- Friends Page (Users can access the feature of finding their friends in the mall and add friends)
- Choose a mall page (Here users can choose the mall they are currently visiting so they can get access to the full app)

Not everything mentioned above is working in the coded app, but if we would have had more time, we would have surely implemented those features.

We have divided those pages between the two of us, so we can code more efficiently and quickly. I coded the <b> Homepage, Map page and the Choose a mall page</b>

Our Duo created a **GIT** so we can upload the pages we coded. To check it out, please click [here](https://git.fhict.nl/I461780/mallify-app).

##### The programming languages used are:

- HTML
- CSS
- JavaScript

The way we decided to work was to put every HTML file and its CSS file into a folder along with pictures. This led to some difficulties on our part. We could not link all the pages, so we could not create the PWA. To show that we can still create a PWA, we decided to just do the Homepage. 

Before we could create the PWA, we have uploaded all the pages in FileZilla and created website version of our app. And of course we generated a manifest file with details about logos, background color and name of the app. We also created a service worker JavaScript file, so we could give all the right vitamins to the website!

Here is the link to the website! https://i461780.hera.fhict.nl/Mallify%20APP/Choose%20a%20mall%20Page/index.html

And as I mentioned before we could do only the Homepage as a PWA:
[Mallify PWA](https://i428457.hera.fhict.nl/Homepage/)

It was a pleasure to work together with Nikita and learn more about coding. We had difficulties, and we learned a lot from this experience. I still have to improve my programming skills, for sure!

# Duo Project #2 - UXD and Android

Our second Duo project was all about the world of **Android** and how we can apply UXD theories (for example gamification) in our own Android app! This project lasted 4 weeks and in these weeks we went through all the steps of **Design Thinking**, so we can create a good app.

It is Android Time! We had to use for the second project the programming language: **Kotlin**  and **XML** in **Android Studio**.

![54206282-a8fc9780-44e0-11e9-8614-a5d7bcd46195](uploads/9e64161b0be55a3b05b3533ea1758b4f/54206282-a8fc9780-44e0-11e9-8614-a5d7bcd46195.png)

For this project, we were able to code 3 pages:

- Homepage
- Location Page
- Group Activity Page with filtering


### Coding Time!

![Screenshot_2022-04-15_152218](uploads/3a261224d2a2349c5d6386379f0ce5b9/Screenshot_2022-04-15_152218.png)

Here we have an overview of the Main Activity page. We have the navigation bar prepared and as a preview we have the Homepage put together. You can also see all the files that are in the project.

One thing I want to highlight is the filtering option in this app. For mock-up purposes, we made only one button work that when you tap on it, it will show you one activity out of 3.

![Screenshot_2022-04-15_152448](uploads/8313ff5124a8adc54b762ad3f926a114/Screenshot_2022-04-15_152448.png)

We created a list adapter for the filtering option. Each activity box has a variable for time, date, distance, title and so on. We can generate those through *arrayOf*. Like this we do not have to manually change for each box the title and other elements in the design mode of Android Studio. 

```
val imageId = intArrayOf(
            R.drawable.group_626, R.drawable.concert, R.drawable.picnicpng
        )
        val title = arrayOf(
            "Let's go hiking!",
            "Let's meet at the concert!",
            "Picnic in the park",
        )

        val nrPeopleText = arrayOf(
            "8/10",
            "9/11",
            "10/10"
        )

        val filterText = arrayOf(
            "Sport",
            "Outdoor",
            "Music"
        )
        val kilometres = arrayOf(
            "10km",
            "5km",
            "2km"
        )
```

And here is the code for when the button is clicked, it can change its colors. 

```
 val buttonClick = binding.exampleFilter
        buttonClick.setOnClickListener {
            buttonClick.isSelected = !buttonClick.isSelected
            if (buttonClick.isSelected) {
                buttonClick.setBackgroundColor(Color.parseColor("#17E7AB"))

            } else {
                buttonClick.setBackgroundColor(Color.parseColor("#5A595D"))

            }
            loadListView(container, binding)
        }

        loadListView(container, binding)
        return root
    }
```

Click [here](https://git.fhict.nl/I428457/t-r-a-v-e-l-p-a-l-duo-project-2.git) to check out the full code of this project in our **GIT Repository**.