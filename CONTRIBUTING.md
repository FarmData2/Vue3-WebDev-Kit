# Contributing to Vue3-WebDev-Kit

When working on tutorials and extensions in the Vue3-WebDev-Kit you will be working in a style that is typical of a contributor to an open source project. Each tutorial and each extension in the kit is given by a ticket in the issue tracker. You will solve the issue described in the ticket. These issues will have you build some artifacts as you follow along with tutorials and then extending them. You will submit your work by making a pull request for your changes.

## Contribution Workflow

The contribution workflow consists of the steps given below. Click the "&#9654;" for details about specific Git commands and GitHub features used in the step.

1. <a id="log-into-github"></a>
   <details>
   <summary><b>Log Into GitHub</b></summary>
   <dl><dd>
   &nbsp;

   **1)** Visit the [GitHub login page](https://github.com/login).
   - If you are not logged in you will be presented with a login screen. If you are already logged in you will be taken to your personal GitHub page.

   <br>
   </details>
   </dd></dl>

2. <a id="start-your-vue3-webdev-kit-codespace"></a>
   <details>
   <summary><b>Start your Vue3-WebDev-Kit Codespace</b></summary>
   &nbsp;
   <dl><dd>

   **1)** Visit your [Codespaces page](https://github.com/codespaces).

   **2)** Click the name of your Vue3-WebDev-Kit Codespace to open it.

   **3)** Wait for the following message will appear in the terminal in the Codespace:</p>

   ```text
   *****************************************
   The Vue3 WebDev Kit is now ready for use.
   *****************************************
   ```

   **4)** No really... wait for that message. Then continue. Starting work before that message appears may cause issues.
   <br>
   </details>
   </dd></dl>

3. <a id="synchronize-with-the-upstream-repository"></a>
   <details>
   <summary><b>Synchronize with the Upstream Repository</b></summary>
   &nbsp;
   <dl><dd>

   **1)** `git switch main`
   - Makes the `main` branch the active branch.

   **2)** `git pull --ff-only upstream main`
   - Fetches and merges the changes from the `main` branch in the `upstream` repository into the `main` branch in your local repository.

   **3)** `git push origin main`
   - Copies the updated `main` branch into the `origin` repository in your GitHub space.

   <br>
   </details>
   </dd></dl>

4. <a id="fetch-the-start-branch-for-the-assignment"></a>
   <details>
   <summary><b>Fetch the Start Branch for the Assignment</b></summary>
   &nbsp;
   <dl><dd>

   In the command below `start-branch` is a placeholder and must be replaced with the name of the start branch given in the assignment.

   **1)** `git fetch upstream start-branch`
   - Copies the start branch from the `upstream` repository to your local repository.

   <br>
   </details>
   </dd></dl>

5. <a id="create-and-switch-to-a-feature-branch"></a>
   <details>
   <summary><b>Create and Switch to a Feature Branch</b></summary>
   &nbsp;
   <dl><dd>

   In the commands below `start-branch` and `my-feature-branch` are placeholders. `start-branch` must be replaced with the name of the start branch given in the assignment. `my-feature-branch` must be replaced with a name that is descriptive of the assignment.

   **1)** `git checkout upstream/start-branch`
   - Switches to the start branch, making it the active branch.

   **2)** `git status`
   - Confirms that the start branch is now the active branch.

   **3)** `git branch my-feature-branch`
   - Creates a new feature branch.
   - You will be asked to confirm that the branch is for the assignment you intend to work on. Enter `y` to confirm.
   - If you see the message "No valid assignment metadata was found for the current branch." then start branch for the assignment is not active. Enter `N` to cancel and try again.

   **4)** `git switch my-feature-branch`
   - Makes the new feature branch the active branch.

   **5)** `git status`
   - Confirms that the new feature branch is now the active branch.

   <br>
   </details>
   </dd></dl>

6. <a id="make-a-change"></a>
   <details>
   <summary><b>Make a Change</b></summary>
   <dl><dd>
   &nbsp;

   **1)** Use the "Explorer" pane to find and open the file you want to edit.

   **2)** Edit the file to make your changes.

   **3)** Notice that a bullet (&#8226;) appears in the file's editor tab when you make a change. This bullet indicates that the file has been changed but not saved.

   **4)** Save the file. Notice that the bullet (&#8226;) has been removed, indicating that the file has been saved.

   **5)** Notice that an `M` now appears next to the file's name in the "Explorer" pane. This `M` indicates that the file has been saved but not committed. You'll commit the file in a later step.

   </details>

7. <a id="test-your-change"></a>
   <details>
   <summary><b>Test your Change</b></summary>
   <dl><dd>
   &nbsp;

   How you test your changes will depend on the assignment you are working on. Choose the appropriate section below for specific instructions on how to test your changes.

   <details>
   <summary><b>Viewing a Web Page</b> (Assignments A - C)</summary>
   <dl><dd>
   &nbsp;

   **1)** Click "PORTS" tab in in the bottom center of the Visual Studio Code window, just below the editor where you modify the code.

   ![The "PORTS" tab is just below the editor window.](./docs/images/ports-tab.png)

   **2)** Find the row for the "Port" `http (8000)`, which represents the web server that hosts the web pages that you are working on in the Vue3-WebDev-Kit.

   **3)** Point at the link in the second column titled "Forwarded Address".

   **4)** Click on the small _globe icon_ that appears.

   ![The globe icon used to open the page in the browser.](./docs/images/open-http-in-browser.png)

   **5)** Use the links in the "Directory listing for /" tab that opened in your browser to navigate to the page that you have changed.

   **6)** When you make changes to a page's source, use the reload button in the browser to update the page in the browser.

   </dd></dl>
   </details>

   <details>
   <summary><b>Running a Vue App in the Vite Development Server</b> (Assignments D - G)</summary>
   <dl><dd>
   &nbsp;

   **1)** `npm run dev`
   - Starts the Vite Development Server.

   **2)** You will see some output in the Terminal indicating that Vite is running.

   **3)** Open the "Ports" tab.

   **4)** Point a the "Forwarded Address" URL for the "Vite (5173)" port.

   **5)** Click on the small _globe icon_ that appears.

   **6)** It can be helpful to drag the browser tab containing the Vite development server to a separate browser window so that you can see both your Codespace and the server.

   </dd></dl>
   </details>

   <details>
   <summary><b>Running Automated Tests in Cypress</b> (Assignments E - G)</summary>
   <dl><dd>
   &nbsp;

   **1)** Ensure that you are in the `web-projects/flashword-vite` directory.

   **2)** `npx cypress open`
   - Opens the Cypress test runner in your Codespace.

   **3)** Confirm that Cypress has run. When Cypress is running it will appear that nothing has happened and that the terminal has frozen. This is because Cypress is running on a machine somewhere in GitHub's cloud. In the next steps we'll open a window that will allow us to see Cypress running on that machine.

   If you see a message indicating "Need to install the following packages:" you are not in the `web-projects/flashword-vite directory`. Use CTRL+C to cancel and try again.

   **4)** Open the "Ports" tab.

   **5)** Point a the "Forwarded Address" URL for the "noVNC (6901)" port.

   **6)** Click on the small _globe icon_ that appears.

   **7)** Click the noVNC "Connect" button in the "fluxbox - noVNC" browser tab that opens.

   **8)** The Cypress window will open in the "fluxbox - noVNC" browser tab.

   **9)** It can be helpful to drag the "fluxbox - noVNC" browser tab to a separate browser window so that you can see both your Codespace and Cypress.

   </dd></dl>
   </details>

   <br>
   </details>
   </dd></dl>

8. <a id="stage-and-commit-the-change"></a>
   <details>
   <summary><b>Stage and Commit the Change</b></summary>

   **1)** `git status`
   - Confirms that your feature branch is active and that Git sees the changes that you have made.

   **2)** `git stage .` or `git stage <file-path>`
   - Stages all file (`.`) or specific files (`<file-path>`) for the next commit.

   **3)** `git status`
   - Confirms that the changed files that you want to commit are now staged.

   **4)** `git commit -m "a message describing the changes in this commit"`
   - Commits the changes to your feature branch with the specified commit message.

   </details>

9. <a id="verify-the-commit"></a>
   <details>
   <summary><b>Verify your Commit</b></summary>

   **1)** Look carefully at the output from the `git commit` command in the previous step. If the output reports any errors, the commit will have been blocked.

   **2)** Address errors that have been reported.

   **3)** Return to the previous step to stage and commit your changes.

   **4)** Repeat until no errors are reported and the commit is successful.

   **5)** `git status`
   - Confirms that you have successfully committed all of your intended changes. Also notice that the the `M` beside the filename has been removed, indicating that the changes have been committed.

   **5)** `git log -1`
   - Shows the information that Git recorded about the most recent commit including the commit hash (its unique id), author, date, and commit message.

   </details>

10. <a id="push-your-feature-branch-to-github"></a>
    <details>
    <summary><b>Push your Feature Branch to GitHub</b></summary>

    `my-feature-branch` is a placeholder and must be replaced with the name that you used for your feature branch.

    **1)** `git push origin my-feature-branch`
    - Copies the feature branch from your local repository to your `origin` repository on GitHub.

    </details>

11. <a id="create-a-pull-request"></a>
    <details>
    <summary><b>Create a Pull Request</b></summary>

    **1)** [Create a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request#creating-the-pull-request).
    - Be sure to provide a descriptive title for your PR and to complete all sections of the PR template with the requested information.

    **2)** Visit the upstream repository %%DEPLOYED_KIT_URL%%.

    **3)** Open the "Pull requests" tab.

    **4)** Find your pull request to verify that it has been made.
    - Notice that your PR is marked as "draft". This indicates that it is not yet ready for review. You'll mark it as "Ready for review" in a later step when your work is complete.

   </details>

12. <a id="add-more-changes"></a>
    <details>
    <summary><b>Add More Changes</b></summary>

    **Purpose**

    It is common to make a separate commit to your feature branch for each identifiable change that you make. These separate commits help to communicate what you have done and how you have done it.

    **Commands**

    `my-feature-branch` is a placeholder and must be replaced with the name that you used for your feature branch.

    **1)** Use the following commands to stage and commit each new change.

    ```text
    git status
    git stage .
    git commit -m "a message describing the changes in this commit"
    ```

    **2)** Check the output of the `git commit` command. Fix any linting failures. Then try to stage and commit your changes again.

    **3)** `git push origin my-feature-branch`
    - Pushes your feature branch to your `origin` repository on GitHub to add the new commit in your PR.

    **4)** Repeat this step until you have completed the assignment.
    </details>

13. <a id="mark-your-pull-request-ready-for-review"></a>
    <details>
    <summary><b>Mark your Pull Request Ready for Review</b></summary>

    **Purpose**

    When your work is complete you will mark your PR as "Ready for review" to let the maintainers (i.e., your instructor) know that your work is ready for them to look at.

    **Commands**

    **1)** Visit the upstream repository %%DEPLOYED_KIT_URL%%.

    **2)** Open the "Pull requests" tab.

    **3)** Find your pull request.

    **4)** [Mark your pull request as "Ready for review"](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/changing-the-stage-of-a-pull-request#marking-a-pull-request-as-ready-for-review)

    </details>

14. <a id="review-the-pr-checks"></a>
    <details>
    <summary><b>Review the Pull Request Checks</b></summary>

    **Purpose**

    When you open a new PR, or edit, add commits to, or otherwise change an existing PR, the Vue-WebDev-Kit runs a collection of _checks_ on it. These checks ensure that the PR is properly formed and contains the required information. If any of the checks fail, the PR is not ready for review and it is converted back to a draft.

    **Commands**

    After marking your PR as "Ready for review":

    **1)** Find the section of the PR near the bottom that shows the status of the checks.

    ![The status of the checks as displayed near the bottom of the PR.](./docs/images/ci-checks-in-progress.png)

    **2)** Investigate any failing checks.

    ![Failing checks are indicated in the check status.](./docs/images/ci-checks-failures.png)
    - Clicking a failing check will provide information about why the check has failed.

    **3)** Address the cause of any failing checks.

    **4)** Try marking the PR as "Ready for review" again.

    **5)** Repeat this step until all checks are either "pass" or are "skipped".

    </details>
