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
    * Route: /#/login and /#/signup
##  Main Page
  * ProjectIndexContainer + ProjectIndex
    * ProjectIndexItem
      * State: project
      * Route: /#/
##  Search
  * UserSearchIndexContainer + UserSearchIndex
    * UserSearchIndexItem
##  Show Page
  * ProjectViewContainer + ProjectView
    * State: project, backers, money
    * Route: /#/projects/:projectId
##  Create Page
  * ProjectFormContainer + ProjectForm
    * State: project, money
    * Route /#/projects/new
##  Edit Page
  * ProjectViewContainer + ProjectView
    * State: project, money
    * Route /#/projects/:projectId/edit
##  Category
  * CategoryIndexContainer + CategoryIndex
    * CategoryIndexItem
      * State: project
##  **Bonus: User**
  * UserProfileContainer + UserProfile
    * State: session
    * Route /#/users/:userId
##  **Bonus: Backing Page**
  * BackingFormContainer + BackingForm
    * State: project, backers, money