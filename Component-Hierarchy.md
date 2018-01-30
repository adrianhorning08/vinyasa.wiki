# React Component Hierarchy

## Functional Component Hierarchy
* Root
  * App
     * Main Content
         * Will display a project, which will include the tasks in that project
     * Nav Bar
         * Profile and link to the profile
     * Side Bar
         * List of teams and projects

## Session
* `SessionFormContainer` + `SessionForm`
* Route: /#/login and /#/signup
* State: errors.login

## Nav Bar
* SessionButtonContainer, SessionButton
* State: session

## Task List
* `TasksContainer`

## Task
* `TaskContainer`