# Project Pulse Dashboard Implementation Plan

## Summary

Build Mona’s lightweight, static **Project Pulse** dashboard using only these implementation files:

- `app/index.html`
- `app/styles.css`
- `app/project-data.json`
- `.vscode/launch.json`

The dashboard will present multiple project cards with project name, owner, status, recent activity, priority/risk, and a contributor-friendly summary. It will run through the **Run Project Pulse Dashboard** VS Code configuration and open `index.html` rather than a directory listing.

No additional implementation files should be created or modified.

## Ordered Implementation Steps

### 1. Establish the shared UI and data contract

**Owner:** Orchestrator, with Designer and Coder input  
**Files:** No implementation file changes

Agree on:

- A semantic page structure: header, dashboard summary, project grid, and status/error region.
- Required project fields:
  - `name`
  - `owner`
  - `status`
  - `recentActivity`
  - `priority`
- An optional `summary` field for the contributor-friendly description requested in the brief.
- Stable CSS hooks, including `.dashboard` and `.project-card`.
- Status and priority values that can be styled consistently without relying on color alone.

This contract prevents the Designer’s CSS and Coder’s HTML from diverging.

### 2. Create the project data

**Owner:** Coder  
**File:** `app/project-data.json`

Implement a valid JSON document with a top-level `projects` array and several representative projects. Every project must include all required fields and a concise summary.

Data should demonstrate:

- Active and at-risk projects.
- Multiple owners.
- Distinct status values.
- Recent activity written for contributors.
- Priority or risk levels that are meaningful and consistently named.

The file must contain data only—no comments or JavaScript.

### 3. Develop the visual system and responsive layout

**Owner:** Designer  
**File:** `app/styles.css`

Create the polished visual treatment for the dashboard, including:

- Clear typography and page hierarchy.
- A responsive `.dashboard` layout.
- Responsive project-card grid behavior.
- `.project-card` styling with `border-radius` and `box-shadow`.
- Distinct but accessible status and priority treatments.
- Readable spacing, padding, and card metadata alignment.
- Strong contrast, visible keyboard focus states, and reduced-motion consideration where appropriate.
- Mobile behavior that avoids horizontal scrolling.

The stylesheet should target the agreed semantic HTML and stable class names rather than fragile element selectors.

### 4. Build the dashboard page and data rendering

**Owner:** Coder  
**File:** `app/index.html`

Implement the page with:

- Exact page title and visible heading: **Project Pulse**.
- A reference to `styles.css`.
- A reference to `project-data.json`.
- Semantic, accessible markup.
- A dashboard region containing visible project cards using the `project-card` class.
- Rendering for each project’s name, owner, status, recent activity, priority, and summary.
- A loading state and a useful error state if the JSON cannot be loaded.
- Safe DOM rendering using text content rather than injecting untrusted values as raw HTML.
- An empty-projects state that explains that no projects are currently available.

Because browser `fetch()` generally requires HTTP serving rather than `file://` access, the page should be designed and tested through the launch configuration.

### 5. Configure the runnable preview

**Owner:** Coder  
**File:** `.vscode/launch.json`

Create strict JSON with:

- Version `0.2.0`.
- A configuration named exactly `Run Project Pulse Dashboard`.
- The command `python3 -m http.server 5500`.
- `cwd` set to `${workspaceFolder}/app`.
- A `serverReadyAction` that opens:
  - `http://localhost:%s/index.html`
- A server-ready pattern that captures port `5500`.
- No comments or trailing commas.

The configuration must serve the `app/` directory and explicitly open `index.html`, preventing a directory listing from appearing.

### 6. Integrate and review

**Owner:** Orchestrator, with Designer and Coder  
**Files:** All four implementation files

Review the integrated result for:

- Matching HTML class names and CSS selectors.
- Matching JSON property names and rendered fields.
- Correct loading behavior from the app directory.
- Consistent status and priority labels.
- Visual hierarchy and responsive behavior.
- Accessibility and graceful error handling.

## File Assignments

| File | Primary owner | Responsibilities |
|---|---|---|
| `app/index.html` | Coder | Semantic page structure, dashboard heading, data loading, project-card rendering, loading/error/empty states, accessible labels |
| `app/styles.css` | Designer | Visual design, layout, responsive behavior, status/priority treatments, focus states, card polish |
| `app/project-data.json` | Coder | Top-level `projects` array and representative project records |
| `.vscode/launch.json` | Coder | Strict launch configuration, app working directory, HTTP server, browser launch to `index.html` |

The Designer should provide layout and accessibility decisions before or while implementing `styles.css`, but should not modify `app/index.html`. The Coder should follow the agreed design contract when implementing the page.

## Dependencies

1. The shared UI/data contract must be established first.
2. `app/project-data.json` defines the property names that `app/index.html` must render.
3. The Designer’s CSS hooks must match the HTML structure implemented by the Coder.
4. `app/index.html` depends on both `styles.css` and `project-data.json`.
5. The launch configuration depends on the app being located under `app/` and the entry point being `index.html`.
6. End-to-end browser validation depends on all four files being present and internally consistent.

## Parallel Work

After the shared contract is agreed, these tasks can run in parallel because their primary files do not overlap:

- Designer creates `app/styles.css`.
- Coder creates `app/project-data.json`.
- Coder creates `.vscode/launch.json`.

The Designer and Coder should communicate the agreed CSS hooks and data schema before finalizing their work.

## Sequential Work

These tasks must remain sequential:

1. Agree on the shared UI and data contract.
2. Create the data schema and CSS hook decisions.
3. Implement `app/index.html` against those contracts.
4. Integrate all files.
5. Run syntax, launch, browser, responsive, and accessibility validation.

The page implementation should not be considered complete until it has been tested with the actual JSON served through the configured HTTP server.

## Edge Cases and Risks

- Invalid JSON must produce a visible, contributor-friendly error state.
- An empty `projects` array must not leave a blank dashboard.
- Missing optional `summary` values should not break card rendering.
- Missing required fields should render a sensible fallback such as “Not provided.”
- Long project names, owner names, and activity text must wrap without breaking the layout.
- Status and priority must remain understandable without color alone.
- `fetch()` may fail when opening the HTML directly from the filesystem; validation should use the launch configuration.
- Port `5500` may already be occupied; document this as a local environment limitation.
- Browser launch behavior may vary by installed VS Code extensions, so the launch configuration should be verified in the Codespace.
- The Python server must be stopped after manual validation to avoid leaving a background process running.

## Validation Expectations

### Static validation

- Confirm all four assigned files exist.
- Parse `app/project-data.json` with a JSON parser.
- Parse `.vscode/launch.json` with a JSON parser.
- Confirm `index.html` references both `styles.css` and `project-data.json`.
- Confirm `index.html` contains `Project Pulse` and `project-card`.
- Confirm the HTML includes `status`, `recentActivity`, and `priority` rendering logic.
- Confirm `styles.css` contains `.dashboard`, `.project-card`, `border-radius`, and `box-shadow`.
- Confirm every project record contains the required fields.

### Runtime validation

1. Select **Run Project Pulse Dashboard** in VS Code.
2. Confirm the server runs from `app/`.
3. Confirm the browser opens `/index.html`, not a directory listing.
4. Confirm multiple project cards appear.
5. Confirm each card shows name, owner, status, recent activity, priority, and summary.
6. Test the loading, empty-data, and JSON-error states where practical.
7. Resize the viewport to verify mobile and desktop layouts.
8. Check keyboard navigation, focus visibility, readable contrast, and non-color status/priority cues.
9. Stop the preview server after testing.

## Research Basis

Repository requirements and validation expectations were taken from:

- `.github/project-pulse-brief.md`
- `.github/agents/designer.agent.md`
- `.github/agents/coder.agent.md`
- `.github/steps/2-step.md`
- `.github/steps/3-step.md`
- `.github/workflows/2-step.yml`
- `.github/workflows/3-step.yml`

The launch approach follows the VS Code debugging configuration guidance for `serverReadyAction`, including matching server output and opening a formatted local URI.
