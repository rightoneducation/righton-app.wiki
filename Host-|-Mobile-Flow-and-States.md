![StateFlow](https://user-images.githubusercontent.com/79417944/191163899-da804957-44eb-41d6-ae3c-e04aeb7a23e3.png)
The above diagram outlines the proposed backend state names and additions as of 2022-09-19. Further discussion to follow; use with caution.

Available in PDF here:
[StateFlow.pdf](https://github.com/rightoneducation/righton-app/files/9603906/StateFlow.pdf)

Basic Mode 
Game Session States for basic mode:
* **NOT_STARTED:** Teacher has chosen a game to play (from central)
* **TEAMS_JOINING:** Start Game page, students joining. (Basic mode “teams” can be 1 or more players. Advanced mode “teams” can play with 1 or more devices.)
* **CHOOSE_CORRECT_ANSWER:** Phase 1 guessing correct answer
* **PHASE_1_RESULTS:** Phase 1 results
* **CHOOSE_TRICKIEST_ANSWER:** Phase 2 guessing most popular wrong answer
* **PHASE_2_RESULTS:** Phase 2 results
* **FINAL_RESULTS:** Leaderboard rankings
* **FINISHED:** Game Finished
 
Launch Game from central - creates a game session 
Game State = **NOT_STARTED** - when teacher has chosen a game
Ask teachers if they are playing basic or advanced

Route to Start Game Page
subscribe to onUpdateGameSession
Update Game State = **TEAMS_JOINING **
Query getGameSession
Game Code
Game Title
Teams (individual students)
teamMember Name
Removing teams (post MVP) 
Start Game Button

When Start Game is clicked - Route to game in progress page
Update game state = **CHOOSE_CORRECT_ANSWER** (phase 1 of 2 - students guessing correct answer)
subscribe to onUpdateGameSession - do we do these again for each page? Or do we set this up further up the tree to just be happening all the time? - guessing it would happen in the game in progress page container.
Query getGameSession
Timer Starts
phaseOneTime & phaseTwoTime 
Only update game session time in DB when teacher adds time or the timer runs out
First Question Card
Answer choices 
Real time progress bars moving up and numbers on question options increase as students select
Correct answer has solid styling and a check mark indicator
Total players that have answered progress bar
Footer Button = “Skip to Results”

If the timer runs out and/or teacher clicks “Skip to Results”:
Update Game state = **PHASE_1_RESULTS**
Timer stays deactivated
Footer button changes to “Next Phase”

When Next Phase is clicked:
Game state = **CHOOSE_TRICKIEST_ANSWER** (Phase 2 guessing most popular wrong answer)
Timer starts 
First question card - stays the same 
Answer choices 
Real time progress bars moving up and numbers on question options increase as students select
*Correct answer is grayed out and unclickable in answer dropdown choices
Total players that have answered progress bar
Footer Button = “Skip to Results”

If the timer runs out and/or teacher clicks “Skip to Results”:
Update Game state = **PHASE_2_RESULTS:**
Timer stays deactivated? Or does the timer continue here and take us to the next question when it runs out?
All answer choices are active and expandable
Footer Button = “Skip to Next Question”
*Wash, rinse, repeat until all questions in the game have been played
When game is over - Route to Final Results page
Game state = **FINAL_RESULTS**