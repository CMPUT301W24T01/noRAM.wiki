Below is the feedback we got for project part 3, and how we addressed any of the advice.

# Feedback:
Part 2 feedback well-addressed.

Wiki is up-to-date: Requirements noted for half-way checkpoint. Dependencies are documented.
Backlog is up-to-date.

UI: UI is clean and logical. You did great work. However, I feel like having a profile as the first screen may be disliked by the profs. I think you should just use the username for the default picture and use the remaining profile details for later. If a user wants to add their profile, they can do it later.
- We've updated this to have a different workflow as per the feedback

Code base: Half the requirements are fully implemented. Code is clear and readable.
Code follows MVC pattern. Clear separation of concerns.
Error handling and field validation checks in place.
Comprehensive connectivity to the backend.

UML: good work.
changeColor () can be outside Attendee. generateAndReturnDefaultProfilePhoto missing in UML.
What is the visibility for following in attendees?
updateDBAttendee()
getDefaultProfilePhoto(): Boolean
setDefaultProfilePhoto(defaultProfilePhoto: Boolean)
getProfilePhotoString(): String
- We've moved changeColor() and the image generation methods from Attendee to the new class of ProfilePhotoGenerator. We added the missing method and visibilities to our UML diagram.

Tests:
Unit tests for Attendee, Event and QRCode class.
Great UI tests for organizer, attendee, admin, and profile activities. Tests can be run.
- Thanks!

Documentation:Code is well-documented. Extensive javadoc comments for all classes and methods. Authors
and maintainers are included. Outstanding issues are mentioned. Javadoc is available in wiki. Great work
team!
- Thanks!

Sprint: Excellent spring planning. Each sprint is planned by user story. Riskier requirements are done earlier.
- Thanks!