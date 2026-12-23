# Contributing to Vue3-WebDev-Kit

When working on tutorials and extensions in the Vue3-WebDev-Kit you will be working in a style that is typical of a contributor to an open source project. Each tutorial and each extension in the kit is given by a ticket in the issue tracker. You will solve the issue described in the ticket. These issues will have you build some artifacts as you follow along with tutorials and then extending them. You will submit your work by making a pull request for your changes.

## Contribution Workflow

The contribution workflow consists of the steps given below. Click the "&#9654;" for an explanation of the step and the specific Git/GitHub commands that can be used to carry it out.

1. <a id="log-into-github"></a>
   <details>
   <summary><b>Log Into GitHub</b></summary>
   <dl><dd>
   &nbsp;

   **Purpose**

   You must be logged into your GitHub account in order to start a Codespace.

   **Commands**

   Visit the [GitHub login page](https://github.com/login).

   If you not logged in, you will be able to log in. If you are already logged in you will be taken to your personal GitHub page.

   <br>
   </details>
   </dd></dl>

2. <a id="start-vue3-webdev-kit-codespace"></a>
   <details>
   <summary><b>Start your Vue3-WebDev-Kit Codespace</b></summary>
   &nbsp;
   <dl><dd>

   **Purpose**

   Your Vue3-WebDev-Kit Codespace is the dev environment in which you will edit files and issue Git commands as you complete the tutorials and extensions. You'll need to have it running anytime you work on the assignments.

   **Commands**

   This link will take you to a page where you can [open your codespace](https://docs.github.com/en/codespaces/developing-in-a-codespace/opening-an-existing-codespace#opening-an-existing-codespace-from-the-your-codespaces-page), if it is not already open.

   When the codespace is ready the following message will appear in the terminal:</p>

   ```text
   *****************************************
   The Vue3 WebDev Kit is now ready for use.
   *****************************************
   ```

   <br>
   </details>
   </dd></dl>

3. <a id="synchronize-with-the-upstream-repository"></a>
   <details>
   <summary><b>Synchronize with the Upstream Repository</b></summary>
   &nbsp;
   <dl><dd>

   **Purpose**

   When working on a project with multiple contributors, the maintainers merge changes from other contributors into the upstream `main` branch. Those changes are not automatically added to your copies of the `main` branch. Synchronizing your `main` branch with the upstream copies any new changes in the upstream `main` branch into your `main` branch. It a good idea to sync with the upstream repository regularly to ensure that you are working from the most up to date version of the project.

   **Commands**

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

   **Purpose**

   The Vue3-WebDev-Kit provides a _start branch_ for each tutorial and each extension. The start branch is a normal Git branch that contains the starting point for the assignment. Using a start branch ensures that everyone begins the assignment from the same point and also provides you with practice reading and extending code written by others.

   **Commands**

   `start-branch` is a placeholder in the command below and must be replaced with the name of the start branch given in the assignment.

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

   **Purpose**

   Creating a _feature branch_ in Git makes a full copy of another branch and provides a clean starting point from which to add new changes. Using feature branches keeps your changes separate the code that is contained in the upstream project (e.g., the `main` branch or a start branch). Feature branches are also the standard way of collecting a set of changes from which to make a pull request. You will create and switch to a feature branch for each assignment in the Vue3-WebDev-Kit.

   **Commands**

   `start-branch` and `my-feature-branch` are placeholders in the command below. `start-branch` must be replaced with the name of the start branch given in the assignment. `my-feature-branch` must be replaced with a name that is descriptive of the assignment.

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

6. <a id="make-and-test-a-change"></a>
   <details>
   <summary><b>Make and Test a Change</b></summary>
   <dl><dd>
   &nbsp;

   **Purpose**

   Try to work incrementally, making one small focused change at a time and testing each change as you make it. Working incrementally like this helps make your changes easier to understand, test, and debug.

   **Commands**

   In the early assignments you'll test by viewing the web page you are working on. In later assignments, you'll test by running a Vue App using the Vite Development Server or by running automated tests in Cypress. The different commands sections below provide the instructions that you will need..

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
   <summary><b>Running the Vue App in the Vite Development Server</b> (Assignments D - G)</summary>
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

   **5)** Click on the small _globe icon_ that appears.

   **6)** Click the noVNC "Connect" button in the "fluxbox - noVNC" browser tab that opens.

   **7)** The Cypress window will open in the "fluxbox - noVNC" browser tab.

   **8)** It can be helpful to drag the "fluxbox - noVNC" browser tab to a separate browser window so that you can see both your Codespace and Cypress.

   </dd></dl>
   </details>

   <br>
   </details>
   </dd></dl>

7. <a id="stage-and-commit-the-change"></a>
   <details>
   <summary><b>Stage and Commit the Change</b></summary>

   **Purpose**

   The changes that you have made are in your _local files_ or your _working tree_. They are saved in your Codespace, but are not yet in your feature branch. To add these changes to your feature branch you must _stage_ the changed files, and then _commit_ the staged files.

   Before actually making the commit the Vue3-WebDev-Kit dev environment _lints_ the changes. Projects use _linting_ to ensure that changes are properly formatted, use good style, and do not contain broken links or spelling errors. If there are any _linting errors_ then the Vue3-WebDev-Kit dev environment blocks the commit.

   **Commands**

   **1)** `git status`
   - Confirms that your feature branch is active and that Git sees the changes that you have made.

   **2)** `git stage .` or `git stage <file-path>`
   - Stages all file (`.`) or specific files (`<file-path>`) for the next commit.

   **3)** `git status`
   - Confirms that the changed files that you want to commit are now staged.

   **4)** `git commit -m "a message describing the changes in this commit"`
   - Commits the changes to your feature branch with the specified commit message.

   **5)** Look at the output from the `git commit` command to confirm that the commit was successful. If there are any linting errors reported you will need to correct them, stage the new changes, and try your commit again.

   **6)** `git status`
   - Confirms that you have successfully committed all of your intended changes.

   </details>

8. <a id="push-your-feature-branch-to-github"></a>

   <details>
   <summary><b>Push your Feature Branch to GitHub</b></summary>

   **Purpose**

   The changes that you have made are now committed to your feature branch in the local copy of the repository in your Codespace. You now need to _push_ that feature branch to the `origin` repository in your GitHub space. Once it is there, you will be able to create a pull request.

   **Commands**

   `my-feature-branch` is a placeholder and must be replaced with the name that you used for your feature branch.

   **1)** `git push origin my-feature-branch`
   - Copies the feature branch from your local repository to your `origin` repository on GitHub.

   </details>

9. <a id="create-a-pull-request"></a>

   <details>
   <summary><b>Create a Pull Request</b></summary>

   **Purpose**

   A _pull request_ (PR) notifies the maintainers of a project that you have changes (e.g., a bug fix, a new feature, etc.) that you would like them to consider merging into the project.

   Making a PR, even though you haven't finished your work, allows your instructor to see your changes and monitor your progress. This can be very helpful if you have questions. It is also models a preferred workflow used by many real projects.

   **Commands**

   **1)** [Create a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request#creating-the-pull-request).
   - Be sure to provide a descriptive title for your PR and to complete all sections of the PR template with the requested information.

   **2)** Visit the upstream repository %%DEPLOYED_KIT_URL%%.

   **3)** Open the "Pull requests" tab.

   **4)** Find your pull request to verify that it has been made.
   </details>

10. <a id="add-more-changes"></a>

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

11. <a id="mark-your-pull-request-ready-for-review"></a>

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

12. <a id="review-the-pr-checks"></a>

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

    **3)** Resolve any failing checks.

    **4)**

    </details>
