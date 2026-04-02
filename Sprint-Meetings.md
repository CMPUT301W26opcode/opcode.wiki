## Sprint #2 -  Monday,  March 23rd:
**Discussion**
- Reduced the number of user stories
- Assign and complete your user stories, strict deadline **this Friday** as next  week is reserved for testing and debugging
- Reminder that Part 4 is due **next Friday**
- Agreed that a single person should be responsible for UML and UI mock-up updates/changes (assigned to Bohdana)
- Addressed bugs that occurred during last week's demo, changes to the model are currently on  the `refactor` branch, will be merged later tonight
- Reminder to add comments to classses/user stories you worked on

**`refactor` Branch Changes:**
  - Removed the `Map<String, Applicant> applicants` from the `Event` class and opted to flatten to an `Applicant` class. This stores the event id, user id and status  (and some other data too!)
 - Adopted Builder creation pattern for models. To centralize validation for data passed to constructors, all models can be created using the static `builder()` method and appropriate builder functions available. The `build` function will perform the checks on the arguments passed and will return null if anything is invalid. Some validation has not been implemented for sake of development but will be added and refined overtime 
 - Separated `DBManager.java` into separate classes, `ApplicantRepository`, `CommentRepository`, `EventRepository`, `UserRepository`. These work the same way as `DBManager` but focuses on separation of concerns i.e. `EventRepository` strictly handles `Event` objects. Please at the code for available methods


## Sprint #1  - Satuday, February 28th:

- Use basic views activity when creating UI screens. 
- Use [Assignment 0](https://ualberta-cmput301.github.io/individual/Build_Your_First_Android_App_in_Java.pdf) page 96 as a reference
Updated CRC cards (see pinned messages)
- Admin user stories will be added to CRC cards at a later stage
- Assigned and decided 23 user stories for the half-way completion
- Reminder to use test driven development i.e. write a skeleton function and failing unit test, then implement function to solve the test
- Reminder to use branching to avoid merge conflicts
- Discussed how entrant, organizer and admin relate (TA question)
- Added branch protections to main branch (require pull requests, prevent force pushing, require one other reviewer before pushing)