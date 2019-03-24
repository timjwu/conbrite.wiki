## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + `Events`
    + `Session`
    + `Users`
    + `Tickets`
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/browse`
  + `EventIndex`
    + `EventIndexItem` 
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/create`
  + `CreateEventForm`
+ `/event/:eventId`
  + `EventShow`
+ `/event/:eventId/tickets`
  + `TicketForm`
+ `/users/:userId`
  + `UserIndex`
    + `TicketsIndex` Show registered events
    + `BookmarksIndex` Show liked events

+ `/users/:userId/settings`
  + `UserSettingsForm` Account settings
+ `/users/:userId/myevents`
  + `MyEventsIndex` Events created by current user
+ `/users/:userId/myevents/:eventId/edit`
  + `EditEventForm` 
+ `/users/:userId/profile`
  + `OrganizerForm` Settings for organizer profile
+ `/organizer/:userId`
  + `OrganizerEventsIndex` Different from user profile. This is what others see

## BONUS
+ `/users/:userId/myevents/:eventId/manage`
  + `ManageEventForm`
+ `/users/:userId`
  + `UserIndex`
    + `FollowingIndex` to be done later