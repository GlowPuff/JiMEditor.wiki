# Getting Started
Start the app and select "New Standalone Scenario" under the New Project section on the right. Campaigns are not supported yet.

A Scenario is made up of a few core components - Chapters, Objectives, Interactions and Triggers. Each component has its own Wiki page with detailed information (see the sidebar on the right). For now, start with **Editor Basics** below for an overview of what makes up a Scenario and learn about the app's editing features.

A video demonstration of the editor can be [viewed on YouTube](https://www.youtube.com/watch?v=J5u6YwjxIgU).

A [recommended Workflow](https://github.com/GlowPuff/JiMEditor/wiki/Workflow) is also available for reference while creating your Scenarios.

# Editor Basics
Learning the basics of what makes up a Scenario will make building your creations easier. Learn about the root Scenario Settings, an overview of the core components, and basic editing tasks.

## Scenario Settings
The Scenario Title can be changed at any time by clicking its text at the top of the app window and hitting Enter to confirm. The Scenario Settings can be viewed by clicking the gear button to the right of the Scenario Title. Here, you can specify a starting Objective to show the players, add any Threat thresholds your mission will have, and edit the Intro and ending Resolution text. This is also where you specify whether the Scenario is a Journey with map tiles, or a Battle on the large square gameboard mats. **Only Journeys are supported by the companion app at this time**.

## Components Overview
### Chapters
A Chapter describes a group of tiles on the playing table. When Chapters are triggered, the companion app instructs the players which tile numbers to prepare, followed by showing where to lay them out on the playing table. Chapters have optional story text that is shown after being triggered. Scenarios are required to have at least one Chapter which is triggered when the Scenario first starts. This first Chapter is already created for you when you create a new Scenario, named **Start**, and it cannot be removed. When Chapters are triggered to be placed on the playing table, the companion app decides how adjacent Chapters fit together, which will be different every time the Scenario is played. 

Tiles created for a Chapter can be either **Fixed** or **Random**, specified in the Chapter Editor (click Properties in the Chapter box on the main screen). **Fixed tiles** will be laid out on the board exactly as you design them (position and rotation) in the Tile Editor. The only "randomness" will be **how they connect** to adjacent Chapter tiles. **Random tiles** are tile numbers chosen by you (up to 4) in the Random Tile Pool Editor and placed randomly by the companion app when the Chapter they're in is triggered. You do not have control over their position or rotation relative to each other. Each time the Scenario is played, the layout of Chapters with random tiles will be different (position and rotation).

### Objectives
Objectives are optional story elements that give the players a specific task to complete. One Objective can be active at a time. When you start a new project, a default Objective is created for you (named **Default Objective**).

An Objective can be triggered to start, and itself can fire a Trigger when it's completed by the players.

### Interactions (also called **Events**)
Interactions provide a means to present players with challenges, choices and simple text. There are 5 types of Interactions: Text Dialog, Story Branch, Monster Threat, Stat Test, and Decision Interaction. 

The **Text Dialog** is a popup window that displays text to the players.

The **Story Branch** tests whether a specified Trigger has been set, then fires additional Triggers or Events based on the result.

**Monster Threats** describe one or more groups of monsters that are spawned on the board.

**Stat Tests** present an Attribute test to the players. Players must draw a specified number of successes on their card draw in order to pass a test. 

**Decision Interactions** present 2 (optionally 3) choices to the players. These choices are presented in the companion app with buttons labeled with text you specify. Depending on which choice the players choose, Triggers are fired so you can keep track of which choice was made.

### Triggers
Triggers have 2 purposes. First, they instruct the companion app to activate Events. Second, and simultaneously, they hold a value of either true or false. Triggers start off with a value of false, and change to true when they are "triggered". For example, **Story Branches** can check the value of a Trigger (either true or false) and fire off additional Triggers or Events depending on the result. **Triggers can only be fired ONCE**.

When you start a new Scenario, the editor creates 2 useful Triggers to start you off - **"Scenario Ended"** and **"Objective Complete"**. These are described in the **Tutorial** and can be deleted if you won't be using them.

## Adding and Editing Components
There are 2 ways to add new components to a Scenario. Along the top of the app window are 4 buttons, one for each component type you can create. Click the button for the component you want to add. This will open the properties window for that component. Click the green check to finalize your settings, or click the X to cancel.

The other way to add new components can be found along the left side of the app window. There, you will find 3 sections - Objectives, Events, and Triggers. Click the green + button for the component you want to create. 

Chapters can only be created by using the New Chapter button along the top of the app window. Chapters you create will stack up in rows in the middle of the app window. You can edit a chapter by clicking its Properties button.

To edit a component, select the component's name in the dropdown menu in the left panel and click the gray Properties button (gear icon) to open its editor window.

To permanently remove a component from the Scenario, select its name in the dropdown menu in the left panel and click the red X button.

**Be careful when removing components. If you have other components referencing a component you remove, your Scenario naturally won't work as you expect.**

## Your First Journey
Now you're ready to start tinkering with your own Scenario. Check out the [Tutorial](https://github.com/GlowPuff/JiMEditor/wiki/Tutorial) to learn the workflow of creating your own Journey.