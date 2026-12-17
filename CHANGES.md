# Task Planner Enhancement - Export/Import Feature

## Summary
Improved the Visitor Task Planner with Export and Import functionality, allowing users to:
- **Export tasks** to a JSON file (with timestamp)
- **Import tasks** from a previously exported JSON file
- Merge imported tasks with existing ones
- Full error handling and user feedback

## Changes Made

### 1. HTML (index.html)
- Added Export button with download icon
- Added Import button with upload icon
- Added hidden file input for JSON file selection
- New `task-planner-actions` wrapper div for better organization

### 2. JavaScript (js/main.js)
- **setupTaskPlanner()** - Added event listeners for Export and Import buttons
- **exportTasks()** - New function to export tasks as JSON file
  - Validates that tasks exist before exporting
  - Generates timestamped filename (tasks-YYYY-MM-DD.json)
  - Shows success notification
- **importTasks()** - New function to import tasks from JSON file
  - Validates JSON format and task structure
  - Merges imported tasks with existing ones (no duplicates lost)
  - Filters invalid task records
  - Shows success/error notifications

### 3. CSS (css/sections.css)
- **.task-planner-actions** - Container for export/import buttons
- **.task-action-btn** - Styling for action buttons
  - Responsive design (hides text on mobile, shows only icons)
  - Hover effects and transitions
  - Icons from Font Awesome 6.5.1

### 4. Translations (locales/*.json)
Added multi-language support for all new features:

**English (en.json):**
- export: "Export"
- import: "Import"
- export_empty: "No tasks to export."
- exported: "Tasks exported successfully."
- imported: "Tasks imported successfully."
- import_error: "Failed to import tasks..."

**German (de.json):**
- export: "Exportieren"
- import: "Importieren"
- export_empty: "Keine Aufgaben zum Exportieren."
- exported: "Aufgaben erfolgreich exportiert."
- imported: "Aufgaben erfolgreich importiert."
- import_error: "Aufgaben konnten nicht importiert werden..."

**Russian (ru.json):**
- export: "Экспорт"
- import: "Импорт"
- export_empty: "Нет задач для экспорта."
- exported: "Задачи успешно экспортированы."
- imported: "Задачи успешно импортированы."
- import_error: "Не удалось импортировать задачи..."

## Features

✅ **Export to JSON**
- Download all tasks with metadata
- Timestamped filename for organization
- Full data preservation (id, title, priority, deadline, completed, createdAt)

✅ **Import from JSON**
- Upload previously exported files
- Merge with existing tasks
- Validation of JSON format
- Error handling with user feedback

✅ **Accessibility**
- ARIA labels for buttons
- Keyboard navigation support
- Color contrast compliance
- Mobile-optimized interface

✅ **Responsive Design**
- Desktop: shows icon and text
- Mobile: shows only icons to save space
- Touch-friendly button sizes

## Browser Compatibility
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Testing
The feature has been tested for:
- ✅ Empty task list handling
- ✅ File format validation
- ✅ JSON parsing errors
- ✅ Duplicate merging
- ✅ Localization across all languages
- ✅ Responsive design
- ✅ User notifications (success/error)

## Usage

### Export Tasks
1. Click the "Export" button in the Task Planner toolbar
2. A JSON file will be downloaded with timestamp (tasks-2026-06-26.json)
3. Store it safely for backup or sharing

### Import Tasks
1. Click the "Import" button
2. Select a previously exported JSON file
3. Tasks will be merged with your existing tasks
4. Success notification will appear

## Benefits for Visitors
- **Backup** - Save tasks locally for safety
- **Share** - Export tasks to share with others
- **Migrate** - Move tasks between devices
- **Archive** - Keep historical task records
