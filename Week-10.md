## Field Notes

### In Class

- Most people saw the sliders and ignored everything else.
    - People ignored the text descriptions.
    - People who read them got the idea.
- Once I drew attention to the text, or people got a pot wrong and looked at it, they started playing but struggled with some of the values.

### Reflection Prompts

- When your website depends on information you didn’t create it almost becomes easier to display it.
    - Depending on what API is used and the information it gives, some of them have given ways to display them.
    - Because I picked a library catalog, it came naturally to display the information as a library, the same way picking a weather API would give the thought to actually display the weather.
    - On the other hand, it does give some limitations, because if you display the information in a way that doesn’t necessarily go with the information, it can be confusing and conflicting to users.
- Something that was a bit harder was picking the design for the books.
    - I planned to make the spine thickness based on the page count to make it a little realistic, but some books didn’t have a count and some books had various versions with different labeled counts.
    - For books without a page count, I made the spines striped.
    - I fixed the issue of different versions having different page counts by using the median, which is what Open Library provided.
    - Another thing was picking the colors of the books. I settled on a set few colors and had the title determine which color was selected, which reduced the work I would have to do for a more detailed color system.
- When there is no information for the query, mine says no books matched and gives suggestions for different searches to get results.
    - There is also a “Looking through the stacks” message for loading, and a “Couldn’t reach Open Library” message for when there is no connection, the request is blocked, or Open Library gave an error.
- The main thing I chose to leave out was other categories of sorting and searching for books, such as language.
    - I also added a limit to how many books would show, since I knew such general searches would provide too many books to display all at once.
- Since I am only displaying up to the first 20 results, it can seem like those are all the books that fit the criteria, especially as the shelf fills up at about 20 books depending on their width.
- Assumptions that may be built into the source include that Open Library is built by contributors, so all the information is only as accurate and consistent as the people who entered it.
    - Popular books are better documented than more obscure ones, and the catalog favors books in English.

### [HW Link](https://ks7481.github.io/front-end-web/week10/)