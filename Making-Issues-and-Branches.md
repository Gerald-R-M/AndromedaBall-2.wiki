# Create an issue on github
* Give it an appropriate title
   * Label
   * Add it to the Andromeda Ball Steam Release Project
      * Edit its status in the project (which will likely be To-Do)
   * Add it to the appropriate Milestone
      * Likely the milestone corresponding to the current week
      * However if you're implementing a bigger feature/asset feel free to take the additional week
   * Outline what you will be fixing/changing in your branch as a checklist
      * Even if its only one or two things
      * This way as you work on things you can check things off the checklist so you know what you've done/what you need to do

## Creating a branch
   * Name it with the issue ID and then a title appropriate to whatever you’re working on
      * Exact same formatting as Whispering Abyss
   * Branch off of Main
      * If we feel we need any additional branches for different stages of development we may make them and change this guideline
# Making Pull Requests
* As soon as you commit and push ANY changes create a draft PR
* Details that should be filled out in your pull request
   * Title
      * Title that matches your branch minus the issue id
   * Description
      * Describe what youve changed and how to test your changes as well as how the new implementations are intended to function. 
      * Also at the bottom use the “closing keyword” to close out the issue associated with your PR
         * These details should include:
            * What scene you can find the new implementations in
            * How to perform any actions required to test these changes that aren’t immediately obvious

### Pull Request Examples
For example for my one-way walls I would write something like this:

`Enter the assets folder and open the “WallTest” scene and hit the ball towards the wall. The ball should fly through the player’s side of the wall. This is the only wall that the ball should fly through. The ball should bounce off all other walls including the opposite side of the wall the ball travels through. Closes #69`

If your PR is to fix a bug outline what was wrong before and how it now functions
Again let’s say that my one-way walls were solid on the side they were meant to be passed through and I made a branch to fix it. My PR description would look something like the following

`Enter the assets folder and open the “WallTest” scene and hit the ball towards the wall. Previously when hitting the ball against the wall in the middle of the room the ball would bounce off the side facing the player. Now the ball should pass through this side of the wall and bounce off every other wall and the other side of the wall in the middle of the room. Closes #420`

## Merging Pull Requests
_**Everyone will fix their own merge conflicts**_
   * I (and I’m sure any others on the team with the technical know-how to do so) don’t mind offering help 
   * but speaking for myself I will not resolve every single merge conflict we end up having
      * Mainly because I'm not the saintly GitHub person that Erick is who is willing to stay up until 4 am fixing merge conflicts
   * Trust me its not as scary as it sounds the process is really simple 
   * and if anything gets “messed up” the whole point of github is that we can revert it
   * Like I said above (especially early on) I will help look at these with anyone who needs help 
      * However, later on in development I would expect we’re all mostly able to resolve our own conflicts 
      * Others are also welcome to offer up their help if they would like

## Requesting Reviewers
* All merges will require **_at least_** two reviewers that should be pinged in discord upon request on GitHub
   * One will be me
      * I kinda just want to be involved with every single one
   * The other will be any member of the team whose aspect of the game is part of the work you did
      * So if your working with 
         * Audio (Primarily adding/tweaking audio in the game)
            * Request Dylan and myself
         * UI (Implementing UI elements)
            * Request Matt and myself
         * Engineering (Scripting new mechanics/characters)
            * Request Jackson and myself
         * Art (Adding new art assets to the game)
            * Request Nate, Jackson, and myself
         * Narrative (Anything that details narrative aspects of the game)
            * Request Nate and Myself
* After a PR receives two approved reviews from myself and the additional requested member of the team anyone may click the approve button
   * This will likely end up being the second reviewer as they will be the last line before a branch makes it into the main branch
* Therefore it’s important that anyone who is a reviewer double-checks that they aren’t the last reviewer before leaving the pull request page
