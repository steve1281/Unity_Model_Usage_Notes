----

[TOC]

----


# Unity Models

- link: None
- Author: Me

## Unity, quick reminder of QWERTY tools:

| Command | Tool/Mode | Description |
| :--- | :--- | :--- |
| **Q** | Hand | For panning and navigating the Scene view. |
| **W** | Move | For translating (moving) objects along their X, Y, and Z axes. |
| **E** | Rotate | For rotating objects around their local or global axes. |
| **R** | Scale | For uniformly or non-uniformly scaling (stretching/resizing) objects. |
| **T** | Rect Transform | Primarily used for UI elements and 2D objects. |
| **Y** | Transform | A combination of the Move, Rotate, and Scale tools in a single gizmo. |

# Housekeeping
- I am using 6000.4.3f1 (Supported)
- Universal Render Pipeline is active
- Remove the Readme Assets from URP
- In my notes, I  refer to panels as:

| &nbsp; Panel Name &nbsp; | &nbsp; Short Form &nbsp; | &nbsp; Description &nbsp; |
| :--- | :--- | :--- |
| &nbsp; Scene | &nbsp; **S** | &nbsp; Where you can drag objects and build 3D scene |
| &nbsp; Hierarchy | &nbsp; **H** | &nbsp;  See objects and their inheritance |
| &nbsp; Inspector | &nbsp; **I** | &nbsp; Detailed information on components for selected object &nbsp;|
| &nbsp; Project | &nbsp; **P** | &nbsp;  See resources relative to file directory |
| &nbsp; Game | &nbsp; **G** | &nbsp; Where the game is played |

- Coil whine bothers me, so:
<pre style="background-color: #1a1a1a; color: #ffffff; padding:15px; margin:5px">
Go to Edit > Preferences.
Select the General section.
Under Interaction Mode, change the setting from No Throttling (or Default) to Monitor Refresh Rate
</pre>

# Simple Scene
<pre style="background-color: #1a1a1a; color: #ffffff; padding:15px; margin:5px">
Create a ground for character to stand on and fix camera angle. 
Also, setup initial folder structure and add master script.
</pre>
## Set up folders
- P, Assets
    - create folder: Materials
    - create folder: Scripts
    - create folder: Prefabs

## Set up play area
- rclick H; create 3D Object, cube rename Ground
- rclick H; create empty, rename Environment
- drag H, Ground into H, Environment
- H, Environment, Ground
    - Position: 0 .5 0
    - Rotation: 0 0 0
    - Scale: 20 1 20
- P, Assets, Materials; new material, rename LightBrown
    - BaseMap: F4A460 
- drag P, Assets, Materials, LightBrown onto H, Ground
- H, Main Camera:
    - Position: 0 6 8
    - Rotation: 22.5 180 0 

## Create GameMaster
- H; create empty, rename Game Master
- P, Assets, Scripts; create MonoBehaviourScript, rename GameMaster
- open GameMaster
<pre style="background-color: #1a1a1a; color: #ffffff; padding:15px; margin:5px">
using UnityEngine;

public class GameMaster : MonoBehaviour
{
}
</pre>
- save, quit, unity
- drag P, Assets, Scripts, GameMaster onto H, GameMaster

# Model Setup

- Generally, you are looking for fbx or obj models.
- The fbx based models are preferred for complex, animated models.
- I will get some from [Kenney](https://kenney.nl/).

## Download and Import model data
- [kenney_animated-characters-protagonists](https://kenney.nl/assets/animated-characters-protagonists)
- Download
- Extract to a folder
- Open the folder
- P, Assets; create Folder, rename \_kenney
- Drag folders Animations, Model and Skins into \_kenney
- also, grab kenney_animated-characters-survivors and kenney_animated-characters-retro
- for these, just copy the Skins folder into \_kenney, Skins
- note: they use the same model and same animations as protagonists

## Create Materials
- unity can't use .png directly; we need to create materials 
- (there is a quicker way to do this by dragging directly onto S; for now lets do it manually)
- P, Assets, \_kenney; create folder Materials
- observe P, Assets, \_kenney, Skins contains:
<pre style="background-color: #1a1a1a; color: #ffffff; padding:15px; margin:5px">
criminalMaleA
cyborgFemaleA
humanFemaleA
humanMaleA
skaterFemaleA
skaterMaleA
survivorFemaleA
survivorMaleB
zombieA
zombieC
zombieFemaleA
zombieMaleA
</pre>
- For each of these we will make a material.
- Example:
- P, Assets, \_kenney, Materials; create Material, rename criminalMaleA
    - P, Assets, \_kenney, Skins
    - drag criminalMaleA into I; the box to the left of Base Map
- repeat this for eleven remaining

## Modify kenney model to be unity friendly
### References from Kenney
- [importing-3d-models](https://kenney.nl/knowledge-base/game-assets-3d/importing-3d-models-into-game-engines)
- [importing-characters-and-animations](https://kenney.nl/knowledge-base/game-assets-3d/importing-characters-and-animations)
### Make model Unity ready
- drag the P, \_kenney, Model, characterMedium model onto H, rename BaseModel
    - Position: 5.25 0 1.5
    - Rotation: 0 0 0
    - Scale   : .5 .5 .5
- P, Assets, \_kenney, Model, characterMedium
    - Rig Tab, Animation Type: Humanoid
    - [Apply]
    - Materials, Extract Materials, save in the \_kenney, Materials
    - observe that skin: skin  (a default gray)
### Make Animations Unity friendly
- observe P, Assets, \_kenney, Animations we have idle, jump, run
- note these are .fbx
- P, Assets, \_kenney, Animations, idle
    - Rig Tab, Animation Type: Humanoid
    - [Apply]
    - "animation tab" delete "Root|0.Targeting Pose" 
    - [Apply]
    - In the animation tab change the following settings:
        - Loop Time [x]  (if animation should loop)
        - Root Transform Rotation
            - Bake Into Pose [x]
            - Based Upon: Original
        - Root Transform Position (Y)
            - Bake Into Pose [x]
        - Root Transform Position (XY)
            - Bake Into Pose [x]
- repeat this for run, jump  (no loop for jump)

## Animation Controller
- P, Assets, `_kenney`, Animations; create Animation-Controller; rename NPC)
- H, CharacterMedium, Controller: NPC
- dclick NPC, should open an Animator tab
- create a new state, rename it Idle, set Motion: Root|Idle
<pre style="background-color: #1a1a1a; color: #ffffff; padding:15px; margin:5px">
[Any State]

[Entry] ---->[Idle]

[Exit]
</pre>
- create a new state, rename it Jump, set Motion: Root|Jump
- create a new state, rename it Run, set Motion: Root|Run

## Experiment/Test Animations
- run, observe model in Idle animation, looped
- rclick Run, set as Layer Default State
- run, observe model running in place
- rclick Jump, set as Layer Default State
- run, observe model locked in jump (not in a loop)
- rclick Jump, make a transition, attach to Idle
- rclick Idle, make a transition, attach to Jump
- run, observe the character changing states
- for now, remove the transitions, set Idle as default
- NOTE: there should be no Position change, and no Scale change, in any test

# Create Prefabs

- there should be thirteen prefabs in total
- use BaseModel as a "parent" and have other models be variants of it
- The skins we have now are:
<pre style="background-color: #1a1a1a; color: #ffffff; padding:15px; margin:5px">
criminalMaleA
cyborgFemaleA
humanFemaleA
humanMaleA
skaterFemaleA
skaterMaleA
survivorFemaleA
survivorMaleB
zombieA
zombieC
zombieFemaleA
zombieMaleA
</pre>

## Create a "base" prefab
- drag H, BaseModel into P, Assets, Prefabs
## Create first NPC
- dupe H, BaseModel, rename CriminalMale
- H, Criminal Male, characterMedium
    - Materials, +, criminalMaleA
    - Materials, -, skin
- drag H, Criminal Male into P, Assets, Prefabs
    - This is a "Prefab Variant" (it will inherit from Character Medium)
- repeat for other 11 skins
- should end up with prefabs in H like so:
<pre style="background-color: #1a1a1a; color: #ffffff; padding:15px; margin:5px">
BaseModel
ZombieMaleA
ZombieFemaleA
ZombieC
ZombieA
SkaterMale
SkaterFemale
CyborgFemale
CriminalMale
HumanFemale
HumanMale
ZombieFemale
ZombieMale
</pre>
- distribute these in S so you can see them

## Test
- drag the Variants onto H, renaming by removing Variant suffix
- move them around so you can see them
- select SkaterMale, set Run as initial state
- run - observe they ALL run.
- there is one NPC controller for everybody
- (this is OK, we will use variables and scripts to customize)

## Adding Behaviour  
- go to Parameters on the Animator tab
    - press [+] and add a bool called: isMoving [ ]
    - press [+] and add a bool called: isJumping [ ]
- right click the Idle and Make Transition. drag arrow to Run
- click on transaction, then drag the Preview pain in H up
   - uncheck Has Exit Time [ ]
   - Conditions, [+], isMoving, true
   - Transition Duration to 0.1
- right click the Run and Make Transition. drag arrow to Idle
- click on transaction, then drag the Preview pain in H up
   - uncheck Has Exit Time [ ]
   - Conditions, [+], isMoving, false
   - Transition Duration to 0.1
- right click the Idle and Make Transition. drag arrow to Jump
- click on transaction, then drag the Preview pain in H up
   - uncheck Has Exit Time [ ]
   - Conditions, [+], isJumping, true
   - Transition Duration to 0.1
- right click the Idle and Make Transition. drag arrow to Jump
- click on transaction, then drag the Preview pain in H up
   - uncheck Has Exit Time [ ]
   - Conditions, [+], isJumping, false
   - Transition Duration to 0.1

## Create an NPCController script
- P, Assets, Scripts; create MonoBehaviourScript, rename NPCController
- open in VS
- add accessor for animator, tweak Start:
<pre style="background-color: #1a1a1a; color: #ffffff; padding:15px; margin:5px">
using UnityEngine;

public class NPCController : MonoBehaviour
{
    public Animator animator;

    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        animator.SetBool("isMoving", true);
    }

    // Update is called once per frame
    void Update()
    {
        
    }
}
</pre>
- save, unity
- drag the P, Assets, Scripts, NPCController onto Skater Male
- drag H, Skater Male onto I, Animator
- run. observe that only the Skater Male runs. Good.
- open NPCController
- modify Start:
<pre style="background-color: #1a1a1a; color: #ffffff; padding:15px; margin:5px">
    void Start()
    {
        switch (initialState)
        {
            case "isMoving":
                animator.SetBool("isMoving", true);
                break;
            case "isJumping":
                animator.SetBool("isJumping", true);
                break;
            default:
                animator.SetBool("isMoving", false);
                animator.SetBool("isJumping", false);
                break;
        }
   }
</pre>
- on Skater Male, set the Initial State to isRunning
- drag the P, Assets, Scripts, NPCController onto Criminal Male
- drag H, Criminal Male onto I, Animator
- on Criminal Male, set the Initial State to isJumping
- run, observe that Skater Male runs, and Criminal Male is locked in a jump
- open NPCController
- add method SetState
<pre style="background-color: #1a1a1a; color: #ffffff; padding:15px; margin:5px">
    public void SetState(String state)
    {
        if (animator == null)
        {
            return;
        }
        switch (state)
        {
            case "isMoving":
                animator.SetBool("isMoving", true);
                break;
            case "isJumping":
                animator.SetBool("isJumping", true);
                break;
            default:
                animator.SetBool("isMoving", false);
                animator.SetBool("isJumping", false);
                break;
        }
    }
</pre>
- modify Start
<pre style="background-color: #1a1a1a; color: #ffffff; padding:15px; margin:5px">
    void Start()
    {
        SetState(initialState);
    }
</pre>
- save, unity, test
- remove the NPC Controller script from Skater Male and Criminal Male
- dclick P, Prefabs, Character Medium.  Add component NPC Controller
- this will add it to all the variants
- drag H, Criminal Male onto I, Animator
- set Initial State: isIdle
- do similar to others.


## Create a package
- We want to use this work in other projects, so lets make a unitypackage.
- P, Assets, Prefabs; select all five prefabs, rclick, export as package, Kenney\_jump\_idle\_run
- I have mine in a common folder called \unity\_projects\Prefab\_Packages

# Conclusions
- Once setup you can quickly import this custom package into any project
- rclick P, Assets; Import Package, Custom Package
