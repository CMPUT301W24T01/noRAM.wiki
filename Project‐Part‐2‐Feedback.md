# About
This documents the changes we have made to our planning in response to the feedback we got for the submission.

# Contents

Backlog
01.01.01 should not be "Add/edit the ability to create events" but Add/edit events.
- Has been updated

02.04.01 vague acceptance criteria. "UI created to show attendees can see event details in the app"
- We clarified the acceptance

03.02.01 Others cannot see their location should also be an acceptance criteria
- Updated!

Administrator functionality is part of half-way checkpoint. I think attendee and organizer user stories
are more important.
- Thank you for the feedback - we have updated our halfway requirements to focus more on attendee and organizer

01.04.01 Yes images for events stored in the same way as profile pictures are stored in Database.
- Thanks :D 

01.06.01 - Add Ability to Share QR code?
- We interpreted that issue as being that we can share QR codes (like the "share" button on your phone to share images)

2.04.01 should not discuss announcements. They should be separate.
- We removed announcements from this issue

You might want to consider making a Milestone class to track attendance and send notifications to the organizer.
- We added this to 01.05.01 - Add attendance milestones

Storyboard
You do not have mockups or individual UI screens in you wiki.
- We have went back and added all of these to the following page: [here](https://github.com/CMPUT301W24T01/noRAM/wiki/Part2_Storyboard_and_Mockups)

Did you manually draw those big red arrows?
- We did :)

Great UI. 
Few suggestions below:
In attendee storyboard, the "attend event" can be "find event" or "browse event"
In the organizer storyboard, the "menu" can be "dashboard". Alternatively, Menu should
show "organized events" which when clicked shows a list of events. Upon selecting a
specific event you should show "Edit event", "View attendance" etc. Just a suggestion.
What you're doing right now seems to involve fewer clicks so do what you like more.
- Thank you for the suggestions! When we get to the development of those sections we will definitely consider them.
In admin mode, are you deleting a profile when its clicked, why ? I think there is a screen that's missing here.
- The idea was a "hold-down" style of deletion, which might not have been communicated clearly.


CRC
Image class displays pictures. Does not matter if its poster or profile pic.
Attende has a profile but saying that it's a responsibility of this class to store information in
profile class is a rather awkward way of saying it.
ProfileManager might not be needed. Profile class change name & pic etc.
Notification displays a message to attendees
Android activities (such as Event Check-In Activity) not shown in UML. 
- Thank you for the suggestions - we've made sure to consider them in our app development and UML