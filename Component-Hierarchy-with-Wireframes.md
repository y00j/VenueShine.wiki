## Functional Component Hierarchy
* Root
  * App
    * NavBar
    * MainPage
    * Footer 

## NavBar
* Components: 
  * SessionButtonsContainer + SessionButtons
    * State: session
  * Search Input (if logged in)
    * State: onChange = searchTerms
  * other-inputs: 
    * New Event Button
      * state: clicked
    * Categories Button
      * state: clicked, hover(display drop down)

## Events
* EventIndexContainer + Event Index
  * state: loggedIn?, events, categories
  * Components: 
    * EventIndexItem
      * State: events[:id]
    * EventIndexItemFooter
      * State: categories[:id], bookmarks[:id]

* EventCategoryContiner 
  * state: categories
  * Components: 
    * EventCategoryItem
      * State: categories[:id]

## EventPage

 


