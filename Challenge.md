We are planning the 5th WBA Hackathon with the theme of working memory.  Since working memory is necessary for ‘fluid’ cognitive functions such as planning, its realization is one of the important steps toward AGI.

# Challenge Overview
(Delayed) Match-to-sample (DMTS) tasks will be used. A match-to-sample (MTS) task is a task to judge whether figures presented are the same.

In a delayed MTS task, the original figure is shown, and then hidden. Two or more candidates for the matching figure are displayed, and the correct (matching) one must be selected.

The correct figure is selected by pressing a button (human player) or generating an action (computer agent).

Agents are allowed to pre-learn (e.g., learning that selecting a button leads to reward).
The agent is assumed to have central and peripheral vision (like human beings). That is, only the central field of vision has high resolution.  In order to recognize a figure precisely, the agent has to capture the figure in the central field.  Note that comparing figures this way requires working memory.
![Flowcharts describing the Hackathon tasks](https://github.com/wbap/WM_Hackathon/blob/master/resources/outline.png?raw=true)

![Screen areas](https://wba-initiative.org/wp-content/uploads/2020/06/2020WBAHackathonTaskView0.png)


If the agent has responded correctly, it is rewarded.  The correct answer is to choose the button below the ‘same’ figure as the sample figure (in the example above, the shape of the correct figure is the same as the sample, while the color and orientation differ).
Note that an option for ‘no same figure’ may be added in the hackathon.

For a non-delayed sample matching task, the sample figure is presented during the selection of a target, where WM is still required as the agent has to retain information during gaze shifting.

![Screenshots of typical screens. See text for details.](https://github.com/wbap/WM_Hackathon/blob/master/resources/typical_screens.png?raw=true)

Operations such as rotation and expansion may be applied to the figures to be compared (invariant object identification). In the delayed match-to-sample task, the judgment must be done after the reference figure disappears from the screen.
Given a new task set, the agent is to learn which features should be attended from a few example answers presented before working on the task (few-shot imitative rule learning).


![Varying stimuli positions](https://github.com/wbap/WM_Hackathon/blob/master/resources/stimuli%20positions.png?raw=true)

![Effect of intent on gaze control. From Yarbus, 1967](https://upload.wikimedia.org/wikipedia/commons/d/d2/Yarbus_The_Visitor.jpg)

![Mockup of views obtained by agent with foveated vision system. The agent controls the gaze position.](https://github.com/wbap/WM_Hackathon/blob/master/resources/tunnel_vision.png?raw=true)

