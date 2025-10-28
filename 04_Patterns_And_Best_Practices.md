# Patterns and Best Practices

**Development Patterns, Performance Optimization, and Code Organization**

---

## Table of Contents

- [Common Plugin Patterns](#common-plugin-patterns)
- [Code Organization](#code-organization)
- [Performance Optimization](#performance-optimization)
- [Error Handling Strategies](#error-handling-strategies)
- [Testing Approaches](#testing-approaches)
- [Design Principles](#design-principles)

---

## Common Plugin Patterns

### Pattern 1: Simple Processing

Basic pattern for processing score elements:

```manuscript
Run() {
    // 1. Get score and validate
    score = Sibelius.ActiveScore;
    if (score = null) {
        Sibelius.MessageBox("Please open a score first!");
        return;
    }

    // 2. Process
    for each NoteRest n in score {
        // Do something with each note
    }

    // 3. Report results
    Sibelius.MessageBox("Processing complete!");
}
```

---

### Pattern 2: Selection-Based Processing

Process only selected items:

```manuscript
Run() {
    score = Sibelius.ActiveScore;
    if (score = null) {
        Sibelius.MessageBox("Please open a score!");
        return;
    }

    selection = score.Selection;
    if (not selection.IsPassage) {
        Sibelius.MessageBox("Please make a passage selection!");
        return;
    }

    count = 0;
    for each NoteRest n in selection {
        // Process selected notes
        count = count + 1;
    }

    Sibelius.MessageBox("Processed " & count & " items");
}
```

---

### Pattern 3: Dialog-Based Configuration

Get user input before processing:

```manuscript
Run() {
    // Show dialog to get configuration
    result = Sibelius.ShowDialog("ConfigDialog", Self);

    if (not result) {
        return;  // User cancelled
    }

    // Use dialog values (stored in Data variables)
    score = Sibelius.ActiveScore;

    for each NoteRest n in score {
        // Use userChoice, userValue, etc. from dialog
    }

    Sibelius.MessageBox("Complete!");
}
```

---

### Pattern 4: Collect and Process

Avoid modifying while iterating:

```manuscript
Run() {
    score = Sibelius.ActiveScore;

    // Phase 1: Collect items
    items = CreateSparseArray();
    for each NoteRest n in score {
        if (MeetsCondition(n)) {
            items.Push(n);
        }
    }

    // Phase 2: Process collected items
    for i = 0 to items.Length {
        n = items[i];
        // Safe to add/remove objects now
        ProcessItem(n);
    }

    Sibelius.MessageBox("Processed " & items.Length & " items");
}

MeetsCondition(n) {
    return (n.NoteCount > 0);
}

ProcessItem(n) {
    // Do something with n
}
```

---

### Pattern 5: Progressive Processing

Process in stages with feedback:

```manuscript
Run() {
    score = Sibelius.ActiveScore;

    // Stage 1: Count
    count = CountItems(score);
    trace("Found " & count & " items");

    // Stage 2: Collect
    items = CollectItems(score);
    trace("Collected " & items.Length & " items");

    // Stage 3: Process
    ProcessItems(items);
    trace("Processing complete");

    Sibelius.MessageBox("Processed " & items.Length & " of " & count & " items");
}

CountItems(score) {
    count = 0;
    for each NoteRest n in score {
        count = count + 1;
    }
    return count;
}

CollectItems(score) {
    items = CreateSparseArray();
    for each NoteRest n in score {
        if (n.NoteCount > 0) {
            items.Push(n);
        }
    }
    return items;
}

ProcessItems(items) {
    for i = 0 to items.Length {
        // Process each item
    }
}
```

---

## Code Organization

### Method Decomposition

Break large plugins into smaller methods:

**Bad:**
```manuscript
Run() {
    // 200 lines of code all in one method
    score = Sibelius.ActiveScore;
    // ... lots of code ...
    // ... even more code ...
    // ... still more code ...
}
```

**Good:**
```manuscript
Run() {
    score = Sibelius.ActiveScore;
    if (not ValidateScore(score)) {
        return;
    }

    items = CollectItems(score);
    ProcessItems(items);
    ReportResults(items);
}

ValidateScore(score) {
    if (score = null) {
        Sibelius.MessageBox("Please open a score!");
        return False;
    }
    return True;
}

CollectItems(score) {
    items = CreateSparseArray();
    // ... collection logic ...
    return items;
}

ProcessItems(items) {
    // ... processing logic ...
}

ReportResults(items) {
    Sibelius.MessageBox("Processed " & items.Length & " items");
}
```

---

### Naming Conventions

Use clear, descriptive names:

**Bad:**
```manuscript
s = Sibelius.ActiveScore;
x = s.NthStaff(1);
y = x.NthBar(1);
z = y.NthBarObject(0);
```

**Good:**
```manuscript
score = Sibelius.ActiveScore;
staff = score.NthStaff(1);
bar = staff.NthBar(1);
firstObject = bar.NthBarObject(0);
```

**Conventions:**
- Use descriptive names: `noteCount` not `nc`
- Use camelCase: `myVariable` not `myvariable`
- Boolean variables: `isValid`, `hasSelection`
- Counters: `i`, `j`, `k` for simple loops
- Arrays: plural names `notes`, `items`, `bars`

---

### Constants

Define constants at the top of methods:

```manuscript
Run() {
    // Constants
    MAX_PITCH = 84;       // C6
    MIN_PITCH = 36;       // C2
    DEFAULT_STYLE = "Technique";

    score = Sibelius.ActiveScore;

    for each NoteRest n in score {
        for each note in n {
            if (note.Pitch > MAX_PITCH) {
                // Note too high
            }
            if (note.Pitch < MIN_PITCH) {
                // Note too low
            }
        }
    }
}
```

---

### Comments

Comment WHY, not WHAT:

**Bad:**
```manuscript
// Add 12 to pitch
note.Pitch = note.Pitch + 12;
```

**Good:**
```manuscript
// Transpose up one octave
note.Pitch = note.Pitch + 12;
```

**Comment structure:**
```manuscript
Run() {
    // Purpose: Process all notes in the score and transpose them
    // Input: Active score
    // Output: None (modifies score)

    score = Sibelius.ActiveScore;

    // Validate score exists
    if (score = null) {
        Sibelius.MessageBox("No score open!");
        return;
    }

    // Process each note in chronological order
    for each NoteRest n in score {
        // Transpose up an octave (12 semitones)
        for each note in n {
            note.Pitch = note.Pitch + 12;
        }
    }
}
```

---

## Performance Optimization

### Minimize Message Boxes

**Slow:**
```manuscript
for i = 1 to 100 {
    Sibelius.MessageBox("Processing " & i);  // 100 dialogs!
}
```

**Fast:**
```manuscript
// Collect messages
messages = "";
for i = 1 to 100 {
    messages = messages & "Processing " & i & "\n";
}
// Show once
Sibelius.MessageBox(messages);

// Or use trace for debugging
for i = 1 to 100 {
    trace("Processing " & i);
}
```

---

### Cache Repeated Access

**Slow:**
```manuscript
for i = 1 to 100 {
    staff = score.NthStaff(1);  // Gets same staff 100 times!
    // Process staff
}
```

**Fast:**
```manuscript
staff = score.NthStaff(1);  // Get once
for i = 1 to 100 {
    // Use cached staff
}
```

---

### Use Type Specifiers

**Slower:**
```manuscript
for each staff in score {
    for each bar in staff {
        for each NoteRest n in bar {
            // Process
        }
    }
}
```

**Faster:**
```manuscript
for each NoteRest n in score {
    // Same result, more efficient
}
```

---

### Avoid Unnecessary Calculations

**Slow:**
```manuscript
for i = 1 to score.StaffCount + 1 {
    for j = 1 to staff.BarCount + 1 {  // Recalculates every iteration!
        bar = staff.NthBar(j);
    }
}
```

**Fast:**
```manuscript
staffCount = score.StaffCount;
for i = 1 to staffCount + 1 {
    staff = score.NthStaff(i);
    barCount = staff.BarCount;  // Calculate once per staff
    for j = 1 to barCount + 1 {
        bar = staff.NthBar(j);
    }
}
```

---

### Batch Operations

When possible, batch operations:

```manuscript
// Process all at once instead of one-by-one
for each NoteRest n in score {
    n.AddNote(60);  // More efficient than individual operations
}
```

---

## Error Handling Strategies

### Defensive Programming

Always check preconditions:

```manuscript
Run() {
    // Check score exists
    score = Sibelius.ActiveScore;
    if (score = null) {
        Sibelius.MessageBox("Please open a score!");
        return;
    }

    // Check score has staves
    if (score.StaffCount = 0) {
        Sibelius.MessageBox("Score has no staves!");
        return;
    }

    // Check selection if needed
    selection = score.Selection;
    if (requiresSelection and not selection.IsPassage) {
        Sibelius.MessageBox("Please make a selection!");
        return;
    }

    // Now safe to process
    Process(score);
}
```

---

### Validate User Input

From dialogs:

```manuscript
Run() {
    result = Sibelius.ShowDialog("MyDialog", Self);

    if (not result) {
        return;  // User cancelled
    }

    // Validate input
    if (userValue < 1 or userValue > 100) {
        Sibelius.MessageBox("Value must be between 1 and 100!");
        return;
    }

    if (userName = "") {
        Sibelius.MessageBox("Name cannot be empty!");
        return;
    }

    // Input is valid, proceed
    Process(userValue, userName);
}
```

---

### Fail Gracefully

Don't crash - report errors clearly:

```manuscript
ProcessStaff(staffNum) {
    score = Sibelius.ActiveScore;

    if (staffNum < 1 or staffNum > score.StaffCount) {
        Sibelius.MessageBox("Invalid staff number: " & staffNum);
        return False;
    }

    staff = score.NthStaff(staffNum);
    if (staff = null) {
        Sibelius.MessageBox("Could not access staff " & staffNum);
        return False;
    }

    // Process staff
    return True;
}
```

---

### Use Validation During Development

```manuscript
Run() {
    // ONLY during development!
    ValidationChecking(True);

    // Your code here

    // Remember to disable for release
    ValidationChecking(False);
}
```

---

## Testing Approaches

### Unit Testing Pattern

Test individual functions:

```manuscript
Run() {
    if (debugMode) {
        RunTests();
    } else {
        MainProgram();
    }
}

RunTests() {
    trace("=== Running Tests ===");

    TestTranspose();
    TestValidation();
    TestCollection();

    trace("=== Tests Complete ===");
}

TestTranspose() {
    trace("Test: Transpose");
    // Create test data
    // Run function
    // Check results
    trace("Test: Transpose - PASS");
}

MainProgram() {
    // Main plugin code
}
```

---

### Test Data Preparation

Create simple test scores:

**Simple Test Score:**
- 1 staff (Flute)
- 4 bars
- Simple quarter note scale
- No complications

**Medium Test Score:**
- 4 staves (SATB)
- 16 bars
- Mix of rhythms
- Some text, dynamics

**Complex Test Score:**
- Full orchestral score
- Real music
- All edge cases

---

### Test-Driven Development

1. Write test first
2. Write code to pass test
3. Refactor

```manuscript
// 1. Write test
TestCountNotes() {
    // Should return 8 notes
    expected = 8;
    actual = CountNotesInBar(testBar);

    if (actual = expected) {
        trace("TestCountNotes - PASS");
    } else {
        trace("TestCountNotes - FAIL: Expected " & expected & " got " & actual);
    }
}

// 2. Write code
CountNotesInBar(bar) {
    count = 0;
    for each NoteRest n in bar {
        count = count + n.NoteCount;
    }
    return count;
}

// 3. Refactor as needed
```

---

### Incremental Testing

Test after each small change:

1. Write 5-10 lines
2. Run plugin
3. Verify it works
4. Add more code
5. Repeat

**Don't** write 100 lines then test!

---

## Design Principles

### Keep It Simple

Start with the simplest solution:

```manuscript
// Simple is often better
for each NoteRest n in score {
    n.AddNote(60);
}

// Don't overcomplicate
for each staff in score {
    for each bar in staff {
        for each NoteRest n in bar {
            if (n.Type = "NoteRest") {
                if (n.NoteCount >= 0) {
                    n.AddNote(60);
                }
            }
        }
    }
}
```

---

### Single Responsibility

Each method should do one thing:

```manuscript
// Good - clear responsibilities
ValidateScore() { ... }
CollectNotes() { ... }
ProcessNotes() { ... }
ReportResults() { ... }

// Bad - does everything
DoEverything() {
    // Validate
    // Collect
    // Process
    // Report
}
```

---

### DRY (Don't Repeat Yourself)

Extract repeated code into methods:

**Bad:**
```manuscript
// Repeated code
staff1 = score.NthStaff(1);
for each bar in staff1 {
    bar.AddText(0, "mf", "Expression");
}

staff2 = score.NthStaff(2);
for each bar in staff2 {
    bar.AddText(0, "mf", "Expression");
}
```

**Good:**
```manuscript
AddDynamicsToStaff(score, staffNum, dynamic) {
    staff = score.NthStaff(staffNum);
    for each bar in staff {
        bar.AddText(0, dynamic, "Expression");
    }
}

// Use it
AddDynamicsToStaff(score, 1, "mf");
AddDynamicsToStaff(score, 2, "mf");
```

---

### Early Return

Return early for error conditions:

**Bad:**
```manuscript
Run() {
    score = Sibelius.ActiveScore;
    if (score != null) {
        if (score.StaffCount > 0) {
            if (selection.IsPassage) {
                // Deep nesting!
                // Main code here
            }
        }
    }
}
```

**Good:**
```manuscript
Run() {
    score = Sibelius.ActiveScore;
    if (score = null) {
        return;
    }

    if (score.StaffCount = 0) {
        return;
    }

    if (not selection.IsPassage) {
        return;
    }

    // Main code here - no nesting!
}
```

---

### Configuration Over Code

Use Data variables for configuration:

```manuscript
// In Data section
_Data
{
    defaultDynamic = "mf";
    defaultTempo = "Allegro";
    maxPitch = 84;
}

// In code
Run() {
    // Use configuration
    if (note.Pitch > maxPitch) {
        // Handle high notes
    }
}
```

---

## Best Practices Checklist

- [ ] Methods are small and focused
- [ ] Variable names are descriptive
- [ ] Constants are defined clearly
- [ ] Comments explain WHY, not WHAT
- [ ] Preconditions are validated
- [ ] User input is validated
- [ ] Errors are handled gracefully
- [ ] No repeated code (DRY principle)
- [ ] Early returns for error conditions
- [ ] Performance optimizations applied
- [ ] Tested with simple cases first
- [ ] Tested with complex cases
- [ ] Tested edge cases
- [ ] Debug code removed/disabled
- [ ] Code is readable and maintainable

---

**Version**: 1.0
**Last Updated**: 2025
**Source**: Based on ManuScript Language Guide for Sibelius | Ultimate

**Related Files**:
- [05_Working_Examples.md](05_Working_Examples.md) - Practical examples
- [07_Error_Handling_And_Debugging.md](07_Error_Handling_And_Debugging.md) - Debugging strategies
- [03_Core_Concepts.md](03_Core_Concepts.md) - Core concepts
