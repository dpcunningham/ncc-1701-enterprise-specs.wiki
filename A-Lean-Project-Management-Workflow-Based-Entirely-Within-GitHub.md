###  The Question:

*Can we use the natural workflow entirely within the GitHub ecosystem for agile project management?*

- without drowning the front-line developers in a sea of issues?... 
- ...that are a natural expression of normally occurring multiple conflicting priorities?

### Premises & Argument:

#### #1: Productive developers are comfortable using GutHub (and/or GitLab, etc).

- _Issues_, _branches_, and _merges_ are the heart of their workflow.
  - **Issues...** 
    - are commonly used to report and track **bug fixes**;
    - can also  be used to specify and track **new features**; 
      - Simply put: _Every new feature can start out as a "bug" -- because it's not yet implemented._
  - **Branches...**
    - allow developers to change code and experiment without affecting the "working copy" of the software source code on the "master" branch:
    - Examples:
      - A branch for a new feature can be labelled:  `feature-ABC-123` or (even simpler) `issue-123`
      - A branch for a bugfix could be labelled:  `bugfix-XYZ-456` or (even simpler) `issue-456`
  - **Merges...**
    - bring the new feature or bugfix back into the body of code used for production software.
      - are often initiated by separate teams (working on distinct bugfixes or new features) with a "pull request"
      - are a vital part of the open source software development process

- All truly significant open source projects use this git-based process.
- We should too --  if we want to leverage the power of open source teams.

#### #2: Teammates on the "design/product/business side" typically use completely different tools.

- Most have not used GitHub.  To spin up, you can [watch this perky 4 minute overview...](https://www.youtube.com/watch?v=s8DCpG1PeaU&feature=youtu.be)
- Recommendation: take 20 minutes to complete [this exercise](https://guides.github.com/activities/hello-world/) and become an exceptional manager.
- Typical tools & workflows work "top-down" to mandate a project management process upon development teams.
  - Product "roadmaps" are typically created in a high-level project management tool, and then delivered to front-line development teams, who are tasked to report results using the tools provided.
  -  Using any extra layer of tools & processes inflicts a heavy load on developers.
     - More info:  [mental context switching is very expensive](https://medium.com/@ZenHub/how-to-use-github-for-agile-project-management-2c5b0ec1dad6)

#### #3: What if we were to flip this process on its head?

- Can teammates on the "design/product/business side" track their priorities in the GitHub ecosystem?
  - I argue "yes", via the simple training techniques in section #2 above, and the resources listed in the [`README.md`](https://github.com/dpcunningham/ncc-1701-enterprise-specs) file on the main project page.
  - These techniques are no more complex than any other (PITA) project management tool.
- This provides the powerful primary benefit of not distracting the development team(s).
- This also yields a powerful methodology to harness the (potentially chaotic) power of open source project development to a coordinated set of business priorities.  

#### #4: What about using a fancy (external) project management tool that _integrates_ with GitHub?
  - Leading contenders: Trello & Zenhub:  
    - Both fine products & worthy of consideration...
    - From a business point-of-view, these products were very useful when GitHub was still an independent open-source startup offering a product with without sophisticated project managment features.
    - Unfortunately, they will now both become "features" within the Microsoft owned GitHub ecosystem.
      - Aphorism: A "feature" is not a "product", and a "product" is not a "company".
      - Microsoft will continue to add features & expand the GitHub ecosystem for enterprise-level objectives.
      - There is simply no sustainable business payoff for Trello and Zenhub in this arena
  - Alternative product offering: GitLab:
    - worthy of consideration...
    - claims to offer a complete DevOps experience;
    - community feedback (circa 2017-2019) is generally very [favorable](https://www.quora.com/What-are-the-differences-between-GitHub-GitLab), but also yields [caveats](https://www.quora.com/What-are-the-differences-between-GitHub-GitLab/answer/Tobias-G%C3%BCnther-2) w.r.t. performance, bugs, etc.
    - could be a future migration path.

