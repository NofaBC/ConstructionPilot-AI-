# ConstructionPilot AI™ — Front-End Working Prototype

**Your AI Project Coordinator for Construction Operations**

Plan projects, coordinate crews, track materials, manage risks, monitor costs, and communicate with clients from one intelligent construction command center.

---

## Overview

ConstructionPilot AI™ is a fully functional, standalone front-end prototype designed for small and midsize general contractors, construction companies, project managers, and field supervisors. It simulates an AI-powered construction operations command center with a professional enterprise-grade interface.

This prototype is built as a single `index.html` file that works entirely in your browser. All data is stored locally using `localStorage`, so you can immediately test, demonstrate, or customize the application without any backend infrastructure.

---

## Features

### Core Modules

- **Dashboard** – Executive overview with summary cards (active projects, risks, RFIs, safety alerts, material delays, budget variance), a project health panel, an AI risk summary with actionable alerts, and interactive charts (project completion, budget vs. actual, labor hours, cost distribution).

- **Projects** – Manage projects in card or table view. Add, edit, delete, filter, search, and sort projects. Click into a project detail view with tabs for Overview, Timeline, Budget, Crew, Materials, Safety, Documents, Daily Reports, and Client Updates.

- **Schedule** – Construction timeline and task management with today/week/milestone views. Manage tasks (add, edit, delete, mark complete), filter by project, trade, or status. Run a "Schedule Analysis" to detect conflicts, overdue tasks, dependency issues, and crew overallocation.

- **Crew Coordination** – Manage crew members and subcontractors with trade, company, project assignment, availability, certification, hours, and overtime risk tracking. Filter by trade and availability. Receive AI-generated staffing recommendations.

- **Materials** – Track material orders, suppliers, quantities, order status, delivery dates, installation dates, costs, and risk levels. Filter by project and status. Mark materials as received. Get material intelligence warnings for delayed deliveries or low inventory.

- **Safety** – Safety dashboard with incident logging, near-miss reporting, toolbox talks, and corrective actions. Filter by project, severity, and status. Track safety scores and days without incident.

- **Cost Monitor** – Financial tracking with original budget, change orders, actual spend, committed cost, and forecasted final cost. Break costs down by labor, materials, equipment, subcontractors, permits, insurance, and more. Add expenses, change orders, and get cost intelligence alerts.

- **Documents** – Simulated document management for contracts, blueprints, specifications, RFIs, change orders, permits, inspection reports, and more. Add, categorize, search, filter, and manage document status.

- **Daily Reports** – Create detailed field reports with weather, crew count, work completed/planned, delays, safety observations, materials received, equipment used, visitors, and notes. Edit, delete, and generate AI summaries from report data.

- **Client Updates** – Generate professional client updates from current project data, edit, mark as sent, copy to clipboard, and maintain a history of communications.

- **AI Project Coordinator** – A built-in chat-based assistant that uses JavaScript logic and your project data to answer natural language questions (e.g., "What projects are at risk?", "Which materials are delayed?", "What should I focus on today?", "Summarize the Riverside project"). No external API required.

- **Reports** – Generate and export (print or CSV) executive summaries, schedule reports, cost reports, crew reports, safety reports, and materials reports.

- **Notifications** – A working notification center with alerts for schedule conflicts, material delays, safety issues, pending approvals, budget risks, upcoming inspections, and more. Mark as read, delete, and filter by category.

- **Settings** – Reset demo data, clear all data, export application data as JSON, and import previously exported JSON data.

---

## Technology Stack

- **HTML5** – Semantic markup
- **CSS3** – Custom properties, flexbox, grid, responsive design, animations
- **Vanilla JavaScript (ES6)** – All application logic, data management, DOM manipulation
- **Chart.js** – Interactive charts (loaded via CDN)
- **Font Awesome** – Icon library (loaded via CDN)
- **localStorage** – Client-side data persistence

No build tools, package managers, backend, or external databases are required.

---

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge, Safari, etc.)
- Internet connection (only for loading CDN assets on first run)

### Installation

1.  Download the `index.html` file.
2.  Double-click the file to open it in your web browser.
3.  The application loads with pre-populated demo data.

That's it. No server, no installation, no dependencies to install.

---

## Data Management

All data is automatically saved to your browser's `localStorage` under the key `constructionPilotState`.

### Included Demo Data

Three sample projects are preloaded:

1.  **Riverside Medical Office Renovation** – Commercial renovation (Rockville, MD) – At Risk – 62% complete
2.  **Oakwood Custom Residence** – Residential construction (Potomac, MD) – On Track – 38% complete
3.  **Harbor Point Retail Center** – Commercial construction (Baltimore, MD) – Delayed – 79% complete

Each project includes realistic tasks, crew members, materials, safety records, expenses, change orders, daily reports, client updates, and documents.

### Data Operations

- **Reset Demo Data** – Restores the original sample data.
- **Clear All Data** – Removes all data from `localStorage`.
- **Export Data** – Downloads all application data as a `.json` file.
- **Import Data** – Uploads a previously exported `.json` file to restore your data.

---

## Usage Guide

### Navigation

- Use the **left sidebar** to switch between modules (Dashboard, Projects, Schedule, Crews, Materials, Safety, Costs, Documents, Daily Reports, Client Updates, AI Coordinator, Reports, Settings).
- The sidebar is **collapsible** on desktop and automatically collapses on mobile.
- On smaller screens, tap the hamburger icon to open the sidebar.

### Key Interactions

- **Dashboard Cards** – Click on summary cards to navigate to their related module (e.g., click "Projects At Risk" to go to the Projects view).
- **AI Risk Alerts** – Each alert includes buttons to mark as resolved, assign, change priority, or open details.
- **Forms and Modals** – All add/edit actions open professional modal dialogs with validation and success/error messages.
- **Filters** – Most modules have filter bars to narrow down data by project, status, trade, category, etc.
- **Charts** – Charts update automatically when you switch projects using the project selector in the header.

### AI Coordinator

Type questions into the chat interface or click one of the suggested prompts. The AI responds using the application's actual demo data. Examples:

- "What projects are at risk?"
- "Which materials are delayed?"
- "What should I focus on today?"
- "Are any projects over budget?"
- "Which inspections are coming up?"
- "What safety issues are open?"
- "Which crews are overloaded?"
- "Summarize the Riverside project"
- "What client approvals are pending?"
- "Show schedule conflicts"

### Reports

Select a report type from the Reports module. A preview will appear with options to **Print** or **Export CSV**. The CSV export includes relevant data for the selected report.

---

## Responsive Design

The interface is fully responsive and works on:

- Desktop and laptop screens (primary design target)
- Tablets (landscape and portrait)
- Mobile phones

On smaller screens:
- The sidebar collapses into a mobile drawer
- Dashboard cards stack vertically
- Tables become horizontally scrollable
- Primary actions remain visible and accessible
- All major functionality is preserved

---

## Accessibility

The prototype follows accessibility best practices, including:
- Semantic HTML5 elements
- Proper form labels and ARIA attributes
- Visible focus states for keyboard navigation
- Sufficient color contrast
- Keyboard-friendly controls (e.g., Escape to close modals)

---

## Limitations & Disclaimer

> **Important:** This is a **front-end demonstration prototype**.
>
> - All AI insights, project records, cost information, safety alerts, and operational recommendations are **simulated** using JavaScript logic and predefined templates.
> - The AI does not connect to any external model or API.
> - The prototype uses `localStorage` for data persistence, which is limited to a single browser and device.
> - No real construction data should be entered into this prototype.
> - All simulated data and recommendations must be **independently verified** before use in actual construction operations.

---

## Customization

### Replacing Demo Data

You can modify the default data by editing the `DEFAULT_*` arrays in the `<script>` section of `index.html`:

- `DEFAULT_PROJECTS`
- `DEFAULT_TASKS`
- `DEFAULT_CREW`
- `DEFAULT_MATERIALS`
- `DEFAULT_SAFETY`
- `DEFAULT_EXPENSES`
- `DEFAULT_CHANGE_ORDERS`
- `DEFAULT_DAILY_REPORTS`
- `DEFAULT_CLIENT_UPDATES`
- `DEFAULT_DOCUMENTS`
- `DEFAULT_NOTIFICATIONS`

### Extending AI Responses

The AI logic is handled in the `generateAIResponse()` function. You can add new keyword-detection patterns and custom response templates to extend the coordinator's capabilities.

### Styling

The CSS uses custom properties (CSS variables) for theming. You can adjust colors, spacing, and sizing by modifying the `:root` variables at the top of the `<style>` block.

---

## Credits

**ConstructionPilot AI™**

Built by **NOFA AI Factory™**

---

## License

This prototype is provided for demonstration and evaluation purposes only. It is not licensed for commercial deployment or production use without explicit permission from the author.

---

## Support

For questions, feedback, or customization inquiries, please contact the development team through the official channels provided by NOFA AI Factory™.

---

*Version 1.0 – Built with ❤️ for construction professionals.*
