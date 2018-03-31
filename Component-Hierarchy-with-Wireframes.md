## Functional Component Hierarchy
* Root
  * App
    * NavBar
    * MainPage
      * EventIndex
      * EventDetail
      * CategoryPage
      * UserDashBoard
    * Footer 

## NavBar
* Components: 
  * Login Button
    * State: `session`
  * Search Input (if logged in)
    * State: onChange = searchTerms
  * other-inputs: 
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

* EventCategoryContiner 
  * state: categories
  * Components: 
    * EventCategoryItem
      * State: categories[:id]

## EventDetail
* EventDetailContainer
  * EventDetail
    * State: events[:id]
  * RegistrationToolBar 
    * state: saved?, categories
    * RegisterButton 

## 
  

 


