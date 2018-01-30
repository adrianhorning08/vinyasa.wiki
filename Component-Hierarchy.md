# React Component Hierarchy

## Functional Component Hierarchy
* Root
  * App
  * Nav Bar
      * Profile and link to the profile
  * Side Bar
      * List of teams and projects
    
     * Main Content
          * Will display a project, which will include the tasks in that project
               * Team Show Page
                   * Show users on the team and projects associated with the team
               * Users Show
               * Add Project modle 
                    * Form to add a new project. Title and Description fields. 
               * Add Team modle
                    * Form to add a new team. Just need a title for now. Would be cool if I could have a feature to add team mates. 

     

## Session
* `SessionFormContainer` + `SessionForm`
* Route: /#/login and /#/signup
* State: errors.login

## Nav Bar
* SessionButtonContainer, SessionButton
* State: session

## Side Bar
* Route: #/main
* State: Projects, Teams
* Components: 
    * SideBarContainer
    * TeamListContainer + TeamList
    * ProjectListContainer + ProjectList

## Main Content
* Route: #/main
State: tasks, projects
* ProjectContainer + Project
     * TaskListContainer + TaskList
          * TaskSnapshotContainer + TaskSnapshot
          * MainTaskDetailContainer + MainTaskDetail
     * ProjectShowContainer + ProjectShow
     * UserShowContainer + UserShow

