# Components (by type)
## Actionables
 ### "Add New" Buttons
 - "Add New Article" Button 
 - "Add New Event" Button
 - "Add New Friend" Button - - targets <section> of class ".addFriend"
 - "Add New Public Chat Message" Button
 - "Add New Task" Button
### New Entry Forms
 - New Article Entry
 - New Event Entry
 - New Friend Entry
 - New Pubic Chat Message Entry
 - New Task Entry
 ### "Save" Buttons
- "Save Article" Button
- "Save Event" Button
- "Save Friend" Button
- "Save Task" Button
 ### "Delete" Buttons
- "Delete Article" Button
- "Delete Article" Button
- "Delete Article" Button
- "Delete Article" Button
- "Show Event Forecast" Button
## Data Providers
Module Name = xDataProvider.js
- Messages Provider
- Events Provider
- Friends Provider
- Articles Provider
- Tasks Provider
- Users Provider
- Weather Provider
## Forms
 ### "New" Form
 - Registration Form
 - Login Form 
# Lists
 - Public Chat Message List ("Chat")
 - Events List ("Agenda")
 - Tasks List ("To Do")
 - Article List ("News")
 - Friends List
## Misc.
 - Weather 
# Style Guide
# Group Resources
## Color Scheme
## Fonts
# Custom Event Library
EventHub target class = ".container"
- "userAuthenticated"
- "addNewFriendButtonClicked"
- "usersStateChanged" _(not really a thing, all user updating is handled by stuff I didn't write in LoginForm.js and RegisterForm.js -Gavin)_
# Naming Conventions
- Directories: lowercase/
  - events/
  - weather/
  - tasks/
  - news/
  - auth/
  - friends/
  - chat/
- Module Files: CapitalCase.js
- CSS Classes/IDs: .camelCase
- Custom Events: "Target + Past-tense Event" (e.g. "addNewFriendButtonClicked")
# Group Resources
- [Miro board ](https://miro.com/app/board/o9J_kmqW5OQ=/)
- [DB Diagram](https://dbdiagram.io/d/5f33fc71e1246d54aa2d195e)
# Etc.
- Use port 8088 for database