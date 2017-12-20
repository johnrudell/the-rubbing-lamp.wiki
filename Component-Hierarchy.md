# Component Hierarchy
##  Functional Component Hierarchy
* Root
  * App
    * NavBar
    * MainPage
    * Footer
##  NavBar
  * SessionFormContainer + SessionForm
    * State: session
##  Session Form
  * SessionFormContainer + SessionForm
    * State: session + errors.login
##  Main Page
  * ProjectIndexContainer + ProjectIndex
    * ProjectIndexItem
      * State: project
##  Search
  * UserSearchIndexContainer + UserSearchIndex
    * UserSearchIndexItem
##  Show Page
  * ProjectViewContainer + ProjectView
    * State: project, backers, money
##  Create Page
  * ProjectFormContainer + ProjectForm
    * State: project, money
##  Edit Page
  * ProjectViewContainer + ProjectView
    * State: project, money
##  Backing Page
  * BackingFormContainer + BackingForm
    * State: project, backers, money
##  Category
  * CategoryIndexContainer + CategoryIndex
    * CategoryIndexItem
      * State: project
##  **Bonus: User**
  * UserProfileContainer + UserProfile
    * State: session