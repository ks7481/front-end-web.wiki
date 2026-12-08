## Reflection Prompts

- The portfolio doesn't remember its visitors, and that is intentional.
    - From prior work, I know remembering a visitor matters most for game-based experiences, because users expect their progress to carry over.
    - On other kinds of sites, remembering a visitor can be a fun extra, but only when users wouldn't necessarily expect it.
- I preserved the content and each project's design.
    - All content lives in `projects.json`, so updating a project, playground pin or contact detail happens in one place.
    - Each project's identity is stored as a `data-theme` that the template swaps in. This keeps the desk frame consistent while the look changes.
- I chose not to preserve anything from the visitor.
    - Because the project is front end only, I used a letter-style page with links instead of the contact form often seen on portfolios. The site doesn't receive or ask for anything from the visitor.
    - Things from the visitor's environment, like system preferences, are still respected and planned for in the code.
    - Since nothing is remembered, every visit is a fresh sit-down at the desk, which suits the portfolio as it is now.
        - If I expand the site with interactive pieces, I may add some persistence.
        - Those features would belong to the exploration layer, aimed at visitors who are there to look around rather than recruiters who are there for the work.
- The window, theme and game states should all stay temporary.
    - The laptop's window state resets each visit and each time someone clicks into the laptop.
    - Project themes exist only on their own pages, so they don't leak onto the desk.
    - The game state for The Race depends on whether the visitor is actively playing, and progress isn't carried over.
- I knew going in that a visual design would mean extra accessibility work.
    - Every clickable object is a real link. On smaller screens the desk is replaced by stacked cards.
    - The whole site can be navigated by Tab, and focus rings show which link is selected.
    - I tested at different zoom levels. The main changes are that the navigation bar grows and the desk zooms in slightly. Past 200% zoom, the site switches to the stacked view.
- Next steps:
    - Add a favicon and video captions where necessary.
    - Maybe add a way to open the game in its own page on phones if the sizing if too off.
    - Build the full entrance, and possibly add the deeper hidden pieces for visitors to explore.

## Process

- I started with an older, fuller portfolio idea for the desk. The biggest change was reducing the scope and simplifying the design.
- The desk went through about four major rebuilds.
    - The first was a basic layout for the placement and sizing of the items.
    - The second changed how the items looked, such as switching to a spiral notebook.
        - This took the most work. I had to match the rings to the perspective, and the desk's perspective isn't entirely realistic because I didn't have time to draw it out before building it as an SVG.
        - I also adjusted the sketchbook so the rings read as going through it instead of hovering on top.
    - The third made the perspective more realistic.
    - The fourth made the items themselves look realistic.
        - The ID card was the biggest part. The rough versions didn't fit the perspective, and I wanted a lanyard.
        - I photographed my own ID as a reference and traced it into vector in Illustrator. In an SVG editor, I then fixed the shadow, coloring and photo box.
- Responsive and mobile work took two passes.
    - First, I built the card stack from my wireframes.
    - Second, I found that on small screens the game and videos landed below the title and description. I hard-coded the order so they appear first.
- Most of the work went into the desk SVG, since the code wasn't very complicated.
    - Aiming for realism without a full sketch, as I'd normally have, made it difficult.
    - Most of the major changes moved from simple shapes to complex effects. I saved those for last because the project would work without them and they were purely aesthetic.

## [Final Site](https://ks7481.github.io/portfolio/)