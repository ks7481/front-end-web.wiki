## Field Notes

### Reflection Prompts

- What changes when content becomes something JavaScript can organize and display is that the website is no longer static.
    - With only HTML and CSS, the content is typed directly into the page, so any change means editing the file by hand. CSS can react to things like hover and focus, but it can't change what content exists or remember what the user does.
    - With JavaScript, the content can live in data and the page is built from it. The page can change while the visitor uses it, like flipping a card or stamping a suspect, without reloading.
    - JavaScript lets me separate the data from the design. I can rewrite a suspect's statement without touching the layout, or restyle the cards without touching the content.
- An object is an unordered collection of named keys, and an array is an ordered list of items which are identified by a numerical index.
    - Objects are used to describe a single thing with various properties. The keys (names given to the properties) are used to access the data instead of numbers.
    - Arrays are used to store an ordered list of items which each have a numbered position.
- I decided what my visitor could do by starting from my past projects and from familiar detective games, and then simplifying them.
    - I narrowed it to three actions: investigate, keep track, and accuse. I didn't want to build full functionality where the user goes through various rooms and locations finding clues, so I focused on the ending of picking who did it based on the clues.
    - To add difficulty with the limited actions, I set limits like only being able to open 6 suspect files and a 3 minute timer.
- There are a few interactions I think I may add if I expand the project.
    - I may expand this project to have multiple cases, so it becomes a fuller game. I would also add local storage so progress can be saved.
    - I also might add a hint button that would cost the user time and a notebook where users could type notes, especially for more difficult cases.