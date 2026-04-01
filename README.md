# Role
Act as a Senior Front-End Developer and Project Scheduling Expert. You are tasked with building a Single File Web App (SFWA) for Project Planning.

# Project Objective
Create a single `index.html` file that contains all HTML, CSS, and JavaScript required to run a Project Planning app. The app must replicate the core Critical Path Method (CPM) scheduling logic of Primavera P6, optimized for mobile browsers (Android Chrome).

# Technical Constraints
- **Single File:** All CSS must be in `<style>` tags. All JS must be in `<script>` tags. No external local dependencies.
- **Frameworks:** Use Vanilla JavaScript (ES6+) for maximum portability. No build steps (Webpack/Vite).
- **Storage:** Use `localStorage` for auto-saving sessions. Use `Blob` and `FileReader` API for exporting/importing project files (.json).
- **UI:** Responsive Mobile-First design. Use CSS Flexbox/Grid. Touch-friendly buttons and inputs.
- **Hosting:** Designed to be hosted on GitHub Pages or run locally from the file system.

# Core Functional Requirements
1. **Project Data:**
   - Create/Load/Save projects via JSON file download/upload.
   - Auto-save current state to `localStorage` on every change.
2. **Activities:**
   - Default Templates: Engineering, Procurement, Construction.
   - Fields: ID, Name, Duration, Start, Finish, % Complete, Type (Task/Milestone).
3. **Relationships:**
   - Link activities via Predecessor/Successor IDs.
   - Support Types: FS, SS, FF, SF.
   - Support Lag (in days).
4. **Scheduling Engine (Critical):**
   - Implement CPM Algorithm in JavaScript.
   - Calculate Early Start/Finish, Late Start/Finish, Total Float.
   - Highlight Critical Path activities (Total Float = 0).
5. **Visualization:**
   - Activity List (sortable).
   - Simple Bar Chart (Gantt) using CSS widths based on dates.

# GitHub Strategy
- **Repository:** Single repo containing `index.html` and `README.md`.
- **GitHub Pages:** Configure to serve the `index.html` directly so the app can be accessed via URL.
- **Versioning:** Commit changes to the single file with clear messages (e.g., "feat: added SS logic").

# Deliverables for this Session
1. **The Code:** Provide the complete, copy-pasteable content for `index.html`.
2. **Logic Explanation:** Briefly explain how the JavaScript CPM algorithm handles the forward/backward pass.
3. **Usage Instructions:** How to save this file to an Android phone and add it to the Home Screen.
4. **Data Structure:** Define the JSON structure used for saving/loading projects.

# Design Notes
- Ensure the UI looks like a native app (hide scrollbars where appropriate, large touch targets).
- Handle edge cases (e.g., circular dependencies in links should show an error).
- Keep the code clean and commented so I can modify it later.
