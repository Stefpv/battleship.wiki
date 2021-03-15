# <ins>Meeting Agenda</ins>
#### <ins>Roles</ins>
* Moderator: Stefan<br>
* Author: Jarek<br>
* Reviewer: Neel<br>
* Scribe: Isaac<br>

#### <ins>Agenda</ins>

* Review new classes, requirements, and implementations <br>
* Show JUnit testing with 100% Coverage <br>
* Review Planning Game and User Stories <br>
* Review Risks <br>
* Review planning for next iteration <br>
* Feedback <br>

# <ins>User Stories Accomplished This Iteration</ins>
* As we continue to learn about OOAD, we want to ensure our system does not violate any OOAD design principles.
* As aspiring software developers, we want to ensure that our system meets the defined system requirements.
* As our system grows, we want to ensure we have high cohesion and loose coupling.
* As developers, we want to ensure our code with well-tested via TDD. 
* As OOAD practitioners, we want to ensure new features added to our system are open to extension but closed to modification.

# <ins>Planning Game</ins>
#### <ins>Release Planning</ins>
For milestone 4, our release planning entails first prioritizing the features annotated in the requirements document. We want to ensure that these features are implemented with regard to high cohesion and loose coupling. Our second priority is to start implementing a sufficient main method to start testing inter-class communication to identify potential edge cases we have yet to account for. 

So far, we'll need to do some refactoring in the ship class to accommodate the submarine. Additionally, this entails that we also extend our board class to account for scenarios where a submarine resides underneath a ship. 

For this milestone, we agreed to split into pairs again. However, because this milestone requires that several classes communicate with one another, we decided to approach this milestone as a team of four rather than two pairs.  We believe this strategy allows us to quickly set up git branches for testing inter-class communication. Additionally, each team member will be well-informed throughout the iteration of this milestone. 

#### <ins>Iteration Planning</ins>
Similar to milestone 3, we agreed to continue our TDD practice for this iteration. This practice has worked out very well for us because it allows us to identify potential bugs more or less before they occur. Additionally, after milestone three, we are well postured to ensure that our classes do not violate the SRP. 

We agreed to work as a group of four in this iteration due to the requirements' increased complexity. For example, we see the space laser perk interacting with both the player class and board class while belonging to the perks class. We felt working within this type of complexity was better suited for a single team of four rather than two teams of two.

Similar to milestone 3, we agreed to stick with our strategy of setting up a pseudo-master branch which we have named developM4. We set more git branches for the team from our development branch to test inter-class communication and implement the new requirements.

#### <ins>Summary</ins> 
We will continue to practice TDD while implementing the new requirements. Additionally, we are setting up additional git branches for testing inter-class communication. Last, we want to ensure that our system reflects OOAD practices and standards as the system continues to scale.
 
# <ins>Risk Assessment</ins>
#### <ins>Project Risks</ins>

#### <ins>Risks No longer Relevant</ins>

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

#### <ins>Time Esimtates</ins>

#### <ins>Actual Time Spent</ins>