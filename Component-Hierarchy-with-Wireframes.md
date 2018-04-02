## Functional Component Hierarchy
* Root
  * App
    * NavBar
    * MainPage
      * EventIndex
      * EventDetail
      * CategoryPage
      * UserDashBoard
      * Tickets
      * CreateEvent
    * Footer 

## NavBar
* Components: 
  * Login Button
    * State: `session`
  * Search Input (if logged in)
    * State: onChange = searchTerms
  * New Event Button
    * state: clicked
  * Categories Button
    * state: clicked, hover(display drop down)

## EventsIndex
* EventIndexContainer
  * state: loggedIn?, events, categories
  * Components:
    * Event  
    * EventIndexItem
      * State: bookmarked?, events[:id]
    * EventIndexItemFooter
      * State: categories[:id], bookmarks[:id]

![](https://github.com/yujiezhu718/VenueShine/blob/master/app/assets/images/wireframes/venueshine_wireframes/1-LandingPage1.png)

* EventCategoryContiner 
  * state: categories
  * Components: 
    * EventCategoryItem
      * State: categories[:id]

![](https://github.com/yujiezhu718/VenueShine/blob/master/app/assets/images/wireframes/venueshine_wireframes/2-LandingPage2.png)

* SearchFormContainer
  * Components
    * SearchInput
    * SearchButton

## EventDetail
* EventDetailContainer
  * Components
    * EventDetail
      * State: events[:id]
      * Image, Name, Date/Time/Location, listing-image, CategoryTags, Organizer
    * RegistrationToolBar 
      * state: saved?, categories
      * RegisterButton 

## Tickets
* TicketFormModalContainer
  * Components
    * TicketList
      * TicketTypeListItem

## UserDash
* UserEventsContainer
  * Components
    * UserEventsIndex
      * State: Upcoming/AlreadyPast
      * Tabs: UpcomingEvents, SavedEvents, PastEvents

* UserProfileContainer
  * Components
    * EditUserProfileForm

## CreateEvent
* CreateEventContainer
  * Components
    * CreateEventForm

## SessionForm
* SessionFormModalContainer
  * Components
    * SessionForm
    




 

  
  

 


