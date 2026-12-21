<a href="https://play.google.com/store/apps/details?id=in.edutechsrm.app"><img src="media/campus.webp" width="100%" alt="EdutechSRM — Your campus companion for Android" /></a>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=in.edutechsrm.app"><img src="media/google-play.png" width="136" alt="Get EdutechSRM on Google Play" /></a>
  <a href="https://github.com/coderaarav12/edutechsrm-android/releases/latest"><img src="media/releases.svg" width="136" alt="Release notes" /></a>
  <a href="https://www.edutechsrm.in"><img src="media/web.svg" width="136" alt="Web dashboard" /></a>
</p>

# EdutechSRM for Android

Check which room you’re headed to, see how many classes you can miss, and find notes for your next exam. EdutechSRM brings your SRMIST timetable, attendance, marks and campus tools together on Android.

**Just exploring?** Open the demo to try the app with fictional student data. You can browse the timetable, check course details and try different themes before signing in.

## From the first class to the last

<p align="center">
  <img src="media/home.webp" width="32%" alt="Home screen showing today’s five classes and academic summary" />
  <img src="media/timetable.webp" width="32%" alt="Timetable with rooms, instructors and breaks between classes" />
  <img src="media/attendance.webp" width="32%" alt="Attendance by course, with the number of classes safe to miss" />
</p>

- **Before class** · Check the day order, room and instructor. Swipe up for the rest of the day or switch to the weekly grid.
- **Between classes** · Search by course abbreviation to find notes and past papers. Try a planned absence in the attendance simulator before taking leave.
- **After class** · Review internal marks by assessment, check semester grades and try different grade combinations in the CGPA calculator.

## Beyond the timetable

<p align="center">
  <img src="media/marks.webp" width="32%" alt="Internal marks and grades for each course" />
  <img src="media/widgets.webp" width="30.4%" alt="Android home screen widgets for classes, scores and the calendar" />
  <img src="media/explore.webp" width="32%" alt="Campus places, faculty search, planner and mess menu" />
</p>

Pin a widget for your next class or today’s mess menu. Find faculty and campus destinations, turn on class reminders, or change the look of your dashboard in Studio.

## How it’s built

| Layer | Technology |
| --- | --- |
| Interface | Flutter and Dart, with Material components and custom themes |
| App state | Riverpod providers for sign-in, preferences and widget updates |
| Android integration | Kotlin and Flutter platform channels for home screen widgets and reminders |
| On-device storage | Flutter Secure Storage for credentials, Shared Preferences for settings |
| Device features | Local Auth for biometric unlock, Geolocator for nearby campus places |

## Install and update

Install EdutechSRM and get updates through Google Play. This repository hosts screenshots and release notes. The application source is private.

<sub>Built by [Aarav Goel](https://github.com/coderaarav12) · [Privacy policy](https://edutechsrm.in/privacy)</sub>

<sub>EdutechSRM is an independent student project. It is not affiliated with or endorsed by SRM Institute of Science and Technology.</sub>
