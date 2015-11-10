> [Wiki](Home) ▸ [[Standards]] ▸ **Branches**

This page is for the standardization of branches so that no unwanted code gets into the production application. The following set of rules must be followed to ensure the separation of production code.

1. The `master` branch is used **ONLY** for release code.
2. A user should **NEVER** be coding in the `master` or `certification` branchs. All changes should happen in a separate branch.
3. The `certification` branch should only be used for staging beta code.
4. The `master` branch should only allow merges from the `certification` branch by means of Pull Requests.
5. The `certification` branch should allow merges from any branch but `master` by means of Pull Requests.
6. The branch naming for features and/or bugs should be named so that anyone can identify the sort of code being changed. 
7. When a branch has successfully been merged into certification, the branch should be deleted.