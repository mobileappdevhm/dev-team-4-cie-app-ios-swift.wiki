## Architecture

| Issue Title   | Issue Description| Approved |
| ------------- |:----------------:| --------:|
| List Data-Storage | Add a Lecture-List data-container to the CoursesViewModel class | |
| Create Lecture class| Create a model class for Lectures and implement skeleton of values needed in it. | |
| Create a Search Service class | Create a search engine that can be used to browse through the catalog of Lectures | |
| Map Storage | Investigate the proper way to handle maps in iOS and create a ticket for this task | |
| Import the ReactiveX framework | For updating and dynamic fetching of data RxSwift could be an option import it | |
| Come up with an Update design| Design a infrastructure that fetches dynamic data from the fetching mechanism for the API  | |
| Create a user model class | store users preferences and data in a model class...therefore create the class here | |
| Find out how to Store data on iOS|Investigate how to store values longer than the applications livecycle on iOS | |
| Create a shoppingcart model class |store current user chosen values in it | |
| Create a user model class |  a class repesenting the user| |
| Create userStatsService| Create a Service that calculates and requests previous or needed Ects, CiE Points...  | |

***
## User Interface

| Issue Title   | Issue Description| Approved |
| ------------- |:----------------:| --------:|
| Convert UIDesign into typical iOS Design|Check following Link: [UIDesign](https://www.figma.com/file/LIvZQnfyBeJ4f9J6j4LV4Z/CiE-App) and change into typical iOS Design using the iOS icons| |
|Implement CoursesViewModel|Implement a list of the courses, implement divider to divide the courses, implement ScrollBar to scroll through courses, be able to click on details for courses, be able to add courses to the favorites| |
|Implement MapViewModel |Implement clickable Maps (zoom in and out), implement a line for google maps navigation, implement a line for MVV navigation| |
|Implement TimeTableViewModel|Implement a list for the timetable, implement a ScrollBar, implement dividers, implement an export button for exporting the timetable to iCal, pdf, etc.||
|Implement FavoritesViewModel|Implement a list of chosen courses, implement a ScrollBar, be able to unclick the hearts, implement a button for submitting chosen courses||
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