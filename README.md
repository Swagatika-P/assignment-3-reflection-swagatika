# Assignment 3 - Individual Reflection

**Name:** Swagatika Panigrahi  
**Team:** Game Zone (Camilo, Mandira, Mohammed and Swagatika)  
**GitHub username:** Swagatika-P

---

### Git & Workflow

**1. Concepts**

During the final code cleanup, I modified existing files and removed unused files in my working tree. I used `git add .` to stage my changes, followed by `git commit -m` with a meaningful commit message to save a snapshot of my work. The staging area allows me to control which changes are included in a commit.

A branch is a separate line of development that allows me to work on a specific task without affecting `main`, keeping the main version stable throughout development.

A `tag` is like giving a label to a particular version of the project so that we can easily find or access it later whenever needed. For example, we could tag the completed version of our Game Zone project as v1.0 (version 1). Even if we continue developing the project, the tag still points to that completed version, unlike a branch that moves forward with new commits. A tag can also be used to mark an important milestone during development, for example, marking a specific commit before starting a testing phase.

**2. Workflow**

I started by creating a meaningful ticket for each task with a clear description. I created a branch linked to the issue on GitHub and checked it out locally. After implementing, testing in the browser and committing my changes, I pushed them to GitHub and created a PR with a description, requesting reviews from my teammates. Whenever I received feedback, I made the necessary changes and pushed them again. I also resolved conflicts when needed.

We avoided committing directly to `main` because changes could be tested, reviewed and improved before merging without affecting the stable version of the website.

After merging, I deployed my personal fork of the project using GitHub Pages from the main branch.

**My PR:** [Platformer page #81](https://github.com/juancamilojimenezviby9-sudo/GitGroupProject.3/pull/81)

**PRs I reviewed:** [PR #82](https://github.com/juancamilojimenezviby9-sudo/GitGroupProject.3/pull/82), [PR #86](https://github.com/juancamilojimenezviby9-sudo/GitGroupProject.3/pull/86), [PR #52](https://github.com/juancamilojimenezviby9-sudo/GitGroupProject.3/pull/52)

**3. Merge Conflict**

I faced merge conflicts twice during the project, one while organising the project structure and another while developing the Platformer page.

The second conflict occurred when I merged `main` into my feature branch because both branches had modified `index.html`. The conflict markers showed my current changes (HEAD) and the incoming changes. I kept the necessary JavaScript imports from `main` but removed the duplicate `global.css` import because it was already imported through `main.css`. This helped preserve my teammates' changes while avoiding redundant imports.

[Conflict 1 – Project structure](https://github.com/juancamilojimenezviby9-sudo/GitGroupProject.3/commit/be406db0d4f3ab6654b5a2385db6f9d73ff8b944)

[Conflict 2 – Platformer page](https://github.com/juancamilojimenezviby9-sudo/GitGroupProject.3/commit/1cf642988fa9b7432b49419d21a926aace7bf58c)

After fixing the conflicting code and before marking the conflict as resolved, I always tested the website locally using Live Server and checked the navigation, styling and game functionality to make sure everything still worked.

**4. CI/CD**

CI (Continuous Integration) automatically checks code changes to detect errors, while CD (Continuous Delivery/Deployment) helps automate the release process. When changes are merged into `main`, GitHub Pages can automatically deploy the updated website. Since we faced linking problems while working on different pages, I would add an automatic check for broken links whenever a PR is created or updated to detect these issues before merging.

### JavaScript: Datatypes & Conditional Logic

**5. Datatypes**

While developing the Platformer page, whose logic was later reused across the genre pages, I worked with strings (`game.title`), numbers (`game.year`), booleans (`game.isMultiplayer`), arrays (`game.highscores`), objects (`game`) and null values (`game.sequel`).

For example, I used `game.isMultiplayer ? "Yes" : "No"` to display a boolean value as readable text for the user.

**6. Conditionals**

I used `game.isMultiplayer ? "Yes" : "No"` because a ternary is simpler than writing an `if/else` for two possible values. We also used `if/else` on the Home and About Us pages where multiple actions were needed.

I used `===` in `game.genre === currentGenre` to compare both value and datatype when filtering games. For sequel information, a non-empty string is truthy, while `null` is falsy, so we display N/A when there is no sequel.

I also used `genreDescriptions[currentGenre]` to display welcome descriptions dynamically instead of writing multiple `if/else` conditions, making the code easier to maintain.
