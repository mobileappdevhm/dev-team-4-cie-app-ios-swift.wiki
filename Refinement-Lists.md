## Architecture

| Issue Title       | Issue Description                                               | Approved |Issue Created|
| -------------     |:----------------:                                               | --------:|:-----:      |
| List Data-Storage | Add a Lecture-List data-container to the CoursesViewModel class |          |`TRUE`       |
| Create Lecture class| Create a model class for Lectures and implement skeleton of values needed in it. |     |`TRUE` |
| Create a Search Service class | Create a search engine that can be used to browse through the catalog of Lectures | |`TRUE` |
| Map Storage | Investigate the proper way to handle maps in iOS and create a ticket for this task | |`TRUE` |
| Import the ReactiveX framework | For updating and dynamic fetching of data RxSwift could be an option import it | |`TRUE` |
| Come up with an Update design| Design a infrastructure that fetches dynamic data from the fetching mechanism for the API  | |`TRUE` |
| Create a user model class | store users preferences and data in a model class...therefore create the class here | |`TRUE` |
| Find out how to Store data on iOS|Investigate how to store values longer than the applications livecycle on iOS | |`TRUE` |
| Create a shoppingcart model class |store current user chosen values in it | |`TRUE` |
| Create userStatsService| Create a Service that calculates and requests previous or needed Ects, CiE Points...  | |`TRUE` |

***
## User Interface

| Issue Title       | Issue Description                                               | Approved |Issue Created|
| -------------     |:----------------:                                               | --------:|:-----:      |
| Convert UIDesign into typical iOS Design|Check following Link: [UIDesign](https://www.figma.com/file/LIvZQnfyBeJ4f9J6j4LV4Z/CiE-App) and change into typical iOS Design using the iOS icons| |`TRUE` |
|Implement CoursesViewModel|Implement a list of the courses, implement divider to divide the courses, implement ScrollBar to scroll through courses, be able to click on details for courses -> implement a contact button and a heart to add it to the favorites, be able to add courses to the favorites(hearts)| |`TRUE` |
|Implement MapViewController |Implement clickable Maps (zoom in and out), implement a line for google maps navigation, implement a line for MVV navigation| |`TRUE` |
|Create the SearchBar |Add searching UI element to the lectureTableView| |`TRUE` |
|Implement TimeTableViewController|Implement a list for the timetable, implement a ScrollBar, implement dividers, implement an export button for exporting the timetable to iCal, pdf, etc.||`TRUE` |
|Implement FavoritesViewController|Implement a list of chosen courses, implement a ScrollBar, be able to unclick the hearts, implement a button for submitting chosen courses||`TRUE` |
|Implement SettingsViewController|Implement a login/logout button, implement an expandable list of taken courses, implement an expandable list of results(correct or failed)||`TRUE` |
|Create a AlertController or Factory | Decide if we either need a factory for multiple alerts or just a AlertController to adjust look and feel....Suggestion: play around with the native alert as well we could go for an all native look.||`TRUE` |

## Our issues are based on this information, but it is not up to date anymore.

***
## Usability / Flow

| Issue Title       | Issue Description                                               | Approved |Issue Created|
| -------------     |:----------------:                                               | --------:|:-----:      |
| Bookmark courses | Create a bookmarkicon. With short click on the icon the Wishlist appears and the user can delete an manage the courses   | |`TRUE` |
|Add MapView behavour |Decide and Implement how a User interacts with the Maps in our Map view| |`TRUE` |
| View description of courses| See all important details with a click on the course-item (in popupwindow or or in a expandable list) | |`TRUE` |
| Shopping cart | location for the finally selected courses with manual export function (how to subscribe on primus step by step) | |`TRUE` |
| Keep track of accumulated credits | overview in the cart about the earned credits and certification warning (not enougt credits!) | |`TRUE` |
***
## API

| Issue Title       | Issue Description                                               | Approved |Issue Created|
| -------------     |:----------------:                                               | --------:|:-----:      |
|View Lecturers contact data |Implement a Link to the specific Site of the Lecturer (if possible dynamically)| |`TRUE` |
|Sign up for courses |Write a Gateway that will communicate with the Sign Up API, or provide a way to let the user manually (as easy as possible) sign up for courses he chose| |`TRUE` |
|See timetable for CiE this semester | Investigate if we can update the schedule of our User using the Nine API | |`TRUE` |
|View courses enrolled in previous semesters | Investigate if the API of Nine exposes previously taken courses | |`TRUE` |
|Scroll list of courses | Investigate if the API of Nine has a update Call for all or specified courses of the current Semester | |`TRUE` |
***

***
# Last Minute Issues
Epic = Architecture, API, Usability, User Interface

| Epic | Issue Title   | Issue Description| Approved |
| ---- |:-------------:|:----------------:| --------:|
|      |               |                  |          |