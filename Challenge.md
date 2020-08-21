We are planning the 5th WBA Hackathon with the theme of working memory.  Since working memory is necessary for ‘fluid’ cognitive functions such as planning, its realization is one of the important steps toward AGI.

# Challenge Overview
(Delayed) Match-to-sample (DMTS) tasks will be used. A match-to-sample (MTS) task is a task to find matching figures among distractor figures.

In a delayed MTS task, the original figure is shown, and then hidden, so you have to remember its appearance. Two or more candidates for the matching figure are displayed, and the correct (matching) one must be selected.

The correct figure is selected by pressing a button (human player) or generating an action (computer agent).

## Sessions
Gameplay in the challenge is organized into Sessions. A session has 3 periods - a Tutoring period, in which the correct logic for the game is demonstrated several times; an inter-period, which signals transition from the Tutoring period, and a Gameplay period, in which the Agent (or human) player must generate the correct actions. 

Game rules and logic persist for the duration of one Session only. Each Agent must complete many sessions.

![Flowcharts describing the Hackathon tasks](https://github.com/wbap/WM_Hackathon/blob/master/resources/outline.png?raw=true)

## Phases
The challenge is organized as 3 phases:

1. Pretraining. During pretraining, Agents are allowed to slowly (statistically) learn typical features in the environment and how to control their gaze and select actions. However, no rewards are provided. Pretraining must therefore be unsupervised, or self-supervised according to some internal goals. The idea of pretraining is to develop some core capabilities before learning about the actual task.

2. Training. During training, Agents are provided with Reward signals that indicate the correct response (or not). During this phase, Agents should learn strategies for solving the different game types, and potentially how to detect the current game logic by observing the tutoring actions. 

3. Evaluation. In the Evaluation phase the Agent must not permanently learn. Rewards are provided for consistency and performance measurement. However, the Agent can vary its internal state during Sessions, representing temporary or fast learning in response to observed Tutoring or Rewards.

## Objectives
The objective is for the Agent to learn to use Working Memory to complete tasks. We envisage that the multi-task scenario presented requires working memory to retain current game rules and - in the delayed tasks - original stimulus figure. The pretraining and training phases are intended to permit lifelong learning of basic visual processing and motor strategies, and then learning to adapt these to a specific task.

The agent is assumed to have central and peripheral vision (like human beings). That is, only the central field of vision has high resolution.  In order to recognize a figure precisely, the agent has to capture the figure in the central field.  Note that comparing figures this way requires working memory.

# Task Details
The screen presented to the Agent is divided into 3 areas. At the top is the Sample area, where the original stimulus figure is displayed. The middle row contains the matching figure and one or more distractor figures. The bottom row contains buttons corresponding to the figures. The correct action is to "press" the button below the matching figure (In the example above, the **shape** of the correct figure is the same as the sample, while the color and orientation may differ. This is because in this session, the task is shape-matching.) Note that an option for "no matching figure" may be added in the hackathon as an additional game type. If the agent responds correctly, it is rewarded (+1). An incorrect answer results in a reward of -1.

![Screen areas](https://wba-initiative.org/wp-content/uploads/2020/06/2020WBAHackathonTaskView0.png)

In the figure below, the full list of screens displayed are shown with numbers to indicate order. Specifically, the "delayed" task is illustrated, where the original sample is hidden before the choices are displayed.

![Screenshots of typical screens. See text for details.](https://github.com/wbap/WM_Hackathon/blob/master/resources/typical_screens.png?raw=true)

## Variables

Operations such as rotation and expansion may be applied to the figures to be compared (invariant object identification). In the delayed match-to-sample task, the judgment must be done after the reference figure disappears from the screen.
Given a new task set, the agent is to learn which features should be attended from a few example answers presented before working on the task (few-shot imitative rule learning).

![Varying stimuli positions](https://github.com/wbap/WM_Hackathon/blob/master/resources/stimuli%20positions.png?raw=true)

# Active vision system


In a non-delayed sample matching task, the sample figure is presented during the selection of a target, where WM is still required as the agent has to retain information during gaze shifting.



![Effect of intent on gaze control. From Yarbus, 1967](https://upload.wikimedia.org/wikipedia/commons/d/d2/Yarbus_The_Visitor.jpg)

![Mockup of views obtained by agent with foveated vision system. The agent controls the gaze position.](https://github.com/wbap/WM_Hackathon/blob/master/resources/active_vision.png?raw=true)

