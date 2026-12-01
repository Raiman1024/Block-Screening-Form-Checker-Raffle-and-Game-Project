# Block Screening Form Project

A Google Apps Script project designed to streamline form handling and block screening reviews, featuring an administrative interface and background processing logic.

## Project Structure

* `appsscript.json` — Project manifest and configuration settings for Google Apps Script.
* `Admin.html` — Administrative user interface for managing and reviewing block screenings.
* `Background.html` — Background logic and script support for handling form workflows and screening operations.

## Getting Started

1. **Open the Apps Script Project:** Open your bound or standalone Google Apps Script project in the Apps Script editor.
2. **Add Project Files:** Ensure the following files are present in your project:
   * `appsscript.json`
   * `Admin.html`
   * `Background.html`
3. **Configure Permissions & Settings:** Review `appsscript.json` and authorize required Google Workspace scopes when prompted.
4. **Deploy / Run:** Launch or deploy the web app/interface from `Admin.html` and verify background execution via `Background.html`.

## Workflow Overview

* **Form Handling & Screening Reviews:** Processes incoming block screening submissions and supports administrative review workflows.
* **Admin Interface (`Admin.html`):** Provides the front-end view and controls for reviewers or administrators.
* **Background Processing (`Background.html`):** Handles supporting client/background logic tied to the screening workflow.

## How to Run the Program

### 1. Open or Create the Apps Script Project
1. Go to [script.google.com](https://script.google.com/) (or open **Extensions > Apps Script** if your project is bound to a Google Sheet or Form).
2. Open your existing project or create a new project.

### 2. Add the Project Files
1. **`appsscript.json`**: In the Apps Script editor, click **Project Settings** (gear icon on the left) and check **Show "appsscript.json" manifest file in editor**, then add or verify your manifest configuration.
2. **`Admin.html`**: Click the **+** icon next to **Files**, select **HTML**, name it `Admin` (creates `Admin.html`), and paste your admin interface code.
3. **`Background.html`**: Click **+ > HTML**, name it `Background` (creates `Background.html`), and paste your background workflow code.
4. *(If applicable)* Ensure your `.gs` server-side entry point (such as `doGet()` or workflow functions) is present so `Admin.html` and `Background.html` can be served or invoked properly.

### 3. Configure Permissions & Authorize OAuth Scopes
1. Select a function in the toolbar (or prepare to deploy) and click **Run**.
2. When the **Authorization required** dialog appears, click **Review permissions**.
3. Choose your Google account.
4. If an *"Unverified app"* warning appears, click **Advanced** > **Go to [Project Name] (unsafe)**, then click **Allow** to grant the scopes defined in `appsscript.json`.

### 4. Run or Deploy the Interface
* **Test / Run in Editor:** Select the target function in the editor toolbar and click **Run**, then check **Execution log** (`Ctrl/Cmd + Enter`) to verify there are no errors.
* **Deploy as a Web App (for `Admin.html`):**
  1. Click **Deploy** > **New deployment**.
  2. Click the gear icon next to **Select type** and choose **Web app**.
  3. Set **Execute as** and **Who has access** according to your team's security requirements.
  4. Click **Deploy** and open the generated **Web app URL** to view and use `Admin.html`.

### 5. Verify Background Processing (`Background.html`)
1. Trigger a test block screening submission or run the workflow action from `Admin.html`.
2. Confirm that `Background.html` logic executes as expected (for example, updating records, processing statuses, or running background tasks) without console or execution errors.
