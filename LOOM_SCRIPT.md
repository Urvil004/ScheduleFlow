# Loom Demo Script — Work Order Schedule Timeline

**Target length:** 7–9 minutes  
**Recording setup:** Full browser window, screen + mic

---

## Intro (0:00 – 0:40)

> "Hi! I'm [Name], and this is my solution for the Naologic Work Order Schedule Timeline test. I'll walk through the full working application and then briefly show the code structure. Let's dive in."

Open browser to `http://localhost:4200`.

---

## 1. Overview of the Timeline (0:40 – 2:00)

**Say:**
> "When the app loads, you can see the main timeline. On the left is a fixed column of work centers — these are production lines and machines in our factory. On the right is the scrollable timeline grid."

**Do:**
- Point to the work center names
- Point to the timeline grid
- Point to the today indicator (vertical indigo line)
- Slowly scroll left and right on the timeline

> "The timeline automatically scrolls to center on today's date. You can see the current day indicator — the vertical line with the dot at the top."

---

## 2. Zoom Levels (2:00 – 3:15)

**Say:**
> "Let me show the three zoom levels."

**Do:**
- Click **Day** (default) → describe individual day columns, 60px wide
- Click **Week** → show week ranges in headers, wider columns
- Click **Month** → show month columns, proportional to number of days

> "Each zoom level recalculates the column widths and re-positions all bars. Notice how the bars jump to match the new scale — the positioning math converts dates to pixels."

- Click **Today** button → demonstrate scroll-to-today

---

## 3. Work Order Bars (3:15 – 4:00)

**Say:**
> "Each colored bar represents a work order. The bar's position and width are calculated from the start and end dates."

**Do:**
- Point to a bar → show name and status badge
- Hover over bars to show tooltip (title attribute)
- Point out all four status colors: Open (blue), In Progress (purple), Complete (green), Blocked (yellow)

---

## 4. Creating a Work Order (4:00 – 5:20)

**Say:**
> "To create a work order, I just click on any empty area in a row."

**Do:**
- Click empty area in "CNC Machine 1" row
- Panel slides in from the right

> "The panel slides in and pre-fills the start date based on where I clicked on the timeline. I'll fill in the rest."

- Type a name: "CNC-Maintenance-01"
- Change status to "In Progress"
- Adjust end date with datepicker
- Click **Create**

> "The work order appears immediately on the timeline."

---

## 5. Overlap Error Scenario (5:20 – 5:55)

**Say:**
> "The system prevents overlapping orders. Watch what happens if I try to add an order that conflicts with an existing one."

**Do:**
- Click on a row that already has an order
- Set dates that overlap with an existing order
- Click **Create**

> "An error banner appears: 'Work order overlaps with an existing order on this work center.' The order is not created. This protects the integrity of the schedule."

---

## 6. Editing a Work Order (5:55 – 6:40)

**Say:**
> "To edit, I click the three-dot menu on any bar."

**Do:**
- Hover a bar → three-dot button appears
- Click the three dots → dropdown with Edit / Delete
- Click **Edit**
- Panel opens with pre-filled data
- Change the name to something different
- Click **Save**

> "The bar updates instantly on the timeline."

---

## 7. Deleting a Work Order (6:40 – 7:00)

**Do:**
- Open three-dot menu on any bar
- Click **Delete**

> "The order is removed from the timeline immediately. Since we have localStorage persistence, this change survives a page refresh — let me show that."

- Refresh the browser → verify order is still gone

---

## 8. Code Walkthrough (7:00 – 8:30)

Switch to VS Code / file explorer.

> "Let me briefly walk through the code structure."

**Show:**
1. `src/app/services/timeline.service.ts`  
   > "All business logic lives here — the signal-based state, CRUD operations, overlap detection, and bar position calculations."

2. `src/app/utils/date-utils.ts`  
   > "Pure date utility functions — no side effects, easily testable."

3. `src/app/components/timeline/timeline.component.html`  
   > "The main template — Angular 17's @for and @if control flow, row click handler, and the scroll container."

4. `src/app/components/create-edit-panel/create-edit-panel.component.ts`  
   > "Reactive Form with a custom cross-field validator for date range, and mode-based create/edit behavior."

5. `src/app/data/sample-data.ts`  
   > "Hardcoded sample data — 5 work centers, 8 work orders across all 4 status types."

---

## Wrap Up (8:30 – 9:00)

> "That covers all the core requirements: timeline grid with three zoom levels, work order bars, create and edit panel with validation, overlap detection, and delete. Bonus features include localStorage persistence, smooth animations, keyboard navigation with Escape to close, and a Today button.
>
> The code is in the GitHub repo linked in my submission. Thanks for watching!"

---

## Tips for Recording

- Use a dark background in VS Code for contrast
- Keep browser zoom at 100%
- Slow down mouse movements
- Pause briefly after each action so viewers can follow
- Keep the total under 10 minutes
