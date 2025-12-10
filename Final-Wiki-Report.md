## 1. Final Artifact links
### 1.1 [Final Abstract](https://github.com/CSC4790-Fall2025-Org/final-presentation-2025/blob/main/abstract/SLICES%20Abstract) – SLICES <br>
Ava Drewer, Ryan Loftus, Turner Inge
### 1.2 [Poster](https://www.canva.com/design/DAG32SbupmI/Nm79o01km4uTHQjlUdmd7w/view?utm_content=DAG32SbupmI&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=h937bb1867c)

### 1.3 [Lightning Talk](https://github.com/CSC4790-Fall2025-Org/final-presentation-2025/blob/main/lightning-talk/Slices%20Lightning%20Talk.pptx)
### 1.4 [Project Management](https://github.com/orgs/CSC4790-Fall2025-Org/projects/18) 
### 1.5 [Final Demo Video](https://villanova-my.sharepoint.com/:v:/r/personal/koberm01_villanova_edu/Documents/2025%20Senior%20Projects/8-Slices/Final%20Deliveries-%20SLICES-20251209_151202-Meeting%20Recording.mp4?csf=1&web=1&e=meS6v0) 

## 2. Requirements
### 2.1 Key User Stories
|User story| Status (*Where its from)| 
   | ------------- | ------------- | 
   | As a casual gamer, I want to see a screen that is minimal and not overcrowded so that I don't get confused | Met *shallow trench |
   | As a user I want to be able to play simple games so I can relieve stress throughout my day | Met *shallow trench |
   | As an everyday gamer I want to be able to sign into a slices account so that I can save my streak and scores | Met *shallow trench|
   | As a Users I want to be able to update profile picture | Met *shallow trench |
   | As a busy student, I want to sign in to my Slices account with my email so that my progress is saved when I switch devices. | Met *demo 1|
   | As someone with two jobs, I want quick and sim#ple stress-relief games so that I can relax during short breaks | Met *demo 1|
   | As a competitive person, I want to connect with friends on the platform so that I can compare my progress with theirs. | Met *demo 1|
   | As an older and less tech-savvy user, I want simple navigation so that I can reach any main feature in two taps or fewer. | Met *demo 1 |
   | As someone with limited free time, I want games to load within 3 seconds so that I can start playing right away. | Met *demo 1|
   | As a user I'd like to compare my scores to those locally nearby  |  deferred  |

### 2.2 Requirements Analysis Artifact
   Initial Wireframe<br>
<img width="247" height="500" alt="image" src="https://github.com/user-attachments/assets/bcac29d9-2d91-42ba-a13c-1c9b3503e498" />

## 3. Scope Adjustments<br>
Some scoping aspects that changed were that of the leaderboard. Initial goals were to show the local scores, but changed to show the scores of the entire database daily scores which you can then filter, by all-timescores or your friends. As the project progessed some scoping evolved such as the variety of games and how the skip would work. More specifically the skip went from being planned as a swiping feature to a button feature.

## 4. Risks
### [Risk Identification & Mitigation Plans](https://github.com/CSC4790-Fall2025-Org/section-002-slices/wiki/Risk_Identification_Mitigation_Plans)


## 5. Design
### 5.1 Design Narrative
New content – Provide a one-paragraph narrative to accompany your updated design diagram.
### 5.2 Design Diagram(s)
Link to your updated design diagram here.

## 6. Implementation

### 6.1 Development Environment
   [Tech Stack](https://github.com/CSC4790-Fall2025-Org/section-002-slices/wiki/Tech-Stack)

### 6.2 [Implementation Challenges](https://github.com/CSC4790-Fall2025-Org/section-002-slices/wiki/Implementation-Challenges)
### 6.3 Code Samples
## Leaderboard display
    onSnapshot(q, (snap)``` => {
        setLeaderboard(
          snap.docs.map((d, i) => ({
            rank: i + 1,
            username: d.data().username,
            score: d.data().Score,
            ProfilePic: d.data().ProfilePic || null
           }))
        );
      });
## Game Card Styling
    .game-card {
      position: absolute;
      width: 90vw;
      max-width: 600px;
      height: 80vh;
      background: #ffffff;
      color: #000;
      border-radius: 24px;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.4);
      padding: 24px;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      transition: transform 0.6s ease, opacity 0.6s ease;
    }


## 6.4 User Interface
<img width="692" height="309" alt="image" src="https://github.com/user-attachments/assets/4318b1a3-1371-48d8-9a4c-bf1613db8862" />
<img width="687" height="309" alt="Screenshot 2025-12-10 142939" src="https://github.com/user-attachments/assets/30742666-031f-4e05-9f3c-2890bc5a5752" />



## 7. Testing
### [Test Scenarios](https://github.com/CSC4790-Fall2025-Org/section-002-slices/wiki/Testing-Scenarios-%231,-%232,-%233-&-Results)
### 7.3 Known Issues
#### Some Issues from kanban
 > [1.](https://github.com/CSC4790-Fall2025-Org/section-002-slices/issues/100)<br>
 > [2.](https://github.com/CSC4790-Fall2025-Org/section-002-slices/issues/102)

# 8. Future Plans for the Project
> We are considering continuing with our project, but have agreed to step away and take a bit of time to think big-picture and come back in with a clear head. If we were to continue, it would likely be as a hobby project that we could release in a more official way (app marketplace or an independent domain). If we continue, it would likely be as a team, but current team members are welcome to do whatever work on it they see fit.

# 9. Project Retrospective
## 9.1 Reflection  
> Looking back across the sprints of this project, we concluded that we met our visions we established in the beginning (creating a simple game targeted towards a casual gaming audience). In terms of improvement, we would have liked to be more diligent with the Kanban board, working on creating, updating, and closing issues more efficiently and timely. ne of the main topics we learned throughout the project is managing our time effectively as a team, and using GitHub to maximize our efficiency. We also learned how to split our long-term goal into shorter sprints. 
## 9.2 Curriculum 
> We used a lot of what we learned from our courses in our tech stack. Topics like React that we learned in CSC 2053 were integral to the foundations of our project, and experimenting with Firebase tools that we learned in various cybersecurity courses helped us build up the backend. In terms of additional topics, a more in-depth catch-up on GitHub would be a great addition, as building on what we’ve learned in previous courses and exploring new aspects would allow students to take advantage of what GitHub offers.
## 9.3 Advice 
> It is perfectly normal to feel a roller coaster of emotions throughout the semester; feeling excited, tired, burnt out, and frustrated, sometimes all at the same time, is typical for a long-term project like this one. For those creating a project in one semester, it’s a lot of building a foundation, and for those expanding on an existing project, exploring higher-level concepts may be tedious. Remember to take breaks, communicate with your teammates, and try to keep everything balanced.
