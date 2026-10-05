## Field Notes

### Relationships vs. Styling

- When I began thinking about relationships between elements instead of styling each one separately, I started thinking about spacing as a whole. I thought more about layout and how much space I wanted each item or category to take up. Styling each element on its own makes me think more about specific things like color and font.
- To me it wasn't necessarily a change but more about how each idea relates to a different part of css. Relationships connect to spacing and layout, and styling elements alone connects to things like coloring.

### Flexbox Froggy

- As the levels went on, everything made sense.
    - The levels that made things click were the ones that combined several properties, because you could see which property did what in relation to the others.
- The frogs and lily pads are a cute, simple idea. They allow an easy color connection and make logical sense to connect.
- The immediate adjustment when you finish a line is nice to see.
    - It's similar to p5's responsiveness, so you know right away whether you're on track.
- The game also explains what values each property can take and lets you discover exactly how each value looks when you type the code.
- The simple interface, easy interactions, clear rules and progression, and the story all make it easy to follow.
    - The story gives you a goal to get to, which works like motivation.
    - Everything being simple and easy to understand makes it easier to learn.

### Broken Layouts and Fixes

- The binding holes
    - The holes were a repeating pattern, so they repeated at a set size and the last hole got cut off wherever the page ended.
    - To fix this, I removed repeat-y, which was what repeated the pattern, and replaced it with no-repeat space. This places only whole holes and spreads the leftover room evenly around them.
- The numbers sitting low in their circles
    - The circles were set at 1.3rem tall, but the 1.5px border took some of that space. The text for the numbers was taller than the room left inside the circle, so the numbers weren't centered.
    - To fix this, I used flexbox to center the numbers instead of relying on the line-height.

### [Arrange the World](https://app.notion.com/p/Week-3-3f057dab6fe480f5b808fc3afb9c86af?source=copy_link)

- I set an off-white background color for the paper, then drew the red margin line and the blue sheet lines with gradients, which create the hard edges.
    - For the binding holes, I used a ::before pseudo-element with a radial gradient so they look like holes, and repeated them down the page.
- To align the text with the paper, I made a variable set to the height of one ruled line, and spaced everything in multiples of it so the text lands on a line.
    - Due to the alignment system I used box-shadow in place of borders since a border would add height and offset the alignment of everything below it.
- When I decided to lean fully into the notebook paper background, I had to slightly break my layout and rework it, especially to align the text.
    - I did the design work, like the paper background and the spacing, after I had figured out how I wanted to lay everything out.

### Different Browser Sizes

- Before I added responsive sizing, I saw that at narrower widths the layout stayed the same which forced the text to wrap more and more.
    - This didn't cause problems beyond how it looked. When I made the responsive layouts, I changed the position of the contradictions block and removed or reduced padding so the text had more space.
- At 900px and below, the notebook's side padding shrinks and the notes grid becomes two columns, with the contradictions spanning the whole row.
- At 560px and below, the clues and notes grids become one column.
- I knew going in that the structure of the columns would have to change so the information would display properly, especially at narrower windows. That pushed me toward a more structured look.
    - I was already planning on a log design due to my idea, and knowing that narrower windows would affect any major positioning reinforced it.
    - Narrower windows don't really allow you to offset things, because of visibility and sizing issues.

### Bring Something Back

- I found [cactusdigitale.com](https://cactusdigitale.com/?ref=siteinspire). Its home page is like a grid arranged in the inside of a 3D box that moves with your cursor. You can click into the images to open project pages. Each project page has a dominant image that takes up the whole screen, followed by another grid of photos that you can click to reach other projects.
- The home page made me think of scenes in movies or games where you're in first person and the character is looking around an all-white room. It also reminded me slightly of a museum. This layout especially with the images being more staggered rather than set right next to each other invites users to browse and get lost, which works well for showing a range of creative projects.