# GitHub Copilot demo: Task tracker

A small app for showing GitHub Copilot step by step: a **.NET 10 API** and a **React page** that list tasks with due dates.

The app has one bug on purpose. A task that is due **today** shows as **Overdue**, so the page says **Overdue 3** when the right answer is **2**. The demo finds this bug with Copilot and fixes it.

Each step of the demo is a **branch** (`step-1` to `step-7`). You switch steps with two clicks in VS Code: no scripts, no command line needed.

---

## 1. The story behind the demo (read this first)

### What the app is

The **Task tracker** is a small internal app of the kind every team builds: a **.NET 10 API** with a **React page** in front of it. It does three things:

- lists tasks with a due date and a status (**Open**, **Overdue** or **Done**);
- adds a new task;
- shows three numbers at the top: **Total**, **Done** and **Overdue**.

All data is made up and kept in memory, so there is no database, no sign-in and no setup beyond the tools. The API is 4 small files and the page is 5 components, so the audience can follow every line on screen.



---

## 2. One-time setup (about 10 minutes)

**You need:** VS Code with GitHub Copilot Chat (signed in), Git, the .NET 10 SDK and Node.js 20 or newer.

1. **Get the code.** In VS Code press **Ctrl+Shift+P**, type **Git: Clone**, and paste:
   `https://github.com/AbhijitParab31/Demo.git`
   Pick a folder (for example `C:\demo`), then click **Open**. If VS Code asks you to sign in to GitHub, do so.
2. If VS Code asks **Do you trust the authors?**, click **Yes**.
3. **Install the page's packages.** Menu **Terminal > Run Task > Install web packages (first time only)**. Wait for it to finish (1 to 3 minutes).

> Terminals in this folder open as **Command Prompt**, not PowerShell, because many office PCs block PowerShell scripts.

## 3. The seven steps at a glance

| Branch | What's new | The page shows | .NET tests | React tests |
| --- | --- | --- | --- | --- |
| `step-1` | The app, with the bug | **Overdue 3**; "Update onboarding guide" (due today) is Overdue | 3 | 6 |
| `step-2` | Instructions files and `AGENTS.md` | Same | 3 | 6 |
| `step-3` | Prompt files, and the result of step 2 (`GET /api/tasks/{id}`) | Same | 5 | 6 |
| `step-4` | Custom agents and a hook, and the result of step 3 (**Mark done** button) | A **Mark done** button on each open task | 7 | 7 |
| `step-5` | An MCP server in C#, and the tests written in step 4 | Same as step 4 | 12 | 7 |
| `step-6` | A spec to fix the bug | Same as step 4 | 12 | 7 |
| `step-7` | The bug fixed (the result of step 6) | **Overdue 2**; "Update onboarding guide" is Open | 13 | 7 |

Each step already holds the **result** of the previous step's live demo. If a live demo goes wrong, switch to the next step and show the result.

The exact clicks and the expected results for every step are in section 4.

## 4. Run the demo, step by step

Every step below starts with **why** we do it, **what it produces** and **what to say**, then the exact clicks: **switch**, **restart**, **check**, **test** and the **Copilot demo**. Do them in order.

### Before step 1 (once per session)

1. In VS Code, open the `Demo` folder.
2. Menu **Terminal > Run Task > Start demo (API + page)**.
3. Wait until the terminal named **Start the API** shows `Now listening on: http://localhost:5080`.
4. The browser opens **http://localhost:5173**. If it shows *Can't load the tasks*, click **Try again**.

The **Start the web page** terminal stays running for the whole session. You never restart it.

---

### Step 1 · The app with the bug

**Why we do this:** Set the scene. The audience sees a normal app working, and sees the bug with their own eyes before any Copilot feature appears.

**What it produces:** The app running: **Overdue 3**, with "Update onboarding guide" (due today) wrongly marked **Overdue**. 3 .NET and 6 React tests pass, because no test covers this case yet.

**Say to the audience:** "Here's the app, and here's the user's complaint. Is a task due today overdue? Keep that row in mind."

**Switch**
1. Click the branch name at the **bottom-left** of VS Code.
2. Pick **origin/step-1** (the first time) or **step-1** (after that).
3. If VS Code asks about changes, click **Discard** or **Force Checkout**.

**Restart the API**
1. Menu **Terminal > Run Task > Start the API**, then click **Restart Task**.
2. Wait for `Now listening on: http://localhost:5080`.
3. In the browser, press **F5**.

**Expect on the page**
- Today's date under the title.
- Boxes: **Total 6 · Done 1 · Overdue 3**.
- 6 rows. "Update onboarding guide" is due **today** and its status says **Overdue**. That is the bug: it should say Open.

**Run the tests**
1. Menu **Terminal > Run Task > Run all tests**.
2. Expect two results in that terminal:
   - .NET: a line starting `Passed!` that shows `Failed: 0` and `Passed: 3`
   - React: `Tests  6 passed (6)`

**Copilot demo**
- None. Ask the audience: *"Update onboarding guide is due today. Is it overdue?"*

---

### Step 2 · Instructions files

**Why we do this:** Copilot doesn't know your team's rules. Writing them down once, in files Copilot reads on every request, stops you repeating them in each prompt and keeps answers consistent across the team.

**What it produces:** Four rule files. Copilot answers with **your** rules (and shows the files under References), picks up the C# rules only for `.cs` files, and builds a new endpoint that follows them.

**Say to the audience:** "Copilot is only as good as the context it gets. These files are that context, written once and used every time."

**Switch**
1. Click the branch name at the bottom-left.
2. Pick **origin/step-2** (first time) or **step-2**.
3. If asked about changes, click **Discard** or **Force Checkout**.

**Restart the API**
1. **Terminal > Run Task > Start the API > Restart Task**.
2. Wait for `Now listening on: http://localhost:5080`, then press **F5** in the browser.

**Expect on the page**
- Same as step 1: **Total 6 · Done 1 · Overdue 3**.

**Expect in the Explorer panel (new files)**
- `.github/copilot-instructions.md`
- `.github/instructions/csharp.instructions.md`
- `.github/instructions/react.instructions.md`
- `AGENTS.md`

**Run the tests**
- **Terminal > Run Task > Run all tests**. Expect .NET `Passed: 3` and React `Tests  6 passed (6)`.

**Copilot demo**
1. In the Copilot Chat box, set the picker at the bottom to **Ask**. Type:
   ```
   What are the coding rules in this repo? Answer in five bullets.
   ```
   **Expect:** five rules from your files (small changes, tests, no new packages, no secrets, never push). Click **References** under the answer: it lists `copilot-instructions.md`.
2. Open `src/TaskTracker.Api/TaskEndpoints.cs` in the editor. Still in **Ask**, type:
   ```
   Which coding rules apply when I change this file? Answer in five bullets.
   ```
   **Expect:** the C# rules now appear (TypedResults, ValidationProblem, TimeProvider). References lists `csharp.instructions.md`.
3. Set the picker to **Agent**. Type:
   ```
   Context: #file:src/TaskTracker.Api/TaskEndpoints.cs
   Goal: GET /api/tasks/{id} returns 200 with the task, or 404
   Limits: TypedResults, no new packages
   Example: follow GET /api/tasks and its tests
   Check: list your assumptions first, then write failing xUnit tests
   ```
   **Expect:** Copilot lists assumptions, adds a `GetById` endpoint and tests, then asks to run `dotnet test`. Click **Allow**. The tests pass.
   Step 3 contains this result, so it doesn't matter if the live run differs.

---

### Step 3 · Prompt files

**Why we do this:** Good prompts get retyped, shortened and forgotten. A prompt file turns a proven multi-step request into a team command that anyone can run with `/name`.

**What it produces:** Two team commands. `/new-endpoint` adds a complete endpoint with tests; `/explain-code` explains a request end to end and usually flags the `<=` as a risk. On the page: nothing new yet (the endpoint from step 2 works at `/api/tasks/3`).

**Say to the audience:** "This is how one person's best prompt becomes everyone's starting point."

**Switch**
1. Click the branch name at the bottom-left.
2. Pick **origin/step-3** (first time) or **step-3**.
3. Click **Discard** or **Force Checkout** if asked (this throws away step 2's live edits).

**Restart the API**
1. **Terminal > Run Task > Start the API > Restart Task**.
2. Wait for `Now listening on: http://localhost:5080`, then press **F5**.

**Expect on the page**
- Same as step 1: **Total 6 · Done 1 · Overdue 3**.
- Open **http://localhost:5080/api/tasks/3** in a new browser tab: it shows one task, "Update onboarding guide". This is step 2's result.

**Expect in the Explorer panel (new files)**
- `.github/prompts/new-endpoint.prompt.md`
- `.github/prompts/explain-code.prompt.md`

**Run the tests**
- **Terminal > Run Task > Run all tests**. Expect .NET `Passed: 5` and React `Tests  6 passed (6)`.

**Copilot demo**
1. Open `.github/prompts/new-endpoint.prompt.md` and show the `${input:...}` lines: each becomes a question.
2. Set the picker to **Agent**. Type `/new-endpoint` and press Enter. Press Enter again to accept each default answer.
   **Expect:** Copilot adds `POST /api/tasks/{id}/complete` and tests, runs `dotnet test` (click **Allow**), and the tests pass.
3. Set the picker to **Ask**. Type `/explain-code` and accept the default.
   **Expect:** steps from `TaskEndpoints.GetSummary` to `TaskService.IsOverdue`, and under *Risks* it usually flags `<=` in `IsOverdue`.

---

### Step 4 · Custom agents and a hook

**Why we do this:** Some jobs need a specialist with strict rules and limited tools: a test writer that may not change code, a reviewer that may only read. Hooks go further: they enforce a rule with code instead of asking nicely.

**What it produces:** Two agents and a hook. The test-writer writes tests and **reports the bug without fixing it**; the reviewer returns a findings table and changes nothing. On the page: a **Mark done** button (the result of step 3's `/new-endpoint`).

**Say to the audience:** "An agent is a teammate with a job description. The hook is the guardrail it can't talk its way around."

**Switch**
1. Click the branch name at the bottom-left.
2. Pick **origin/step-4** (first time) or **step-4**.
3. Click **Discard** or **Force Checkout** if asked.

**Restart the API**
1. **Terminal > Run Task > Start the API > Restart Task**.
2. Wait for `Now listening on: http://localhost:5080`, then press **F5**.

**Expect on the page**
- **Total 6 · Done 1 · Overdue 3**.
- A new **Action** column with a **Mark done** button on every task that isn't done (step 3's result).
- Click **Mark done** on "Prepare sprint demo": it changes to **Done**, and the boxes change to **Done 2 · Overdue 2**.

**Expect in the Explorer panel (new files)**
- `.github/agents/test-writer.agent.md`
- `.github/agents/reviewer.agent.md`
- `.github/hooks/safety.json`

**Run the tests**
- **Terminal > Run Task > Run all tests**. Expect .NET `Passed: 7` and React `Tests  7 passed (7)`.

**Copilot demo**
1. Open `.github/agents/test-writer.agent.md`. Show `tools`, the *Rules*, and `handoffs`.
2. In the chat picker, choose **test-writer**. Type:
   ```
   Write unit tests for TaskService.
   ```
   **Expect:** a list of behaviours first, then new tests, then a test run (click **Allow**). In its report it says that **a task due today is marked overdue**, and that it did not fix the code.
3. In the chat picker, choose **reviewer**. Type:
   ```
   Review src/TaskTracker.Api/TaskEndpoints.cs.
   ```
   **Expect:** a table of findings. No files change.
4. Open `.github/hooks/safety.json` and explain: one hook blocks `git push` and `git merge`, the other tidies C# formatting after edits. Hooks are a preview feature, so they may not run on every PC.

---

### Step 5 · MCP

**Why we do this:** Copilot normally sees only the code. MCP lets it call tools that reach live systems and documentation, so it can check facts instead of guessing.

**What it produces:** A small MCP server in C# with two read-only tools (`get_today`, `list_tasks`). Copilot reads the **running** app and confirms that "Update onboarding guide" is due today but marked overdue. The tests written by the step 4 agent are now in the repo (12 .NET tests).

**Say to the audience:** "The agent suspected the bug from the code. MCP confirms it from the live system."

**Switch**
1. Click the branch name at the bottom-left.
2. Pick **origin/step-5** (first time) or **step-5**.
3. Click **Discard** or **Force Checkout** if asked.

**Restart the API**
1. **Terminal > Run Task > Start the API > Restart Task**.
2. Wait for `Now listening on: http://localhost:5080`, then press **F5**.

**Expect on the page**
- **Total 6 · Done 1 · Overdue 3**, with **Mark done** buttons.

**Expect in the Explorer panel (new files)**
- `src/TaskTracker.Mcp/` (3 files: the MCP server)
- `.vscode/mcp.json`
- `tests/TaskTracker.Tests/TaskServiceTests.cs` and `FixedTime.cs` (step 4's result)

**Run the tests**
- **Terminal > Run Task > Run all tests**. Expect .NET `Passed: 12` and React `Tests  7 passed (7)`.

**Copilot demo**
1. Open `.vscode/mcp.json`. Click **Start** just above `"tasks"`.
   **Expect:** after a few seconds it shows **Running** and **2 tools**.
2. Set the chat picker to **Agent**. Type:
   ```
   Use the tasks tools. Get today's date and the list of tasks. Which tasks are really overdue? Compare with the isOverdue values the app returns.
   ```
   Click **Allow** each time Copilot asks to use a tool.
   **Expect:** Copilot says 2 tasks are really overdue, and that "Update onboarding guide" is due today, so it should not be marked overdue.
3. Before the next step, click **Stop** above `"tasks"` in `mcp.json`.

---

### Step 6 · A spec, then the fix

**Why we do this:** Changing existing code is risky. A short spec records what the code does today, what changes, and what must not change; small tasks then make the change test first, one step at a time.

**What it produces:** A spec and a task list. `/implement-task T1` adds a test that **fails** (proving the bug); `/implement-task T2` changes `<=` to `<` and **all tests pass**. After restarting the API the page shows **Overdue 2**.

**Say to the audience:** "First prove the bug with a failing test, then make the smallest fix, and nothing else changes."

**Switch**
1. Click the branch name at the bottom-left.
2. Pick **origin/step-6** (first time) or **step-6**.
3. Click **Discard** or **Force Checkout** if asked.

**Restart the API**
1. **Terminal > Run Task > Start the API > Restart Task**.
2. Wait for `Now listening on: http://localhost:5080`, then press **F5**.

**Expect on the page**
- **Total 6 · Done 1 · Overdue 3**, with **Mark done** buttons.

**Expect in the Explorer panel (new files)**
- `specs/fix-overdue/spec.md`
- `specs/fix-overdue/tasks.md`
- `.github/prompts/implement-task.prompt.md`

**Run the tests**
- **Terminal > Run Task > Run all tests**. Expect .NET `Passed: 12` and React `Tests  7 passed (7)`.

**Copilot demo**
1. Open `specs/fix-overdue/spec.md`. Show *Today*, *The change*, and *Must not change*.
2. Set the chat picker to **Agent**. Type `/implement-task` and accept **T1**.
   **Expect:** Copilot adds the test `Task_due_today_is_not_overdue`, runs the tests (click **Allow**), and **one test fails**. It ticks T1 and stops.
3. Type `/implement-task` again and type **T2** as the answer.
   **Expect:** Copilot changes `<=` to `<` in `TaskService.IsOverdue`, runs the tests, and **all pass**. It ticks T2 and stops.
4. **Terminal > Run Task > Start the API > Restart Task**, then press **F5**.
   **Expect:** **Overdue 2**, and "Update onboarding guide" says **Open**.

---

### Step 7 · The finished app

**Why we do this:** Close the loop: the user's complaint is fixed, and every step played a part.

**What it produces:** The finished app: **Overdue 2**, "Update onboarding guide" is **Open**, 13 .NET and 7 React tests pass.

**Say to the audience:** "Seen on the page, explained by a prompt file, reported by an agent, confirmed through MCP, fixed from a spec. Same tools you can use on Monday."

**Switch**
1. Click the branch name at the bottom-left.
2. Pick **origin/step-7** (first time) or **step-7**.
3. Click **Discard** or **Force Checkout** if asked.

**Restart the API**
1. **Terminal > Run Task > Start the API > Restart Task**.
2. Wait for `Now listening on: http://localhost:5080`, then press **F5**.

**Expect on the page**
- **Total 6 · Done 1 · Overdue 2**.
- "Update onboarding guide" says **Open**.

**Run the tests**
- **Terminal > Run Task > Run all tests**. Expect .NET `Passed: 13` and React `Tests  7 passed (7)`.

**Copilot demo**
- None. Recap: the bug was **seen** on the page (step 1), **explained** by a prompt file (step 3), **reported** by an agent (step 4), **confirmed** with MCP (step 5), and **fixed** from a spec, test first (step 6).

---

### After the session

Click the bin icon on the **Start the API** and **Start the web page** terminals to stop them. Then switch back to **main** (the finished app, same as step 7).


## 5. If something goes wrong

| What you see | What to do |
| --- | --- |
| *npm.ps1 cannot be loaded* or *running scripts is disabled* | The terminal is PowerShell. Use **Terminal > Run Task** instead, or open a **Command Prompt** terminal (arrow next to **+** in the Terminal panel). |
| The page says *Can't load the tasks* | The API isn't running yet. Wait for `Now listening` in the **Start the API** terminal, then click **Try again**. |
| The page says *the API answered 404* | Another program, often an older demo's API, is using port 5080. Close old terminals and windows. Or run `netstat -ano \| findstr :5080` in Command Prompt, then `taskkill /PID <the last number> /F`, and restart the API. |
| *address already in use* for port 5080 | The API is already running in another terminal. Close the old terminal and start again. |
| NuGet or npm download errors | The PC can't reach nuget.org or the npm registry. Ask IT for the company package feed or proxy settings. |
| The branch picker doesn't show `origin/step-...` | Click **...** in Source Control, then **Fetch**. Try the picker again. |
| *Your local changes would be overwritten* when switching | Discard the changes first (section 4: in any step, **Switch** point 3). |
| `/new-endpoint` or the custom agents don't appear | Press Ctrl+Shift+P and run **Developer: Reload Window**. |
| *Run all tests* fails with a "file is being used by another process" error | The `tasks` MCP server is running. Click **Stop** above `tasks` in `.vscode/mcp.json`, run the tests, then start it again. |
| The `tasks` MCP server won't start | Stop it, run **Terminal > Run Task > Run all tests** to see build errors, then start it again. If it says the API is not running, start the app first. |


## 6. Reuse the app for the next demo

The steps are saved snapshots on GitHub, so Copilot's live edits never change them. The sample data lives in memory and its dates are worked out from **today**, so after a restart the bug shows again on any day.

### Before every demo (2 minutes)

1. **Stop anything still running.** Click the bin icon on the **Start the API** and **Start the web page** terminals. If `.vscode/mcp.json` shows **Running** above `tasks`, click **Stop**.
2. **Throw away the last demo's edits.** Open **Source Control** (Ctrl+Shift+G), point at **Changes**, click the **Discard All Changes** arrow, and confirm. This also deletes files Copilot created.
3. **Go back to step 1.** Click the branch name at the bottom-left and pick **step-1**.
4. **Start a fresh chat.** In Copilot Chat, click **+** (New Chat), so the last demo's conversation isn't reused.
5. **Start the app.** **Terminal > Run Task > Start demo (API + page)**. Expect **Overdue 3** on the page.

The same reset from a Command Prompt in the project folder:

```
git reset --hard
git clean -fd
git checkout step-1
```

(`git clean -fd` keeps `web/node_modules`, so you don't need to install the packages again.)

### If a step branch was changed by mistake

This happens only if someone clicked **Commit** during a demo. Put that branch back to the GitHub version (example for step 3):

```
git fetch origin
git checkout step-3
git reset --hard origin/step-3
```

To put **every** step branch back at once, first switch to `main`, then:

```
git fetch origin
for /L %i in (1,1,7) do git branch -f step-%i origin/step-%i
```

### Rules that keep the app reusable

- During a demo, never click **Commit**, **Push** or **Sync Changes**. The hook in step 4 also stops agents from pushing.
- On a new PC, start with section 2 (one-time setup). Nothing else needs to be copied.

All data in this repository is made up. No secrets are stored anywhere in it.
