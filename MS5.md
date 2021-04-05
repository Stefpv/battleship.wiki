# <ins>Meeting Agenda</ins>
#### <ins>Roles</ins>
* Moderator: Stefan <br>
* Author: Isaac <br>
* Reviewer: Neel <br>
* Scribe: Jarek <br>

#### <ins>Agenda</ins>

* Review requirements, interactions, and implementations <br>
* Show JUnit testing with 100% Coverage <br>
* Review Planning Game and User Stories <br>
* Review Risks <br>
* Review planning for next iteration <br>
* Feedback <br>

# <ins>User Stories Accomplished This Iteration</ins>
* As battleship developers we want to add more interesting mechanics to our game. 
* As we continue to learn about OOAD, we want to ensure our system does not violate any OOAD design principles.
* As aspiring software developers, we want to ensure that our system meets the defined system requirements.
* As our system grows, we want to ensure high cohesion and loose coupling.
* As developers, we want to ensure our code with well-tested via TDD. 
* As OOAD practitioners, we want to ensure new features added to our system are open to extension but closed to modification.

# <ins>Planning Game</ins>
#### <ins>Release Planning</ins>
For milestone 5, our release planning entails first prioritizing the features annotated in the requirements document and implementing a game class with an observer pattern to update the relevant states of the other classes. We want to ensure that these features are implemented with regard to high cohesion and loose coupling. Our second priority is to start implementing a sufficient main method to start testing inter-class communication to identify potential edge cases we have yet to account for, as well as a CLI interface.

Additionally, we decided to add our 'nuke' feature. This is a feature that acts as a mercy rule for a play that is getting dominated by its opponent. If a player gets a hit-streak of 5, the nuke feature is activated. The player can then deploy the nuke and end the game; similar to call of duty where a player that gets a 20-kill streak gets the nuke. This introduces more complexity and more state-tracking of classes; however, we think it is a fun feature to implement. We also agreed to add another perk; the "B2 Bomber." The B2 Bomber perk when activated guarantees a hit. The user does not have to input any coordinates, the bomber just hits a random enemy position. Every player gets the B2 Bomber at the start of every game; however, they can only use the B2 Bomber once.

#### <ins>Iteration Planning</ins>
We've found coding in a group of four effective so we'll continue this practice as our project becomes more complex. Currently, we all get on zoom and work on the code in a round-robin fashion this way one group member is coding but has the eyes and assistance of three other members. This approach combined with TDD has allowed us to resolve bugs quickly and effectively. 

#### <ins>Summary</ins> 
We will continue to practice TDD while implementing the new requirements. Additionally, we are setting up additional git branches for testing inter-class communication. Last, we want to ensure that our system reflects OOAD practices and standards as the system continues to scale.
 
# <ins>Risk Assessment</ins>
#### <ins>Project Risks</ins>
Right now, the biggest project risk is accounting for all the possible user interactions and handling the respective interactions via bounds checkings, error handling, etc... We spent most of this milestone trying to get a working MVP. Now we have to focus on bounds checking and error handling.

#### <ins>Risks No longer Relevant</ins>
We did some major refactoring and continue to do more, but we can't think of any risks that are no longer relevant because the project is becoming increasingly complex.

#### <ins>Risk Mitigation Strategies</ins>
Similar to the previous milestone, our risk mitigation strategy going forward is as follows:
* Set up additional intermediate git branches for testing inter-class communications.
* Set up a pseudo-master branch to better avoid merge conflicts when merging into the master branch.
* Continue with TDD and JUnit testing while ensuring 100% test coverage. 
* Place major emphasis on persevering the single responsibility principle.
* Ensure our classes continue to be highly cohesive and loosely coupled.
* Continue to refactor, streamline, and test exhaustively as possible. 
* Conduct exhaustive code reviews before merging pairwise development branches into the master branch. 
* Make continuous backups of the master branch to have a copy of it to fall back on if necessary. 

# <ins>Time Logs</ins>
#### <ins>Time Esimtates</ins>
12 hours - General refactoring <br>
12 hours - implementing game class with observer pattern <br>
06 hours - Tests, error handling, edge cases, etc... <br>

#### <ins>Meeting Times</ins>
22 March 2021 - 0 hours and 30 minutes - entire group. <br>
29 March 2021 - 1 hours and 00 minutes - entire group. <br>

#### <ins>Actual Time Spent</ins>
31 March 2021 - 4 hours and 30 minutes - entire group.<br> 
01 April 2021 - 2 hours and 15 minutes - entire group. <br>
02 April 2021 - 3 hours and 30 minutes - entire group.<br>
03 April 2021 - 2 hours and 30 minutes - entire group.<br>
04 April 2021 - 9 hours and 28 minutes - entire group.<br>
