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

![](https://github.com/yujiezhu718/VenueShine/blob/master/app/assets/images/wireframes/1-LandingPage1.png)

* EventCategoryContiner 
  * state: categories
  * Components: 
    * EventCategoryItem
      * State: categories[:id]

![](https://github.com/yujiezhu718/VenueShine/blob/master/app/assets/images/wireframes/2-LandingPage2.png)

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

![](https://github.com/yujiezhu718/VenueShine/blob/master/app/assets/images/wireframes/4-EventDetail.png) 

## Tickets
* TicketFormModalContainer
  * Components
    * TicketList
      * TicketTypeListItem

![](https://github.com/yujiezhu718/VenueShine/blob/master/app/assets/images/wireframes/5-TicketModalForm.png)

## UserDash
* UserEventsContainer
  * Components
    * UserEventsIndex
      * State: Upcoming/AlreadyPast
      * Tabs: UpcomingEvents, SavedEvents, PastEvents

![](https://github.com/yujiezhu718/VenueShine/blob/master/app/assets/images/wireframes/7-UserDashBoard.png)

* UserProfileContainer
  * Components
    * EditUserProfileForm

## CreateEvent
* CreateEventContainer
  * Components
    * CreateEventForm

![](https://github.com/yujiezhu718/VenueShine/blob/master/app/assets/images/wireframes/6-NewEventForm.png)

## SessionForm
* SessionFormModalContainer
  * Components
    * SessionForm
    
![](https://github.com/yujiezhu718/VenueShine/blob/master/app/assets/images/wireframes/3-SessionForm.png)



 

  
  

 


