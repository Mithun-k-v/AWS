# Design Document

## Overview

The Student Record Manager is a single-page, browser-based application built with plain HTML, CSS, and JavaScript (no frameworks or build tools). It allows educators to add, view, edit, delete, search, filter, and sort student records. Records are persisted in `localStorage` so data survives page refreshes.

The application is intentionally beginner-friendly: one HTML file, one CSS file, one JS file. All logic runs client-side with no backend.

---

## Architecture

The application follows a simple MVC-like separation within a single JS module:

```
index.html          – markup: form, search/filter controls, table shell
style.css           – responsive layout and visual styles
app.js              – all application logic (model, view, controller)
```

Data flow:

```
User Action
    │
    ▼
Controller (event handlers in app.js)
    │
    ├─► Validator  ──► Notification (error feedback)
    │
    ▼
Model (in-memory array + localStorage sync)
    │
    ▼
View (render / re-render table)
```

No external dependencies. The app is loaded by opening `index.html` directly in a browser.

### Module Breakdown

| Module | Responsibility |
|---|---|
| `Validator` | Input validation (empty fields, marks range, duplicate roll numbers) |
| `Model` | In-memory `records[]` array; CRUD operations; localStorage read/write |
| `View` | Renders the table, applies search/filter/sort, shows notifications |
| `Controller` | Wires DOM events to Model and View |

---

## Components and Interfaces

### Validator

```js
// Returns null on success, or an error message string on failure
validate(formData, records, editingRollNumber = null): string | null
```

Checks (in order):
1. No empty fields
2. Each marks value is numeric and in [0, 100]
3. Roll number is not already in `records` (skip check if it matches `editingRollNumber`)

### Model

```js
getRecords(): Student[]
addRecord(student: Student): void
updateRecord(rollNumber: string, updated: Student): void
deleteRecord(rollNumber: string): void
loadFromStorage(): void
saveToStorage(): void
```

### View

```js
renderTable(records: Student[]): void
applyFilters(): void          // reads search/filter/sort state, calls renderTable
showNotification(message: string, type: 'success' | 'error'): void
populateForm(student: Student): void
clearForm(): void
```

### Controller

Registers event listeners on:
- Form submit
- Edit / Delete buttons (delegated on table body)
- Search input (`input` event)
- Filter select (`change` event)
- Sortable column headers (`click` event)

---

## Data Models

### Student

```js
{
  name: string,          // non-empty, trimmed
  rollNumber: string,    // unique, non-empty, trimmed
  subjects: [
    { name: string, marks: number }  // marks ∈ [0, 100]
  ],
  total: number,         // sum of all marks (computed)
  average: number        // total / subjects.length, rounded to 2 dp (computed)
}
```

### Application State (in-memory, not persisted)

```js
{
  records: Student[],       // source of truth
  editingRollNumber: string | null,  // null = add mode, string = edit mode
  sortColumn: 'name' | 'average' | null,
  sortDirection: 'asc' | 'desc'
}
```

### localStorage Schema

Key: `"studentRecords"`  
Value: JSON-serialized `Student[]`

```json
[
  {
    "name": "Alice",
    "rollNumber": "R001",
    "subjects": [
      { "name": "Math", "marks": 85 },
      { "name": "Science", "marks": 90 }
    ],
    "total": 175,
    "average": 87.50
  }
]
```

---


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Empty field validation rejects and reports

*For any* form submission where one or more required fields (name, roll number, or any subject marks) are empty, the Validator SHALL reject the submission and return an error message that identifies the missing field.

**Validates: Requirements 1.2, 1.3**

---

### Property 2: Valid submission adds record

*For any* form data where all fields are non-empty, all marks are numeric and in [0, 100], and the roll number does not already exist in the records list, submitting the form SHALL result in the new student appearing in the records list.

**Validates: Requirements 1.4**

---

### Property 3: Form is cleared after successful add

*For any* valid student submission, after the record is successfully added, all form input fields SHALL be empty.

**Validates: Requirements 1.6**

---

### Property 4: Duplicate roll number is rejected

*For any* records list containing a student with roll number R, attempting to add or update a different student with the same roll number R SHALL be rejected by the Validator with an error message, and the records list SHALL remain unchanged.

**Validates: Requirements 2.1, 2.2, 2.3**

---

### Property 5: Invalid marks are rejected

*For any* form submission where at least one marks value is non-numeric or outside [0, 100], the Validator SHALL reject the submission with an error message identifying the invalid field, and no record SHALL be added or updated.

**Validates: Requirements 3.1, 3.2, 3.3**

---

### Property 6: Table renders all required fields

*For any* student record, the rendered table row SHALL contain the student's name, roll number, marks for each subject, total marks, average marks, and action buttons (Edit and Delete).

**Validates: Requirements 4.1, 7.3**

---

### Property 7: Storage round-trip preserves all records

*For any* sequence of add, update, and delete operations, writing the records array to localStorage and then reading it back SHALL produce an array equal to the current in-memory records array.

**Validates: Requirements 4.2, 11.1, 11.2**

---

### Property 8: Edit mode populates form and allows same roll number

*For any* student record in the list, entering edit mode for that record SHALL populate the form with that record's data, and submitting the form with the same roll number SHALL not be treated as a duplicate.

**Validates: Requirements 5.1, 5.5**

---

### Property 9: Edit updates record in list and storage

*For any* valid edited student record, submitting the edit SHALL replace the old record in the in-memory list and in localStorage with the updated data.

**Validates: Requirements 5.3**

---

### Property 10: Delete removes record from list and storage

*For any* student record in the list, deleting it SHALL remove it from the in-memory records array and from localStorage, so that neither the table nor a subsequent storage read contains that record.

**Validates: Requirements 6.1**

---

### Property 11: Success notification shown on CRUD operations

*For any* successful add, update, or delete operation, the Application SHALL display a success notification.

**Validates: Requirements 1.5, 5.4, 6.2**

---

### Property 12: Total marks calculation is correct

*For any* student with N subjects each having marks m₁…mₙ, the computed total SHALL equal m₁ + m₂ + … + mₙ.

**Validates: Requirements 7.1**

---

### Property 13: Average marks calculation is correct

*For any* student with N subjects and total marks T, the computed average SHALL equal T / N rounded to two decimal places.

**Validates: Requirements 7.2**

---

### Property 14: Search filters records correctly

*For any* search string S and records list, the filtered result SHALL contain exactly those records whose name or roll number contains S (case-insensitive), and when S is empty the full records list SHALL be returned.

**Validates: Requirements 8.2, 8.3**

---

### Property 15: Pass/Fail filter correctness

*For any* records list, filtering by "Passed" SHALL return only records with average >= 40, filtering by "Failed" SHALL return only records with average < 40, and filtering by "All" SHALL return all records.

**Validates: Requirements 9.2, 9.3, 9.4**

---

### Property 16: Sort produces ordered output

*For any* records list, sorting ascending by a column SHALL produce a non-decreasing sequence by that column's value, and sorting descending SHALL produce a non-increasing sequence. Sorting ascending then descending SHALL produce the reverse of the ascending result.

**Validates: Requirements 10.2, 10.3**

---

## Error Handling

| Scenario | Handling |
|---|---|
| Empty required field | Validator returns descriptive error; notification shown; form not cleared |
| Marks out of range or non-numeric | Validator returns error identifying the subject field; record not saved |
| Duplicate roll number on add | Validator returns error; record not added |
| Duplicate roll number on edit (different record) | Validator returns error; record not updated |
| localStorage unavailable (e.g. private browsing quota) | Wrap `localStorage.setItem` in try/catch; show error notification; app continues in-memory |
| localStorage contains malformed JSON | Catch JSON.parse error; initialize with empty array; optionally clear the bad key |
| No records in storage on load | Initialize `records = []`; table shows empty-state message |

All user-facing errors are surfaced via the Notification component. Errors are never silently swallowed.

---

## Testing Strategy

### Dual Testing Approach

Both unit tests and property-based tests are required. They are complementary:

- **Unit tests** cover specific examples, edge cases, and integration points (e.g. empty storage on load, the DOM structure of the rendered table).
- **Property-based tests** verify universal correctness across randomly generated inputs (e.g. marks calculation, search filtering, sort ordering).

### Property-Based Testing Library

Use **[fast-check](https://github.com/dubzzz/fast-check)** (JavaScript). It integrates with any test runner (Jest, Vitest) and supports arbitrary generators for strings, numbers, and arrays.

Each property test MUST run a minimum of **100 iterations**.

Each property test MUST include a comment tag in the format:
```
// Feature: student-record-manager, Property N: <property_text>
```

### Unit Tests

Focus on:
- DOM structure: form fields present (Req 1.1), search input present (Req 8.1), filter control present (Req 9.1), sortable headers present (Req 10.1)
- Empty-state message when records array is empty (Req 4.3)
- Empty storage initializes to `[]` (Req 11.3 edge case)
- Notification appears and auto-dismisses

### Property-Based Tests

Each correctness property maps to exactly one property-based test:

| Test | Property | fast-check Arbitraries |
|---|---|---|
| Empty field validation | Property 1 | `fc.record` with one field set to empty string |
| Valid submission adds record | Property 2 | `fc.record` with valid name, rollNumber, marks array |
| Form cleared after add | Property 3 | Same as Property 2 |
| Duplicate roll number rejected | Property 4 | Generate records list + duplicate roll number |
| Invalid marks rejected | Property 5 | `fc.oneof(fc.string(), fc.integer({min:101}), fc.integer({max:-1}))` |
| Table renders all fields | Property 6 | `fc.record` for a valid student |
| Storage round-trip | Property 7 | `fc.array` of valid students |
| Edit mode populates + allows same roll | Property 8 | Pick random record from generated list |
| Edit updates record | Property 9 | Generate list, pick one, generate updated data |
| Delete removes record | Property 10 | Generate list, pick one to delete |
| Success notification on CRUD | Property 11 | Valid student for add/update/delete |
| Total marks calculation | Property 12 | `fc.array(fc.integer({min:0, max:100}), {minLength:1})` |
| Average marks calculation | Property 13 | Same as Property 12 |
| Search filter correctness | Property 14 | `fc.array` of students + `fc.string` search query |
| Pass/Fail filter correctness | Property 15 | `fc.array` of students with varying averages |
| Sort ordering | Property 16 | `fc.array` of students (min 2) |
