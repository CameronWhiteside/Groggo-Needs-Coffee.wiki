## Account Creation, Login, and Activation
* **Creation & Activation**: As an unregistered and unauthorized user, I want to be able to sign up for an account from the site's homepage.
  * On the signup page, I would like to enter my basic information, including login email and password, to create an account.
    * I would like to get logged in automatically after signing up and be redirected to a page where I can create a new map and view my previously-created maps.
      * So I can access maps I have already created.
      * So I can remove maps that I no longer wish to save.
  * If my signup information is invalid, I would like to be informed of my validation failures and be given the form again with my valid entries repopulated. For security, the password is not repopulated.
   * This way, I don't need to refill the form data unless it is necessary.

* **Login**: As a registered but unauthorized user, I want to be able to log in to the site via a login form.
  * On the login page, I would like to enter my email and password to log in.
    * I would like to redirected to my dashboard automatically upon successful completion of the login form.
      * So I can immediately access my profile and view maps I have created.
  * If I enter invalid data, I would like to be informed of my validation failures and be given the form again with the email repopulated if it is correct. For security, the password is not repopulated.
    * This way, I don't need to refill the form data unless it is necessary.

* **Logout**: Once I've logged in, I want to log out a log out button on the navigation bar. While on any page of the site: I would like to be able to log out of my account and be redirected to a splash page. 
  * So that I can easily log out to keep my information secure. 

* **Authenticated Users**: If I am already authenticated and logged in, if I navigate to the root of the site, I will automatically get redirected to my dashboard. 
  * If I am not authenticated already and try to access any parts of the site that are restricted to logged in users, I will be redirected to a page that asks me to log in or sign up.

## Map Creation
As a logged in user, I want to be able to create visualizations of weighted graphs to help me better understand common graph algorithms.

* **Creating A Map:** I want to be able to create a map with the click of a button, and be presented with a blank grid and the opportunity to give the map any name that I'd like.
* **Viewing A Map:** Once I created a map, I would like to be able to view it in thumbnail form on my splash page, and to be able to view the map in full detail, including its features, on a full web page.
* **Updating A Map:** On the map's full web page, I would like to be able to change the base properties of the map, such as its name.
* **Deleting A Map:** On both my splash page and the map's unique webpage, I would like to be able to delete maps that I no longer would like to use.

## Map Features
* **Creating A Feature:** When on the page for one of my maps, I can create a feature by selecting its type from a menu, and clicking the map where I'd like the feature to stop and start.
* **Viewing Features:** Once I've added features to a map, I would like to view its visual representation on my map.
* **Editing Features:** When viewing an existing feature, I would like to be able to change its start and end points by clicking and dragging them to the appropriate location.
* **Deleting Features:** I can remove features from my maps altogether.

## Feature Types
* **Viewing Feature Types:** I can view a list of feature types, such as pathways, alleys, streets, and highways, each with differing crossability and speeds, in order to abstract the manner in which they delete & create new weighted edges in an easy-to-understand simulation.

## Algorithm Simulations
* **Creating Simulations:** I can initiate a simulation by clicking a simulation button visible on each map page.
* **Viewing Simulations:** I can view a traversal simulation on any map I've created by adding an Origin Feature, a Destination features, and various traversal features to create a unique graph.
* **Editing Simulations:** I can change a simulation mode with a toggle to view a step through each source-code loop, or in one continual animation

