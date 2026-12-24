# GitHub and GitHub Desktop cheat sheet

**CBA RoboKings 6753**

Use GitHub Desktop for steps 1–4. Switch to GitHub in your browser for steps 5–6.

## 1. Update your local copy of main

1. Open the team repository in GitHub Desktop.
2. Open **Current branch** and select `main`.
3. Click **Fetch origin** to check for updates.
4. If **Pull origin** appears, click it to download the latest changes.

## 2. Start a new branch

Open **Current branch** and click **New branch**.

Name your branch using `type/name`. Choose a name that tells teammates what you're working on.

| Task | Branch name |
| --- | --- |
| Add a shooting elevator | `feature/shooting-elevator` |
| Document the intake arm | `documentation/intake-arm-subsystem` |
| Fix drivetrain speed | `fixes/drivetrain-speed` |

Click **Create branch**. Before editing code, check that **Current branch** shows your new branch.

## 3. Commit changes with a message

1. Save your files in WPILib VS Code.
2. In GitHub Desktop, open **Changes**. Review the highlighted lines and select only the files you want to include.
3. In **Summary (required)**, briefly describe what changed.
4. Use **Description** if you need to explain why you made the change or how you tested it.
5. Check the branch name on the **Commit** button, then click it.

**Example summary**  
Correct the front-left encoder offset after replacing the swerve module

## 4. Push your commits to GitHub

**First time sharing this branch?** Click **Publish branch**.

**Already published the branch?** Click **Push origin**.

A commit saves a snapshot on your laptop. A push shares it on GitHub. You can push several commits at once and keep each commit's message.

## 5. Open a pull request

1. Open the team repository on GitHub in your browser.
2. Select **Pull requests**, then **New pull request**.

3. Set **base** to `main` and **compare** to your branch, such as `fixes/drivetrain-speed`.
4. Check the changes and click **Create pull request**.

5. Enter a title and describe what changed, why, and how you tested it.
6. Click **Create pull request** at the bottom of the form. Share the link with your reviewer.

## 6. Review the pull request before merging

**Reviewer:** Open the pull request and select **Files changed**. Check the edits and test results with a coach. Click **Review changes**.

- **If the changes are ready**, choose **Approve** and submit the review.
- **If the code needs work**, explain what needs fixing in the comment box, choose **Request changes**, and submit the review. Leave the pull request open.

**Author:** If the reviewer requests changes, edit the same branch. Commit and push your fixes. The existing pull request updates automatically. Ask the reviewer to check again.

**Once the coach approves**, the designated teammate can click **Merge pull request** and confirm the merge.

After the merge, repeat step 1 to update your local copy of `main`.
