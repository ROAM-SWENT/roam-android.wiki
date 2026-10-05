## Code Review Process and PR Expectations

To ensure high code quality, minimize bugs, and foster knowledge sharing, our team follows a strict and comprehensive code review process. All code reviews and related discussions must be conducted entirely in **English**.

**1. Assignment and Timeline**

* **Mandatory Review:** Every Pull Request (PR) must be thoroughly reviewed and approved by at least one other team member before being merged.

* **Promptness:** To maintain a smooth workflow and avoid blocking teammates, reviews must be completed in a timely manner. The Scrum Master (SM) is responsible for monitoring PR assignments and ensuring reviews are not stalling development.

**2. Review Guidelines**

* **Comprehensive Reading:** Reviewers are expected to read the *entirety* of the submitted code.

* **Design and Implementation:** Evaluate both *how* the code is written (implementation) and *why* it is structured that way (design).

  * *For new features:* Verify that appropriate design patterns are utilized and anticipate any integration issues.

  * *For existing code modifications:* Ensure that the combination of the new code and the commit messages provides clear, lasting context that will still make sense months from now.

* **Be Inquisitive:** Do not assume correctness. If you do not fully understand a change, ask for clarification. The goal is to uncover hidden bugs and improve overall system health.

* **"LGTM" Policy:** Simply commenting "LGTM" (Looks Good To Me) is strictly reserved for very small, trivial bug fixes. Any standard or large PR requires meaningful discussion, engagement, and actionable feedback.

**3. Commenting Etiquette**

* **Critique Code, Not People:** Always frame your feedback around the code itself, maintaining a respectful and constructive tone toward the author.

* **Use Standardized Prefixes:** Categorize your comments using consistent prefixes so the author knows how to prioritize them. Examples include:

  * `[Important]` - Must be addressed before merging (e.g., bugs, architectural flaws).

  * `[Question]` - Requires clarification from the author.

  * `[Nitpick]` - Minor formatting or style suggestions that don't block the merge.

* **Highlight the Positives:** Code reviews aren't just for finding errors. If the author wrote a particularly elegant function or refactored an ugly piece of code, leave a comment to acknowledge their good work!

## Communication Protocol for Complex Merges and Conflicts

Merge conflicts are inevitable in teamwork. To prevent them from blocking the project or introducing bugs, our team follows this strict protocol:

#### 1. Prevention First
* **Communicate your intentions:** Before modifying a core file (like the base architecture, database schema, or a major UI component), notify the team on our communication channel.
* **Sync frequently:** Regularly pull (or `rebase`) from the `main` branch to your working branch to integrate others' changes and resolve minor conflicts as you go.
* **Keep commits small:** Favor small commits and manageable Pull Requests (PRs). The larger the PR, the higher the risk of a complex conflict.

#### 2. When a Conflict Occurs
* **Golden Rule:** Never use `git push --force` on a shared branch without the team's explicit agreement.
* **Never guess:** If you encounter a conflict in code you did not write, **do not try to resolve it alone**.
* **Identify and contact the author:** Check who wrote the conflicting code (via Git history or GitHub) and reach out to them immediately.

#### 3. Collaborative Resolution
* **Pair Programming:** Schedule a quick call with screen sharing or sit together to resolve the conflict. Ensure you understand both implementations so you do not break the old or the new functionality.
* **Mandatory testing:** Once the conflict is resolved, you **must** build the project and run tests locally. Never push resolved code without verifying that it compiles and works as intended.

#### 4. Escalation
* If the conflict is too complex, involves a major restructure, or you cannot agree on a resolution, **alert the Scrum Master**.
* If the issue persists, do not hesitate to ask a coach or course assistant for help to unblock the situation.

## Branch Naming Conventions
To keep our repository organized and make it easy to understand the purpose of each branch at a glance, we follow a standardized branch naming convention. All branch names must follow this structure: `type/issue-number-short-description` (or `type/short-description` if there is no issue number).

#### 1. Allowed Prefixes (Types)
* **`feature/` (or `feat/`)**: For developing new features or enhancements (e.g., `feature/login-system`).
* **`bugfix/` (or `fix/`)**: For resolving non-critical bugs or issues found during development (e.g., `bugfix/34-fix-header-alignment`).
* **`hotfix/`**: For critical, urgent fixes that need to be merged immediately (e.g., `hotfix/crash-on-startup`).
* **`docs/`**: For changes exclusively related to documentation or wiki updates (e.g., `docs/update-readme`).
* **`refactor/`**: For code changes that neither fix a bug nor add a feature, but improve code structure (e.g., `refactor/extract-api-service`).

#### 2. Formatting Rules
* **Lowercase only:** Use only lowercase letters to avoid cross-platform case-sensitivity issues.
* **Hyphens for spaces:** Separate words with hyphens `-`. Do not use spaces, underscores `_`, or CamelCase.
* **Reference issues:** Whenever possible, include the GitHub issue number right after the slash to link the branch to a specific task (e.g., `feature/42-user-profile`).
* **Be descriptive but concise:** Keep the description short but clear enough so everyone knows exactly what the branch does without having to read the commits.

#### 3. Examples of Good Branch Names
* `feature/12-add-search-bar`
* `bugfix/sidebar-overlap`
* `docs/api-endpoints`

## Stand-Up Meetings

Decide on the time and place of your regular Stand-Up meetings; these meetings are crucial to keeping the team on track.

| Jour | Heure | Salle | 
 | ----- | ----- | ----- | 
| Monday | 14h | Depends on the availability | 
| Wednesday | 14h  | Online | 

## Time Budget

| Membre | Time Budget | 
 | ----- | ----- | 
| Ermias Berhe | 17h | 
| Florian Schreiber | 17h | 
| Hao Tuan Nguyen | 17h | 
| Alex | 17h | 
| Augustin | 17h | 
| Valentin | 17h | 
| Aurélien Bonnet | 17h | 

## Scrum Master and Product Owner Rotation

| Sprint | Scrum Master | Product Owner | 
 | ----- | ----- | ----- | 
| Sprint 1 | Valentin | Ermias | 
| Sprint 2 | Hao Tuan | Alex | 
| Sprint 3 | Florian | Augustin | 
| Sprint 4 | Aurelien | Ermias | 
| Sprint 5 | Valentin | Hao Tuan | 
| Sprint 6 | Alex | Florian | 
| Sprint 7 | Augustin | Aurelien | 
| Sprint 8 | Ermias | Valentin | 
| Sprint 9 | Hao Tuan | Alex | 
| Sprint 10 | Florian | Augustin | 

