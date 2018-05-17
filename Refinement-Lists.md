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
|Implement CoursesViewModel|Implement a list of the courses, implement divider to divide the courses, implement ScrollBar to scroll through courses, be able to click on details for courses -> implement a contact button and a heart to add it to the favorites, be able to add courses to the favorites(hearts)| |
|Implement MapViewController |Implement clickable Maps (zoom in and out), implement a line for google maps navigation, implement a line for MVV navigation| |
|Implement TimeTableViewController|Implement a list for the timetable, implement a ScrollBar, implement dividers, implement an export button for exporting the timetable to iCal, pdf, etc.||
|Implement FavoritesViewController|Implement a list of chosen courses, implement a ScrollBar, be able to unclick the hearts, implement a button for submitting chosen courses||
|Implement SettingsViewController|Implement a login/logout button, implement an expandable list of taken courses, implement an expandable list of results(correct or failed)||
|Create a AlertController or Factory | Decide if we either need a factory for multiple alerts or just a AlertController to adjust look and feel....Suggestion: play around with the native alert as well we could go for an all native look.||
***
## Usability / Flow

| Issue Title   | Issue Description| Approved |
| ------------- |:----------------:| --------:|
| Bookmark courses | Create a bookmarkicon. With short click on the icon the Wishlist appears and the user can delete an manage the courses   | |
| View description of courses| See all important details with a click on the course-item (in popupwindow or or in a expandable list) | |
| Shopping cart | location for the finally selected courses with manual export function (how to subscribe on primus step by step) | |
| Keep track of accumulated credits | overview in the cart about the earned credits and certification warning (not enougt credits!) |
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

***
# Last Minute Issues
Epic = Architecture, API, Usability, User Interface

| Epic | Issue Title   | Issue Description| Approved |
| ---- |:-------------:|:----------------:| --------:|
|      |               |                  |          |