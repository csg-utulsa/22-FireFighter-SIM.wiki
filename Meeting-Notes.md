# 09/19/22 Meeting

Questions: 
* What is our dedicated space going to be for this project? If we have a really large area to do the test then we wouldn't need to use a treadmill which poses its own challenges as far as crawling or dragging goes. With the dragging, if you're inexperienced with the feeling of the treadmill we're concerned it would feel as if you're constantly slipping or feeling like you're falling backwards, plus if you're not actively dragging a body across the ground or over your shoulder then it won't give the full sensation and pullback of really dragging someone.
* Also, if we have a dedicated room, we can set up cable management in the ceiling to keep the cord from tanging up the user, OR we use an oculus, that also has hand tracking which might integrate the user more in the world than needing to hold two controllers.
* What shoe size(s) would we be getting for the treadmill? Will we get a variety of sizes to fit a wider range of people? Should we try and find a mill that doesn't require specific shoes.
* What is the weight limit for that mill? If someone is already close to the limit, and then tries to lift a heavy dummy over their head, will it end up breaking the machine?
* Are there other budget-friendly treadmills that support crawling for a maze search? If not, I think it's possible to do a maze where you have to just crouch for better visibility.

Viable Obstacles:
* hose roll carry = carry two hose rolls weighing 50lbs each down to cone and back (an additional 100lbs to the mill, if used)
* hose carry = 45 lb hose over shoulder down to cones and back (less taxing than previous task)
* fan carry = carrying 35 lb fan down to cone and back
* low visibility environments (Maze) and having to locate a person
* attic crawl = simulates crawling on rafter
Maybe Category: 
* limited space drill = firefighters must crawl through very tight openings and manipulate themselves and their gear through
* entanglement drill = firefighters must crawl through entanglement prop (most viable in a large room environment and not a treadmill environment, unless the task is just to become untangled quickly)

* We could have them walk up 6 flights of stairs BEFORE we put them into VR, which is good to tire them out pre-course

Brief Treadmill Research:
* Crouched walking is viable on the treadmill for staying low to the ground with low visibility courses
* Jumping is viable for the treadmill, going up stairs with a jump instead of the stepper machine?


# 09/21/22 Meeting

Role Allocations:
* Kami & Ryan - Work on floor plans and prefabs for maze generation
* Sam - Work on hand tracking project
* Betzy - Work on volumetric fire and smoke
* Josh and Aidan - Work on maze generation, and VR Physics

# 10/03/22 Meeting

What is finished:
* second and third floors of the demo area
* hand tracking in sample project
* props being created

What is in process:
* maze generation -- Needs models to generate, player cannot move/navigate
* Hand tracking to OUR demo
* First floor of demo area and some event planning
* UI for player -- Something to tell them what task/event they're trying to complete
* More props needed
* Create a premade maze as a failsafe

What tasks we want to implement before end of sprint:
* 3 simple tasks for our first demo
* 3D Sound based tasks, like search and rescue
* Pole breaching task
* Limited space task/attic crawl task

# 10/19/22 Sprint Review

MVP For Sprint 2

## What is the objective for the Tower Scene?

* What Drills should/could be implemented?
  * Forcible entry through a door
    * Would need the remote and the force of the remote
    * Door shatters as force is reached
  * Use physics and inverse kinematics on a hose to do a hose pull task and keep it untangled
  * Search and rescue
    * For drill tower we should change the smoke density the higher up you travel
    * Model for a downed Firefighter
    * Include a timer, how long does it take someone in a smoking building to asphyxiate? Did you save them?
    * 3D audio needed
    * Randomized spawn location for both player and victim on load in
    * Video game scale, things should be 1.5 times larger in game than real life
    * Better outside environment, make it look like Tulsa? Recreate the Tulsa fire tower?
    * GET A FLOOR PLAN OF THIS DRILL TOWER
    * Ambient audio needs to be added, roaring of fire, building shifting, radio noise etc.


## What is the objective for Sprint 2?

* Create a product video, showing parts of the project.
  * Show off the work that we've done SO FAR, the building, VR interactions, fire progress, smoke progress, scene progress


What are some other things to think of?
* VR Haptic glove creating and coding
* Play it safe and JUST do a search and rescue?
* Even if something doesn't feel like the real world, there will always be limitations to VR, the experience and visuals would be enough to introduce the scene to new users and non-firefighters
* How does fire move? How do different burning materials change the smoke color?
* Temperature control in a VR haptic vest?
* Save Goldie instead of save firefighter?

## Meeting 11/28/22

### About Friday presentation
Some feedback about visibility, adding a vignette on the screen to lower some visibility.
Figure out volumetric fog for the building so that you can see outside, but low vis inside the building. Better than the prefab fog in Unity.

Issues with some colliders, only some walls were having issues, every other surface was fine. Check all wall prefabs for colliders in Unity.
Axe was working at some point. Keep making changes in playmode and then they disappear when ending mode
Firefighter could be laying down instead of T posing
Change fire spawning, add more fire prefabs

## Survey Questions for Playtesters
* How immersed did you feel in the environment, how fluid was the movement and controls in the game?
* Was the game level an accurate size? Did you feel it was too large or too small? How engaging was the environment and level design?
* Overall quality of the graphics and assets?

## Debrief
Poster is a good idea. Get some screengrabs from the game and add other clip art visuals. Have the QR code for the github on the poster.

Poster can be a mix of visuals and explanation.
highlight the goal of the project, and important features on the poster.
Showcase that we were in collaboration with the firefighter team in Tulsa.
20in x 30in