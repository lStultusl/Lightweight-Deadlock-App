# Lightweight Deadlock App
This is an app that pulls from the deadlock API and shows various stats about the game and opponents. 

# The Problem
The main goal with this project is to create an app to easily look up opponents and see their match history, rank, characters they play, and weaknesses in one easily digestible page.

# How it Works
The user will input the player ID of whatever player they want to look up. This will work a thread in the background to request match history data from the Deadlock API servers. 
The fetched data will be parsed and put into a readable page for the user.

# Tech Stack
PySide6, requests, QThread, Deadlock API

# Setup Instructions
Go to the releases page on the Github and download the latest build version. To run the app, simply open the .exe file. From there, you may find the player you want to look-up by getting their SteamID32 (which is also their friend code).\
If you want to clone or fork the repo, you can easily do so on your machine with git clone, or Github Desktop or VS Code. If you want to test the API endpoints, in the IDE terminal type "Python api.py STEAM_32_ID_HERE". 
If you want to run the app in the IDE without fully recompiling the program for a new build, run "Python main.py".\

A good test ID to use is: 278919272\
The results should say this person is Eternus 6 (this may change depending on if they climb or fall ranks), and they will have at least 500 games on Haze, assuming the Deadlock API doesn't clear their servers.\

If you want a second opinion/ID: 244594604\
This player should be unranked (may change).


# MVP Roadmap
Initial commit with basic project files, README, starter file setup - [x]\
Write the API fetching code, taking Steam ID to retrieve match history and data - [x]\
Basic error handling, terminal testing - [x]\
Minimal window, contains search bar and button, with a result label that prints API output - [x]\
Moves API calls onto a worker thread to allow more flexibility with the frontend during the fetching process - [x]\
Core viewing with basic profile summary: top heroes, matches data. Readable frontend - [X]\
Implement caching and front-end error messages for repeat or failed lookups - [X]\
Package the program, fix up REAME - [X]\
Official release on Github - [X]


# Video demo
https://youtu.be/ZrVZ2fz-HX0

# Extra features to Add Later

Possible Update Features:
Optional API key setting\
Steam vanity name and profile URL input\
Charts and graphs\
Saved or favorite players\
Auto-updater and installer (?)\
Discord bot sharing the same API script
