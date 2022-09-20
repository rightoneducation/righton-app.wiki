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
* Game State = **NOT_STARTED** - when teacher has chosen a game
<br/>

Route to Start Game Page
* Update Game State = **TEAMS_JOINING**
<br/>

When Start Game is clicked - Route to game in progress page
* Update game state = **CHOOSE_CORRECT_ANSWER** (phase 1 of 2 - students guessing correct answer)
<br/>

If the timer runs out and/or teacher clicks “Go to Results”
* Update Game state = **PHASE_1_RESULTS**
<br/>

When "Go to next phase" is clicked
* Game state = **CHOOSE_TRICKIEST_ANSWER** (Phase 2 guessing most popular wrong answer)
<br/>

If the timer runs out and/or teacher clicks “Got to Results”
* Update Game state = **PHASE_2_RESULTS:**
<br/>

*Wash, rinse, repeat until all questions in the game have been played
<br/>

When game is over - Route to Final Results page
* Game state = **FINAL_RESULTS**