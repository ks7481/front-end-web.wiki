## Field Notes

### Midterm Reflection

- My finished website matched my original proposal perfectly.
    - The only real change was using javascript for the logic instead of css which made it easier.
    - I redesigned the chairs and used a different font for the display.
    - I increased the number of notices and the proportion needed to become aware. I also added sound.
- Revisions (not really due to any encounters)
    - I might add sound to the entire experience if I decide to develop the project further.
    - I may also expand it and have the endings connect to something else.
        - Maybe to other pages.
        - Maybe to make the reveal drag out a bit for a longer experience.
    - I will probably space out the index page a little more because of feedback.
        - I need to figure out how it scales on different screen sizes, since even different browsers show the sizing differently.

### First JavaScript Experiment

- Reloading clears all the changes you've made in the console. The changes aren't actually made to the website but rather to your tab's view of the website.
- Changing a css file changes how the page looks when it loads, while changing an element through javascript changes it while the page is running, in response to something.
- The first instruction I wrote that made something happen was the click listener on the button.
    - Before I added the listener, nothing happened because nothing sparked the action.
    - The listener made it so that when an ingredient is clicked, it's added to the addedIngredients array and the message text changes.
- Through experimentation, I found that the order of the recipes matters.
    - The code selects the first match, so I put all the recipes with more ingredients before the recipes with fewer.
    - Smaller changes, like the bubbles and the recipe counter, made the page feel more alive and interesting by giving users another visual cue and something to do and strive toward.

### Project Close-Up

- I started with 3 plain cauldron shapes, 4 ingredients, and only a few potion names. I wanted to make it look better, and I knew the JavaScript would still be simple.
- I added bubbles when an ingredient was selected so there was another visual cue besides the cauldron filling. I also added more ingredients and more recipes for more variation.
    - Adding more recipes made me think of adding a tracker for how many recipes had been discovered, which gamified it a bit more and gave users something to keep them there.
- I didn't like the plain cauldrons, so I designed cauldrons in illustrator. I also made shapes that set how much each cauldron should fill, since I had been using a rectangle and an ellipse and knew that wouldn't work with the more complicated designs.
- Most of the changes I made were design-related, since the JavaScript wasn't very complicated. Additions like more ingredients just added items to arrays that already existed.