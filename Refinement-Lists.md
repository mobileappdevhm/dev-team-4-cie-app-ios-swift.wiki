## Architecture

| Issue Title   | Issue Description| Approved |
| ------------- |:----------------:| --------:|
| |  | |
| |  | |
| |  | |
***
## User Interface

| Issue Title   | Issue Description| Approved |
| ------------- |:----------------:| --------:|
| Convert UIDesign into typical iOS Design|Check following Link: [UIDesign](https://www.figma.com/file/LIvZQnfyBeJ4f9J6j4LV4Z/CiE-App) and change into typical iOS Design using the iOS icons| |
|Implement CoursesViewModel|Visible list of courses with name and basic information. Be able to scroll down through them.| |
|Implement MapViewModel |Campus location information visible. | |
|Implement TimeTableViewModel|Visible timetable containing courses enrolled in this semester. Export button for exporting the timetable to iCal, pdf, etc.||
|Implement FavoritesViewModel|Button or gesture that bookmarks a course and offers visual feedback on completed action. List of bookmarked courses visible and scrollable.||
|Implement SettingsViewModel|Submission of the courses to the corresponding registration authority possible. Visual feedback on result of submission attempt (correct or failed). Instructions to follow after finishing the action: On success, if further actions on Primuss or elsewhere necessary, detail them. On failure, tell user to try again later or advice on how to possibly solve the issue. Alerts when there are conflicts between courses.||
***
## Usability / Flow

| Issue Title   | Issue Description| Approved |
| ------------- |:----------------:| --------:|
| Bookmark courses | Ability to bookmark courses and have a list of all the bookmarked courses  | |
| View description of classes | See all details (time, place, lecturer, state(open or closed)) of a class | |
| Shopping cart | Ability to get a shopping cart with all chosen courses for the semester checked for failures or time overlap etc. | |
| Keep track of accumulated credits | overview about the earned credits and certification warning (not enougt credits) |
***
## API

| Issue Title   | Issue Description| Approved |
| ------------- |:----------------:| --------:|
|View Lecturers contact data |Implement a Link to the specific Site of the Lecturer (if possible dynamically)| |
|Sign up for courses |Write a Gateway that will communicate with the Sign Up API, or provide a way to let the user manually (as easy as possible) sign up for courses he chose| |
|See timetable for CiE this semester | Investigate if we can update the schedule of our User using the Nine API | |
|View courses enrolled in previous semesters | Investigate if the API of Nine exposes previously taken courses | |
|Scroll list of courses | Investigate if the API of Nine has a update Call for all or specified courses of the current Semester | |
***