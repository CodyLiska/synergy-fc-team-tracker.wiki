# Welcome to the synergy-fc-team-tracker wiki!

## 1. Development Notes
 
### GENERAL UI
- [x] Minor UI tweaks
- [x] Hook up to database
- [x] Add a player creation form

### COACH DASHBOARD
  - [x] Add a recent activity form and update the component to pull data from the database
  - [x] Trash Can Icon for Recent Activity doesn't delete the activity and it should also refresh the list
  - [x] Team Stats > Win Rate needs to be calculated, currently it's hardcoded to 0%
  - [x] Team Stats > Team Rating needs to be calculated, currently it's hardcoded to 0

### PLAYERS CARDS
  - [x] Add a Delete button next to view details for each card and the functionality to delete a player

### IN THE MODAL
  - [x] Update the modal to display the player's skills hierarchy data
  - [x] Add a player update button with a form to update the player's skills hierarchy data

### PLAYER MODEL
- [ ] add robustness to the model
  - [ ] parents name
  - [ ] parents contact info (phone, email, etc)

### ACTIVITY TABLE
- [ ] delete button for game outcomes isn't deleting from the table
- [ ] possible have it update with data from sport easy app

### SUMMARY PAGES
- [ ] add a summary page to display all games played

## Down the road
- [ ] implement a better color scheme - TEMPORARY FOR NOW
  - the overall layout 
  - bar graph colors
- [ ] to delete a row from RecentActivity, you have to click into it to display a modal, then click the delete button.