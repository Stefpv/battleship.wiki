# <ins>Meeting Agenda</ins>
#### <ins>Roles</ins>
* Moderator: Neel<br>
* Reviewer: Stefan<br>
* Scribe: Jarek<br>
* Author: Isaac<br>

#### <ins>Agenda</ins>

* Review new classes and implementations <br>
* Show JUnit testing with 100% Coverage <br>
* Review Planning Game and User Stories <br>
* Review Risks <br>
* Review planning for next iteration <br>
* Feedback <br>

# <ins>User Stories Accomplished This Iteration</ins>
* As developers, we want to ensure that our code is well tested, so we mitigate bug risks as the project scales. <br>
* As a team, we want to ensure our project is well documented, so we don't have knowledge gaps in our documentation. <br>
* As a team, we want to have exhaustive code reviews, so we can ensure we are following our own standards. <br>
* As developers, we want to continue TDD so we can spend more time coding and less time debugging. <br>
* As a team, we want to continue to work on pairwise git branches to facilitate pair programming and avoid merge conflicts. <br>

# <ins>Planning Game</ins>
#### <ins>Release Planning</ins>
For milestone two, our release planning mainly revolved around building out the JUnit tests for our classes. We followed the instructions and concepts demonstrated in the 'Bowling Kata' video we watched during class. This way, we could ensure that our tests would fail, allowing us to have tests in place before writing the code. As a result, we could quickly build out our battleship infrastructure while ensuring full JUnit test coverage. 

From here, we split into pairs. Neel and Stefan took responsibility for the player and board classes. Similarly, Isaac and Jarek took responsibility for the ship class and documentation. Since user I/O and Perks are not requirements for this milestone, we left the main class and the perks class in our Kanban board's brainstorm and backlog column.

#### <ins>Iteration Planning</ins>
For this iteration, we immediately paired off into groups of two. Isaac and Jarek paired off to work on the ship class and documentation. Neel and Stefan paired off to work on the player and board classes. We knew that we had to ensure 100% testing coverage, so our first action item was to build out the testing suites for all of our classes and ensure 100% test coverage before writing any actual code. 

Additionally, we wanted to ensure that everything is reviewed and well tested before committing changes to our master branch. The system we came up with was to create new branches for each pair per milestone. This branching style worked well for us, and we'll continue to utilize this feature for future milestones. 

Once the tasks were assigned to each pair and the branches checked out from the main branch, we began to estimate the time it would take for our tasks. We annotated our time estimates and actual time spent in the Time Logs section of this wiki page. 

#### <ins>Summary</ins> 
Even though none of us had ever practiced this sort of TDD, where the developers write the test before the code, we all agreed to trust the process and stick to it. By the end of the week, we had our classes implemented with 100% JUnit test coverage. 

# <ins>Risk Assessment</ins>
#### <ins>Project Risks</ins>
At the onset of this iteration, we decided not to have the ship know its location per the feedback we received in milestone one. Our initial decision was to implement a board class. However, our initial idea of how the board class would work made us think it did not warrant its own class. 

However, as we approached the weekend, we were noticing that player class was becoming pretty large. Additionally, we also realized that this implementation also violated the single-responsibility principle. In the next iteration, we decided to bring back the board class. 

Since we got rid of the board class, we created a 2d array of zeros that would keep track of the ships' positions. This was enough for this class to work since the Player class function setShip() can place ships on the board by changing a zero to a one, and the hit() function can determine if there is a ship (1) or not (0) at a particular position in the enemy's board. However, we missed the fact that the Ship class can not keep track of a specific ship's location.

So, even though our Player class functions well for placing and determining where a ship is, they have no way of knowing which ship we are dealing with; this is a problem since we can't inflict damage on them. This will be fixed in our next iteration, most likely by re-adding the Board class, which will keep track of each ship's location and be aware of which specific ship it's dealing with. That will enable us to inflict damage on a particular ship whenever it is hit.

Last, Record is an inner class of Player. We are currently writing tests for Record's methods in PlayerTest, so it has tests for Player's methods and Record's methods. After looking at our UML diagram, we realized that our tests should be entirely separated by class for better organization.

#### <ins>Risks No longer Relevant</ins>
Not applicable for this milestone, we still have plenty of risks to go around, and they are all relevant. As an aside, we are currently discussing tabling the move ship perk because it introduces a sizeable amount of complexity to our implementation. We may bring back cannibalize ship for our fourth perk in place of move ship. If this ends up being the case, the move ship perk will be no longer relevant. 

#### <ins>Risk Mitigation Strategies</ins>
As stated previously, even though our Player class functions well for placing and determining where a ship is, they have no way of knowing which ship we are dealing with. 

This will be fixed in our next iteration by bringing back the Board class, which will keep track of each ship's location and be aware of which specific ship it's dealing with. This approach enables us to inflict damage on a particular ship whenever it is hit.

Overall, our risk mitigation strategies going forward will be as follows:
* Continue with TDD and JUnit testing while ensuring 100% test coverage. 
* Bring back the board class to facilitate better cooperation between classes.
* Place major emphasis on persevering the single responsibility principle.
* Ensure our classes continue to be highly cohesive and loosely coupled.
* Pay special attention to class bloat while looking for additional decoupling opportunities.
* Continue to refactor, streamline, and test exhaustively as possible.  

# <ins>Time Logs</ins>
#### <ins>Meeting Times</ins>
* 13 Feb 2021 - 180 Minutes - IntelliJ, Git, JUnit, setup and configuration.<br>
* 15 Feb 2021 - 120 Minutes - Pair Programming Assignments, Class and Task Delegation.<br>
* 20 Feb 2021 - 130 Minutes - Discuss planning game, review and merge pairwise repo branches into the master branch. 
* 21 Feb 2021 - 030 Minutes - Last meetup before submitting M2, crossed the t's dotted i's.

#### <ins>Time Esimtates</ins>
* 5 Hours - Main.java <br>
* 4 Hours - Ship.java <br>
* 4 Hours - Player.java <br>
* 4 Hours - Board.java - The board resides in the player class; it will be its own class in the next iteration.<br>
* 0 Hours - Perks.java - NA for Milestone 2, not supposed to implement perks this iteration.<br>
* 4 Hours - Git Wiki, Documentation, and Miscellaneous<br>

#### <ins>Actual Time Spent</ins>
13 Feb 2021 - 207 Minutes - Player.java Testing and Implementation - Neel & Stefan.<br>
14 Feb 2021 - 150 Minutes - Player.java Testing and Implementation - Neel & Stefan.<br>
15 Feb 2021 - 150 Minutes - Ship.java Testing and Implementation - Isaac & Jarek.<br>
16 Feb 2021 - 090 Minutes - Player and Board.Java Testing and Implementation - Neel & Stefan.<br>
16 Feb 2021 - 120 Minutes - Documentation and Wiki - Isaac & Jarek.<br>
17 Feb 2021 - 270 Minutes - Player.java Testing and Implementation - Neel & Stefan.<br>
20 Feb 2021 - 120 Minutes - Documentation, UML, and wiki updates - Isaac & Jarek.