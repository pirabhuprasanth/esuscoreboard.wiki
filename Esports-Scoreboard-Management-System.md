# Overview
The Esports Scoreboard Management System is a web application designed to manage and display tournament information, match details, team rosters, and player statistics for an esports event. The system includes an admin dashboard for managing tournaments, matches, teams, and players, as well as public pages for viewing tournament details, match stats, team info, and player stats.

# Features
# Tournament Management

Create and manage tournaments.
Set tournament details such as name, description, and date.
# Match Management

Create and manage matches within tournaments.
Add match details including description and date.
Custom fields can be added by the admin.
# Team Management

Create and manage teams participating in matches.
Assign a team logo and status (active/inactive).
View and update team stats.
Custom fields can be added by the admin.
# Player Management

Add and manage players for each team.
Assign player details including name and image.
Manage player stats such as kills, assists, deaths, and alive status.
Custom fields can be added by the admin.
# Admin Dashboard

Access control for creating, modifying, and deleting tournaments, matches, teams, and players.
Ability to add and delete custom fields.
# Public Pages

View tournament details, match stats, team information, and player statistics.
Display active matches and their respective stats.
Data Storage
The application uses a JSON file (data.json) to store all data related to tournaments, matches, teams, and players. This data can be imported into OBS or other tools for display and analysis.

# Application Structure
app.py
The main application file containing route definitions and logic for handling requests and responses.

# Templates (templates/)
HTML templates for rendering the user interface, including:

index.html: Home page with links to different sections.
tournaments.html: Manage tournaments.
matches.html: Manage matches.
teams.html: Manage teams.
players.html: Manage players.
edit_player_stats.html: Edit player statistics for a specific match.
Static Files (static/)
Contains static assets such as CSS files for styling the application.

# Data (data.json)
A JSON file that stores all the data for tournaments, matches, teams, and players.

How to Run
Install Dependencies
Ensure you have Flask installed:

bash
Copy code
pip install flask
Run the Application
Start the Flask application:

bash
Copy code
python app.py
Access the Application
Open a web browser and navigate to http://127.0.0.1:5000 to access the application.

Adding and Managing Data
Adding a Tournament
Navigate to the "Manage Tournaments" page.
Fill in the tournament details and submit the form.
Adding a Match
Navigate to the "Manage Matches" page.
Select the tournament and fill in the match details.
Submit the form to add the match.
Adding a Team
Navigate to the "Manage Teams" page.
Select the tournament and match.
Enter the team details, including name and logo.
Submit the form to add the team.
Adding a Player
Navigate to the "Manage Players" page.
Select the tournament, match, and team.
Enter the player details, including name and image URL.
Submit the form to add the player.
Editing Player Stats
Navigate to the "Match Stats" page.
Select the match.
Edit the player stats for each player in the match.
Submit the form to save the changes.
Custom Fields
Admins can add custom fields to matches, teams, and players from the admin dashboard. This allows for additional information to be stored and displayed as needed.

Future Enhancements
User Authentication: Implement user roles and authentication for better access control.
Enhanced Stats: Include more detailed player and team statistics.
Live Updates: Enable real-time updates for match stats and player information.
This documentation provides a brief overview of the Esports Scoreboard Management System, its features, and how to use it. For more detailed information, refer to the source code and comments within the application files.