Before you start a task, remember to follow the procedure below:
1. Assign the ZenHub ticket to yourself, and ensure it is in the `In Progress` tab.
2. Create a new branch of the most updated version of main to ensure no conflicts or changes. This means:
    1. Switch to the main branch `git checkout main`
    2. Pull the most recent updates from remote `git pull origin main`
    3. Branch from main (ensure that you aren't branching from any other branch) `git checkout -b feature-<feature name>`