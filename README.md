<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Learn Git Fundamentals

**Project Link:** [View Project](https://nextwork.ai/projects/8bf3bcb5-a70d-418a-9c76-251365f69028)

**Author:** Kalpanath

---

## Reviewing the Windows 11 desktop

First, I needed to check my computer's environment before starting to learn Git fundamentals. This ensures my workspace is clear and ready for command-line work.

- Examined the display to ensure my workspace was clear and ready for command-line work.
- Looked at the desktop wallpaper and taskbar to make sure everything was ready for the workspace setup.
- Confirmed no overlapping windows were open on the screen.

![Screenshot from your recording, Dec 26, 3:40 PM](https://nextwork.ai/appreciative_magenta_shy_karearea/uploads/img_1798281878544_14f048b0.jpg)

This left me ready to begin working with the command line.

## Checking the Git version and configuration

Before writing any code or tracking files, I needed to verify that Git was installed and properly configured on my system. This ensures that my commits are correctly attributed to my name and email address.

- Ran git config --global --list to check the configured user name, email, and credential helper.
- Ran git --version in PowerShell to verify the installed Git version.

![Screenshot from your recording, Dec 26, 3:49 PM](https://nextwork.ai/appreciative_magenta_shy_karearea/uploads/img_1798281882519_1560a855.jpg)

By the end, I had confirmed my Git environment was ready for action.

## Initializing the Git learning repository

With Git ready, I needed a dedicated workspace to track my learning progress over time. Initializing a repository creates a hidden database that tracks all file changes.

- Navigated to the Desktop and created a directory named git-learning-log using PowerShell.
- Created and edited learning-log.md in IntelliJ to outline my Git learning goals.
- Initialized an empty Git repository and made the initial commit adding learning-log.md.

![Screenshot from your recording, Dec 26, 3:51 PM](https://nextwork.ai/appreciative_magenta_shy_karearea/uploads/img_1798281889661_d873396c.jpg)

This left me with a new local repository containing my initial learning goals.

## Adding the learning section to the log

As I progressed through my study, I wanted to document my evolving understanding of version control. I updated my markdown file to capture new insights about how Git tracks file changes.

- Edited learning-log.md to add a new section titled What I Learned Today.
- Ran git commit with the message Add What I Learned section to record the update.

![Screenshot from your recording, Dec 26, 3:52 PM](https://nextwork.ai/appreciative_magenta_shy_karearea/uploads/img_1798281893179_c2674388.jpg)

Now the project history reflected my latest notes on file tracking.

## Committing IntelliJ IDE project files

Since I was using IntelliJ IDEA for my project files, I needed to track the editor's configuration files alongside my notes. Staging and committing these files ensures my entire workspace setup is preserved in version control.

![Screenshot from your recording, Dec 26, 3:50 PM](https://nextwork.ai/appreciative_magenta_shy_karearea/uploads/img_1798281885861_45c262a5.jpg)

- Ran git status to check the untracked .idea folder.
- Added all .idea files and committed them with the message Update .idea.

This left my repository with a clean working tree and all IDE files saved.

## Creating and editing the add-resources branch

To practice working with multiple lines of development, I needed to create a separate branch for experimentation. Branches let you try out new ideas or add content without disrupting the main project.

- Ran git checkout -b add-resources to create and switch to a new branch.
- Edited learning-log.md to add notes about how branches work.
- Committed the expanded notes on branches to the new branch.

By the end, I had an active feature branch containing my branch notes.

![Screenshot from your recording, Dec 26, 3:56 PM](https://nextwork.ai/appreciative_magenta_shy_karearea/uploads/img_1798281847629_4d8dab26.jpg)

![Screenshot from your recording, Dec 26, 3:56 PM](https://nextwork.ai/appreciative_magenta_shy_karearea/uploads/img_1798281852625_13644b5f.jpg)

![Screenshot from your recording, Dec 26, 3:57 PM](https://nextwork.ai/appreciative_magenta_shy_karearea/uploads/img_1798281856757_1d016457.jpg)

## Rewriting learning notes on the master branch

After working on the feature branch, I switched back to the master branch to update my main project notes with a time machine analogy. This lets me refine core explanations of how commits work before combining my changes.

- Switched back to the master branch using git checkout master after a failed checkout attempt.
- Edited learning-log.md to replace previous text with notes about Git as a time machine.
- Committed the rewritten notes with a descriptive commit message on master.

![Screenshot from your recording, Dec 26, 4:01 PM](https://nextwork.ai/appreciative_magenta_shy_karearea/uploads/img_1798281896460_e9ad311e.jpg)

This left the master branch updated with my revised time machine analogy.

## Resolving merge conflicts on master

Bringing the feature branch back into the master branch required merging our parallel lines of work. When conflicting edits occur in the same file, Git pauses the merge so you can manually resolve the differences.

- Attempted to merge the add-resources branch into master, resulting in a content conflict in learning-log.md.
- Edited learning-log.md to remove conflict markers and reconcile the text.
- Committed the resolved merge and viewed the commit graph using git log --oneline --graph.

Now the master branch successfully combined both sets of notes without conflicts.

![Screenshot from your recording, Dec 26, 4:00 PM](https://nextwork.ai/appreciative_magenta_shy_karearea/uploads/img_1798281861548_1e8981bf.jpg)

![Screenshot from your recording, Dec 26, 4:00 PM](https://nextwork.ai/appreciative_magenta_shy_karearea/uploads/img_1798281865957_663b6f18.jpg)

## Connecting and pushing to GitHub

Finally, I needed to back up my local repository and share my work on a remote hosting service. Pushing my repository to GitHub makes my project accessible online and links my local branches to remote tracking branches.

- Added the remote repository URL as origin and renamed the default branch to main.
- Ran git push -u origin main to push the main branch and set up remote tracking.
- Pushed the add-resources branch to GitHub and checked branch listings.

By the end, my local Git repository and branches were fully published to GitHub.

![Screenshot from your recording, Dec 26, 4:03 PM](https://nextwork.ai/appreciative_magenta_shy_karearea/uploads/img_1798281870289_560eb365.jpg)

![Screenshot from your recording, Dec 26, 4:03 PM](https://nextwork.ai/appreciative_magenta_shy_karearea/uploads/img_1798281874354_afdbbc69.jpg)

## Cloning and updating the profile README repository

After publishing my learning log, I wanted to set up and customize my GitHub profile repository. Cloning a repository downloads a copy of it to your local machine so you can make edits.

- Cloned the profile repository using git clone in PowerShell.
- Edited README.md in IntelliJ to update my student details, learning goals, and tech stack badges.
- Added README.md, committed the changes with the message Add profile README, and pushed to GitHub.

![Screenshot from your recording, Dec 26, 4:07 PM](https://nextwork.ai/appreciative_magenta_shy_karearea/uploads/img_1798281900611_46906710.jpg)

By the end, my profile README was updated and published online.
