### Premises:

#### #1: Productive developers are comfortable using GutHub (and/or GitLab, etc).

- **Issues**, **branches**, and **merges** are the heart of their workflow.
  - Issues... 
    - are commonly used to report and track bug fixes.
    - can also  be used to specify and track new features 
      - Simply put, every new feature can start out as a "bug" 
        ...because it's not yet implemented.
  - Branches...
    - allow developers to change code and experiment without affecting the "working copy" of the software source code on the "master" branch:
    - Examples:
      - A branch for a new feature can be labelled:  `feature-ABC-123` or (even simpler) `issue-123`
      - A branch for a bugfix could be labelled:  `bugfix-XYZ-456` or (even simpler) `issue-456`
  - Merges...
    - bring the new feature or bugfix back into the body of code used for production software.
      - are often initiated by separate teams (working on distinct bugfixes or new features) with a "pull request"
      - are a vital part of the open source software development process

- All truly significant open source projects use this git-based process.
- We should too --  if we want to leverage the power of open source teams.

#### #2: Teammates on the "design/product/business side" typically use completely different tools.

- Most have not used GitHub.  To spin up, you can [watch this perky 4 minute overview...](https://www.youtube.com/watch?v=s8DCpG1PeaU&feature=youtu.be)
- Recommendation: take 20 minutes to complete [this exercise](https://guides.github.com/activities/hello-world/) and become an exceptional manager.
- Typical tools & workflows work top-down to mandate a project management process upon development teams.
  - Product "roadmaps" are typically created in a high-level project management tool, and then delivered to front-line development teams, who have a mandate to use the tools provided.
  -  Using an extra layer of tools & processes inflicts a heavy load on developers.
     - More info:  [mental context switching is very expensive](https://medium.com/@ZenHub/how-to-use-github-for-agile-project-management-2c5b0ec1dad6)


