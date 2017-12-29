# Component Hierarchy
##  Functional Component Hierarchy
* `Root`
  * `App`
    * `NavBar`
    * `MainPage`
    * `Footer`
##  NavBar
  * `NavBarContainer` + `NavBar`
    * Links: `/#/login` + `/#/signup`
##  Session Form
  * `SessionFormContainer` + `SessionForm`
    * State: `session` + `errors.session`
    * Route: `/#/login` + `/#/signup`
##  Main Page
  * `ProjectIndexContainer` + `ProjectIndex`
    * `ProjectIndexItem`
      * State: `projects`
      * Route: `/#/`
##  Search
  * `UserSearchIndexContainer` + `UserSearchIndex`
    * `UserSearchIndexItem`
      * State: `categories`
##  Show Page
  * `ProjectViewContainer` + `ProjectView`
    * State: `projects`, `rewards`
    * Route: `/#/projects/:projectId`
##  Create Page
  * `ProjectFormContainer` + `ProjectForm`
    * State: `projects`, `rewards`, `errors.project`
    * Route: `/#/projects/new`
##  Edit Page
  * `ProjectViewContainer` + `ProjectView`
    * State: `projects`, `rewards`, `errors.project`
    * Route: `/#/projects/:projectId/edit`
##  Category
  * `CategoryIndexContainer` + `CategoryIndex`
    * `CategoryIndexItem`
      * State: `categories`
##  **Bonus: User**
  * `UserProfileContainer` + `UserProfile`
    * State: `session`
    * Route: `/#/users/:userId`