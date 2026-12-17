# Building Epic Workouts

**Ryan Hallamon · Personal training and fitness management · December 2026**

<img src="images/homepage.jpg" alt="The black and gold gym photograph from the Epic Workouts homepage" width="100%">

**“What should I do when I walk into the gym today?”** I’ve been a personal trainer since 2018. I wanted to give people a useful answer to that question even when I couldn’t be there to coach them.

**My goal** was to help people build a routine they could stick with. Epic Workouts lets you pick a free workout for home or the gym, ask a follow-up question and look back at what you did last time.

[My first sketch](#my-first-sketch) · [Mock interviews](#mock-interviews) · [The build](#the-build) · [Two fixes](#two-fixes) · [Testing](#testing)

## My first sketch

<img align="right" src="images/planning-notes.png" alt="My handwritten planning notes about muscle groups, gym access, workout history and motivation" width="40%">

I started with a sheet of notebook paper. I wrote down the questions I’d ask someone before picking their first exercise.

- What part of your body do you want to work on?
- Where do you train, and what equipment can you use?
- What have you tried before?
- What keeps training fun enough to come back tomorrow?

The first two questions shaped the workout picker. The third became a training log. The last one gave me an idea for optional gym memes by email. I want us both smiling when you reach your goal.

<br clear="both">

## Mock interviews

*These are two fictional conversations based on my planning notes. They illustrate the questions behind the design.*

### A beginner training at home

**Ryan** · What usually gets in the way of starting a workout?

**Beginner** · I find a routine I like, then the first move needs a machine I don’t have. What are you looking for when you ask where I train?

**Ryan** · I want to know what you can use right now. If you have a little floor space and a wall, I can give you a leg workout you can finish at home.

**Design choice** · Put the home and gym options up front. Show the exercises before asking anyone to create an account.

### A member returning to the gym

**Ryan** · What do you look for in your phone between sets?

**Member** · The weight I used last week. I’m always scrolling through old notes to find it. What do you want your site to do for me when I come back?

**Ryan** · Open on today’s workout. If you want last Thursday’s numbers, pick Thursday. When you come back to today, you’ll have a clean space to record your next set.

**Design choice** · Keep each workout on its own date and let people jump straight to days with saved entries.

## The build

### December 16 · The first version

The original homepage offered one-on-one training at **$80 per session** and a six-month program. I built a checkout flow, a workout tracker, a food log and a chat box. I chose black and gold to give the site a polished look, but the first photo treatment washed out the pictures. I kept the colors on the headings and buttons and brought the original color back to the photos.

| First design | Original color restored |
| :---: | :---: |
| <img src="images/original-design.png" alt="Earlier website screenshot showing a muted gym portrait" width="395"> | <img src="images/full-color.jpg" alt="The same gym portrait in full color" width="233"> |

I also added a date picker to the food log. That made it possible to revisit a meal and see that day’s calories, protein, carbs and fat together.

### December 17 · A free workout first

I changed the first decision on the homepage. Visitors now choose what they want to work on and where they’ll train. Anyone can see a session for free. A free account lets them save it.

Here’s one path I checked in the workout picker.

| Step | What the visitor chooses or sees |
| --- | --- |
| Choose a goal | Get Stronger & More Defined |
| Choose a setting | Home |
| Select experience and focus | Beginner · Lower body |
| View the five exercises | Bodyweight squat, glute bridge, wall-supported reverse lunge, bodyweight hip hinge and supported calf raise |
| Record the session | Enter the sets and reps actually completed, then save all five exercises together. |

## Two fixes

### The coach gave an arm workout for a leg goal

<img align="right" src="images/first-coach.png" alt="Early chat screenshot showing the request for bigger legs and the incorrect Arms response" width="40%">

I typed **“i want bigger legs”** and got **“Arms · Home”** plus a lunch suggestion. The reverse happened with arm requests, too.

The early keyword matcher gave too much weight to “bigger.” The routine builder also added leg and core exercises to an arm day.

I changed the local matcher to look for the muscle someone actually named. I connected the chat to OpenAI so it could answer follow-up questions using the recent conversation. If the connection fails, the site labels the local reply.

In a live test, **“big arms”** produced curls and triceps extensions. I then asked for **“bigger legs”** in the same chat and got squats, Romanian deadlifts, leg curls and calf raises.

<br clear="both">

### Yesterday’s workout followed me into today

I selected December 18 and could still see exercises from December 17. The database had saved the right dates. The screen was displaying the entire history.

I reused the food log’s date controls for workouts and checked the same two days again.

| Action | Result in the browser |
| --- | --- |
| Open December 17 | All seven saved exercises appeared. |
| Move forward to December 18 | The workout list and entry fields were empty. |
| Start a five-exercise workout | The form kept December 18 as the selected date. |
| Jump back to December 17 | All seven exercises were still there. |

## Testing

**16 automated tests passed** on the December 17 version. They covered account separation, saved workouts and meals, muscle selection, coach fallback behavior and a simulated midnight change. I also checked the date picker in the browser and tested the live chat separately.

The website uses HTML, CSS and JavaScript. AJAX updates the journals without reloading the page. A Node.js and Express server saves entries in SQLite and handles requests to OpenAI.

**My next test** would be to hand someone a phone and ask them to find a home workout, record it and pull it up the next day. I’d watch where they pause before explaining anything. That’s where I’d start the next round of changes.

---

*Project record based on my planning notes, screenshots, eight website commits and test results from December 16 and 17, 2026. The mock interviews are illustrative. The website source and account data stay private.*
