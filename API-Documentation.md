## api/users
* GET get all users 
* POST create and or edit a user
* DELETE changes a users status to inactive

## api/events
* GET get all events 
* POST create an event

## api/events/:eventId
* GET get a specific event
* PUT updates a specific event
* DELETE deletes a specific event

## api/events/:eventId/rsvp
* GET get all rsvp'd users of an event
* POST allows a user to rsvp to an event

## api/events/:eventId/:userId
* DELETE deletes a users rsvp instance to an event 

## api/groups
* GET get all groups
* POST create a group

## api/groups/:groupId
* GET get a specific group 
* PUT updates a group
* DELETE deletes a group

## api/groups/:groupId/members
* GET get a specific groups member list 
* POST adds a member to a specific group
* DELETE deletes a group

## api/groups/:groupId/members/:userId
* GET get a specific group member 
* DELETE deletes a member from a group

## api/group-types
* GET get all types of groups 


