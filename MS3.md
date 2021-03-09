# <ins>Meeting Agenda</ins>
#### <ins>Roles</ins>
* Moderator: Isaac <br>
* Author: Stefan<br>
* Reviewer: Jarek<br>
* Scribe: Neel <br>

#### <ins>Agenda</ins>

* Review new classes, requirements, and implementations <br>
* Show JUnit testing with 100% Coverage <br>
* Review Planning Game and User Stories <br>
* Review Risks <br>
* Review planning for next iteration <br>
* Feedback <br>

# <ins>User Stories Accomplished This Iteration</ins>
* As budding OOP developers, we want to ensure our system is highly cohesive and loosely coupled.
* As students we want to ensure that we are meeting the new battleship requirements. <br>
* As new developers, we want to ensure that our code is well tested, so we mitigate bug risks as the project scales. <br>
* As a team, we want to ensure our project is well documented, so we don't have knowledge gaps in our documentation. <br>
* As a team, we want to have exhaustive code reviews, so we can ensure we are following our own standards. <br>
* As developers, we want to continue TDD so we can spend more time coding and less time debugging. <br>
* As a team, we want to continue to work in pairs to facilitate pair programming and avoid merge conflicts.<br>

# <ins>Planning Game</ins>
#### <ins>Release Planning</ins>
For milestone 3, our release planning mainly revolved around decoupling the board class from the player class. Additionally, we planned to implement the new requirements while ensuring 100% test coverage. We also planned to bring in a new 'Perks' class which would house the sonar pulse requirement while also giving us a class to house the additional perks we brainstormed in homework 1. With these plans in place, we again split into pairs and began building our tests to continue the practice of TDD. 

We split into pairs, with Neel and Stefan taking the player class to continue decoupling and implementing a separate board class. Isaac and Jarek took the Perks class, updating the ship class and continuing our process of documentation.  We then opened up issues on our Kanban board and assigned them accordingly. 

#### <ins>Iteration Planning</ins>
We agreed to continue our TDD practice for this iteration while ensuring each of our classes maintains the single responsibility principle and 100% testing coverage.  Neel and Stefan continued their work on decoupling the board class from the player class, and Isaac and Jarek took the new Perks class along with documentation. 

We backed up the master branch from our previous milestone before starting our work to ensure we still had a copy of the master branch we could revert to if anything crazy happened during this iteration. 

We all agreed that once each pair had a working branch with 100% testing coverage, the other pair would conduct the code review before merging the pair's branch into the master branch. 

Again, Once the tasks were assigned to each pair and the branches checked out from the main branch, we began to estimate the time it would take for our tasks. We annotated our time estimates and actual time spent in the Time Logs section of this wiki page.

#### <ins>Summary</ins> 
Now that we are more familiar with TDD, it has become a crucial part of our workflow. The process has already proved itself after the previous milestone, so we want to continue practicing TDD as our project continues to scale with each milestone. 

# <ins>Risk Assessment</ins>
#### <ins>Project Risks</ins>
Homework 3 yielded some valuable insights into our current system design. It was clear that the board class should be decoupled from the player class. The project risks in iteration primarily manifest in the interaction between the classes. For example, if the player activates the sonar pulse, the need to decide which ship to activate it from, and then the ship's placement determines which part of the board is revealed by the ship. This type of multi-class interaction requires balance, and we should mitigate risk accordingly. 

Generally, as our system continues to scale, so will the complexity and risk potential. Overall, we need to be cognisant of having exhaustive testing sweet as we continue to add additional features and classes to our battleship implementation. We now realize the utility of TDD, and the fact that it mitigates risk so well drives us to make our tests more exhaustive. After all, an ounce of prevention is worth a pound of cure. 

#### <ins>Risks No longer Relevant</ins>
Our primary risk from the previous milestone was the board and player being tightly coupled. We have since decoupled the board from the player class, ensuring the player class no longer violates the single responsibility principle.  Additionally, as we learned from our previous mistake, we decided to implement a separate perks class to ensure that SRP is maintained throughout the system. As a result, we can conclude the risk of the player class violating SRP and the player class becoming a 'god' class is now no longer relevant. 

#### <ins>Risk Mitigation Strategies</ins>
Similar to the previous milestone, our risk mitigation strategy going forward is as follows:
* Continue with TDD and JUnit testing while ensuring 100% test coverage. 
* Place major emphasis on persevering the single responsibility principle.
* Ensure our classes continue to be highly cohesive and loosely coupled.
* Pay special attention to class bloat while looking for additional decoupling opportunities.
* Continue to refactor, streamline, and test exhaustively as possible. 
* Conduct exhaustive code reviews before merging pairwise development branches into the master branch. 
* Make continuous backups of the master branch to have a copy of it to fall back on if necessary. 

# <ins>Time Logs</ins>

#### <ins>Meeting Times</ins>
28 Feb 2021 - 030 Minutes - Initial milestone meetup, decide tasks and responsiblities for this iteration. <br>
03 Mar 2021 - 060 Minutes - Project sync and progress checks. <br>
04 Mar 2021 - 090 Minutes - Final milestone repo meetup: Merge branches and tag repo for submission. <br>


#### <ins>Time Esimtates</ins>
Refactor Board and Player classes - 4 hours <br>
Update Ship class - 3 hours <br>
Add/Test new requirements - 2 hours. <br>


#### <ins>Actual Time Spent</ins>
01 Mar 2021 - 120 Minutes - Update wiki and docs - Isaac and Jarek <br>
01 Mar 2021 - 240 Minutes - Refactor Board and Player classes. - Neel & Stefan. <br>
02 Mar 2021 - 120 Minutes - Update ship classes for integration into board classes - Isaac & Jarek. <br>
03 Mar 2021 - 360 Minutes - Refactor Board class, integrate Ship class, and create Sonar - Neel & Stefan