# Capstone-project-using-C
Project Title: Sports Tournament Management System Using C
Problem Statement:
Managing sports tournaments manually is a time-consuming and error-prone process. Maintaining team details, player information, match schedules, results and points tables in separate records creates confusion and increases the chances of errors.
The Sports Tournament Management System is a menu-driven C program designed to overcome these problems by providing a centralized system for managing tournament activities, automatically calculating team standings, validating information and permanently storing records using file handling.
2. Team Details
Particular Details
Team Name Mavericks
Team members and contributions:
Team member Project file
Sahil Patel tournament.h
Ayushi Kumawat sports_tournament.c
Kanika Saini main.c
To automate sports tournament management.
To maintain team and player records efficiently.
To schedule matches using valid calendar dates.
To automatically calculate team points and rankings.
To prevent duplicate and invalid entries.
To implement searching and sorting algorithms.
To permanently store and retrieve tournament records.
To demonstrate the practical implementation of C programming concepts.
1 Add and modify team details
2 Register players under a team
3 Schedule matches
4 Record match results
5 Update team points and standings
6 Display team and player details
7 Search for a team or player
8 Display tournament points table
9 Generate team-wise and match-wise reports
10 Save and retrieve records
0 Save and exit
Load previously saved records from binary files.
Display the main menu.
Accept the user's choice.
Execute the corresponding function.
Validate the information entered by the user.
Store valid team, player and match details.
Record match scores and determine the winner.
Recalculate points, wins and losses.
Use selection sort to display team rankings.
Repeat the menu until the user selects exit.
Save all records into binary files.
Release dynamically allocated memory.
Terminate the program.
BEGIN

    Initialize dynamic memory
    Load saved tournament records

    REPEAT
        Display main menu
        Read user choice

        SWITCH choice
            CASE 1: Add or modify team
            CASE 2: Register player
            CASE 3: Schedule match
            CASE 4: Record match result
            CASE 5: Update standings
            CASE 6: Display records
            CASE 7: Search team or player
            CASE 8: Display points table
            CASE 9: Generate reports
            CASE 10: Save or load records
            CASE 0: Save records and exit
        END SWITCH

    UNTIL choice = 0

    Free allocated memory

END
flowchart TD
A([Start]) --> B[Initialize dynamic memory]
B --> C[Load saved records]
C --> D[Display main menu]
D --> E{Choice is 0?}
E -->|No| F[Execute selected operation]
F --> G[Validate input]
G --> D
E -->|Yes| H[Save tournament records]
H --> I[Free allocated memory]
I --> J([End])
Dynamic memory allocation Use malloc(), realloc() and free()
File handling Save and retrieve records using fwrite() and fread()
Searching Linear search by ID or case-insensitive name
Sorting Selection sort for team rankings
Conditional statements Validate inputs and determine winners
Loops Repeat menu operations and traverse records
Switch statements Execute selected menu options
Preprocessor directives Define constants using #define
Header files Share structures and function declarations
9. Instructions to Compile and Execute
Software requirements: GCC compiler, C-compatible IDE or terminal.
Project file structure:
Sports_Tournament/
├── tournament.h
├── sports_tournament.c
├── main.c
├── README.md
├── teams.dat
├── players.dat
└── matches.dat
The .dat files are generated when records are saved.
Step 1: Place all three C project files in the same folder.
Step 2: Open the terminal in the project directory.
Step 3: Compile the program using:
gcc main.c sports_tournament.c -o tournament
Step 4: Execute the program.
For Linux or macOS:
./tournament
For Windows:
.\tournament.exe
Step 5: Select the desired operation from the main menu.
Step 6: Enter 0 to save records and exit.
Register a 12th player Reject registration Team is full (maximum 11 players).
4 Unregistered team ID 99 Reject match Team ID 99 is not registered.
5 Date 31-02-2026 Reject invalid date Invalid date.
6 Date 04-12-2026 Schedule match Match 1 scheduled.
7 Match score 3–1 Thunder FC wins Winner: Thunder FC
8 Search player ID 999 Player not found Player not found.
9 Display points table Winner receives 2 points Thunder FC: 2 points
10 Save, exit and reopen Restore saved records 2 teams, 11 players, 1 ma
=== TOURNAMENT POINTS TABLE ===

Rank  Team          P   W   L   Pts
1     Thunder FC    1   1   0   2
2     Falcons       1   0   1   0
File handling output
Records saved. Goodbye!

Saved records loaded:
2 teams, 11 players, 1 matches.
11. Future Scope
Automatic knockout match scheduling.
Top-scorer leaderboard.
Administrator password authentication.
Graphical user interface.
Additional record editing and deletion facilities.
12. Conclusion
The Sports Tournament Management System successfully demonstrates the practical application of C programming concepts to solve a real-world problem. It simplifies tournament management through automated calculations, input validation, dynamic memory allocation, searching, sorting and permanent data storage.
The system reduces manual effort and improves the accuracy and efficiency of sports tournament management.
