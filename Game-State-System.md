# How to use the Game State System

## Set-Up

To set-up the Game State System:

1. Create an empty game object.
1. Give this empty game object the "ContextBehaviour" script
1. Create a "Game Context" asset and a "Game State Scriptable" asset
1. The empty game object's Context Behaviour script has a reference to a Context and a Game State Scriptable. Assign these references with the newly created assets.
1. Click on the Game State Scriptable asset and, in the inspector, use the pop-up to select a starting state. An initial state is recommended as this will be the current state when the game is started. If an initial states doesn't exist, you will need to create one by using the Game State Editor.
1. Create a "Condition Scriptable" asset. This scriptable object keeps a list of every event in the project and a bool for checking if the event has been raised.
1. Click on the Game Context asset and drag the Condition Scriptable to the Condition Scriptable reference in the inspector.

The game state system is now set-up. 

## Creating States

The Game State Editor is used to see a list of all created game states and allows a user to create more states and give them transition conditions.

When a state is created, a new .cs file is added to the project with the name of the state and the conditions for transitioning to another state already implemented. It is up to the user to add additional functionality to the state's Update, OnEnter, and OnExit functions.

Make sure that there is an event that can be raised for each transition.

To create a state:
1. Make sure that there is an event that can be raised for each transition.
1. Input a string into the text field for the state's name. Do not use spaces.
1. Input an integer into the second field, for the number of transitions that this state can make.
1. Once you input a number, the editor will make an equal number of lines for the conditions. Each line contains 2 pop-ups. The first pop-up will be the event that needs to be raised for the transition to take place. The second pop-up will be the state to transition to.
1. Once you have finished setting up the transition conditions, click the "Create a New GameState" button.

The state will be added to Assets/Scripts/State/ of the project folder. The Game State Editor will refresh and the new state can be seen in the list on the left side of the window.

## Using the Game States

Now that the game state system is hooked up and states are made, to actually use the states add a Game Event Listener component to the empty game object for each transition.

For every Game Event Listener:

1. Drag a Game Event to the Game Event reference in the inspector. 

1. Click the '+' to add a response.

1. Drag the Condition Scriptable asset to the object reference.

1. Click the "No Function" pop-up, mouse-over ConditionScriptable, and select the Toggle function.

1. Input the name of the Game Event in the text field.