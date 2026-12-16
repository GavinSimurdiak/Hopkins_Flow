# HopkinsFlow

**See how crowded campus is before you leave.** A web and mobile (iOS/Android) app that helps Johns Hopkins students find quiet places and times, built by a 5-person team, SAIGA, for JHU's Object-Oriented Software Engineering class.

> This repository documents the project and my work on it. It does not contain the application's source code.

## Demo

[![Watch the HopkinsFlow demo on YouTube](https://i.ytimg.com/vi/lb8CMrBvO_A/hqdefault.jpg)](https://www.youtube.com/watch?v=lb8CMrBvO_A)

![HopkinsFlow landing page with the campus congestion map](Images/landing_page.png)

## About the Project

SAIGA has developed an innovative means for Johns Hopkins students to see how
crowded campus is before they leave. HopkinsFlow is an app with a live map of
the Homewood campus covering thirty-one locations: Brody Learning Commons,
the Ralph S. O'Connor Recreation Center, Gilman, the MSE Annex, the Fresh Food
Café, Mudd, Levering, the Bloomberg Student Center, the Milton S. Eisenhower
Library, Jenkins-Mergenthaler, Remsen, Ames, Hodson, Clark, Latrobe, the Wyman
Park Building, Krieger, Shaffer and Croft (one outline), Bloomberg, Maryland,
the Newton White Athletic Center, Macaulay, Dunning, Garland, Barton, Hackerman,
Malone, Shriver, Olin, the Beach and the Baltimore Museum of Art. Each building
is colored by its current congestion level: green (Low), yellow (Medium), red
(High), gray when it is closed, or blue when there is no data. Tapping a
building shows its report count, capacity, percent full, and when the data was
last updated.

The congestion levels come from the students themselves. While the app is open,
it checks the phone's location every 30 seconds. If the phone is inside a
tracked building, the backend records one anonymous presence report. Reports
have no user ID, the coordinates are never stored, and old reports are deleted
automatically, so no one's location history is kept.

## Features

- **Live congestion map** with tappable building outlines and opening hours
- **Historical busyness** chart for each building
- **Find a quiet spot** nearby for studying, eating or the gym
- **Smart scheduling** that fits your tasks around your Google Calendar at the least crowded times
- **Favorites**, with mobile notifications when a favorite building quiets down
- **Campus events and closures** for each building
- **Feedback form** that sends reports to the team's Slack
- **Five color themes**

## My Role

I focused on the frontend and visual design, turning the systems my teammates built into what users see and touch.

- Map building polygons and their tap interaction, information sheet and historical busyness chart
- Navigation bar, application logo, visual styling and color themes
- Landing page with an integrated map, and the About page
- Scheduling tab, login display and error messages, favorites list and feedback form
- Creating and maintaining the project's UML diagrams
- Smaller tasks in the initial backend setup and the scheduling algorithm

I used Claude Code throughout, including design skills for the interface and the logo. More in [my takeaways](Personal_Takeaways.md).

## Architecture

One Expo codebase serves iOS, Android and web. It talks to an Express API, which stores data in Supabase PostgreSQL and connects to Google (login and Calendar), Expo push notifications and Slack. The web app and the backend redeploy on each push to `main`.

![UML diagram of HopkinsFlow](Images/uml.png)

<details>
<summary>More screenshots: database tables and Slack feedback</summary>

![Supabase database tables](Images/supabase_table.png)

![A feedback submission arriving in Slack](Images/slack_feedback.png)

</details>

## Built With

- APP: [Expo](https://expo.dev) (SDK 57) and React Native, TypeScript,
  Expo Router for navigation, and `expo-location` for GPS
- MAPS: [Mapbox](https://www.mapbox.com) (`@rnmapbox/maps` on iOS and
  Android, `mapbox-gl` on web)
- BACKEND: Node.js, [Express](https://expressjs.com) 5, TypeScript, and
  `googleapis` for the Google Calendar connection
- LOGIN: Google sign-in (OAuth 2.0, combined with Google Calendar access),
  opened in the app with `expo-web-browser`; the backend issues its own session
  token (a JWT via `jsonwebtoken`), stored with `expo-secure-store` on phones
  and `localStorage` on web
- HOSTING: [Render](https://render.com) for the backend,
  [EAS Hosting](https://docs.expo.dev/eas/hosting/introduction/) for the web app
- DATABASE: [Supabase](https://supabase.com) PostgreSQL with PostGIS and
  `pg_cron`, accessed through [Drizzle ORM](https://orm.drizzle.team) and
  `postgres.js`
- TESTING: the Node.js built-in test runner (`node:test`) with `tsx`, and
  `xcrun simctl` for simulated locations

## Challenges and Limitations

- The congestion data shown is mostly seeded test data; we have not yet collected data from real users at scale
- We could not publish to the Apple App Store or Google Play Store, and hardware limits kept some of us from testing on iOS or Android
- Free hosting tiers limited CPU and compute capacity
- Nolan's dining hall is not mapped because it overlaps the Scott Bates Commons dormitory

## What's Next

- Collect data from real users to build accurate history
- Tune capacity thresholds using that data
- Possibly expand to the Peabody campus or other universities

## What I Took Away

- Communicate constantly, check in with teammates, and ask professors and TAs for advice
- Plan and discuss before implementing; in hindsight, we would have set up mobile testing and login from the first iteration
- Collecting location data carries ethical risks that have to be designed around
- UML is a practical way to read a large codebase as a set of connected parts
- I learned to explain all of this at a high level to people outside the project

## More

- [Personal takeaways](Personal_Takeaways.md)
- [Contribution reports](Contribution_Reports.md)
- [Team retrospective](Retrospective.md)
- [Final presentation (PDF)](Images/presentation.pdf)

## Team SAIGA

- **Gavin**: frontend, visual design and UML
- **Ashley**: backend, database, accounts and calendar
- **Sophia**: events, closures, notifications and search
- **Atticus**: scheduling algorithm, campus mapping and crowd data
- **Isaac**: building polygons, opening hours and testing
