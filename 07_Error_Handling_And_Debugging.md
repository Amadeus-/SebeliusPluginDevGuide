# Error Handling and Debugging Guide

**Comprehensive Guide to Debugging Sibelius Plugins**

---

## Table of Contents

- [Common Errors and Fixes](#common-errors-and-fixes)
- [Using the Trace Window](#using-the-trace-window)
- [Validation Checking](#validation-checking)
- [StopPlugin and ExitPlugin](#stopplugin-and-exitplugin)
- [Debugging Strategies](#debugging-strategies)
- [Error Prevention](#error-prevention)
- [Testing Techniques](#testing-techniques)

---

## Common Errors and Fixes

### Syntax Errors

#### Missing Semicolons

**Error:**
```manuscript
x = 1
y = 2  // ERROR: missing semicolon after x = 1
```

**Fix:**
```manuscript
x = 1;  // Always end statements with semicolons
y = 2;
```

#### Missing Braces

**Error:**
```manuscript
if (x > 0)
    Sibelius.MessageBox("Hi");  // ERROR: needs braces
```

**Fix:**
```manuscript
if (x > 0) {
    Sibelius.MessageBox("Hi");
}
```

#### Unmatched Braces

**Error:**
```manuscript
if (x > 0) {
    Sibelius.MessageBox("Hi");
// ERROR: missing closing brace
```

**Fix:**
```manuscript
if (x > 0) {
    Sibelius.MessageBox("Hi");
}  // Always match braces
```

### Runtime Errors

#### Accessing Null Objects

**Error:**
```manuscript
score = Sibelius.ActiveScore;
staff = score.NthStaff(100);  // May be null if score has < 100 staves
bar = staff.NthBar(1);        // ERROR: staff is null!
```

**Fix:**
```manuscript
score = Sibelius.ActiveScore;
if (score = null) {
    Sibelius.MessageBox("No score is open!");
    return;
}

staff = score.NthStaff(1);
if (staff = null) {
    Sibelius.MessageBox("Staff doesn't exist!");
    return;
}

bar = staff.NthBar(1);
```

#### Division by Zero

**Error:**
```manuscript
average = total / count;  // ERROR if count = 0
```

**Fix:**
```manuscript
if (count = 0) {
    Sibelius.MessageBox("No items to average!");
    return;
}
average = total / count;
```

#### Array Index Out of Bounds

**Error:**
```manuscript
arr = CreateSparseArray(1, 2, 3);
x = arr[5];  // Returns null, not an error
arr[5] = 10; // OK - extends array
```

**Note:** Sparse arrays don't throw errors for out-of-bounds access, but regular array access might.

### Type Errors

#### Using + Instead of & for Strings

**Error:**
```manuscript
message = "Count: " + count;  // Tries to add numbers, not concatenate
```

**Fix:**
```manuscript
message = "Count: " & count;  // Use & for string concatenation
```

#### Wrong Parameter Types

**Error:**
```manuscript
bar.AddText(Quarter, 0, "Technique");  // Wrong order!
```

**Fix:**
```manuscript
bar.AddText(0, "text", "Technique");  // Correct: position, text, style
```

### Logic Errors

#### Infinite Loops

**Error:**
```manuscript
x = 1;
while (x > 0) {
    Sibelius.MessageBox(x);
    x = x + 1;  // x keeps growing, never becomes <= 0
}
```

**Fix:**
```manuscript
x = 1;
while (x <= 10) {  // Add upper limit
    Sibelius.MessageBox(x);
    x = x + 1;
}

// Or use for loop
for x = 1 to 11 {
    Sibelius.MessageBox(x);
}
```

#### Off-by-One Errors

**Error:**
```manuscript
// for loop stops BEFORE end value
for i = 1 to 10 {
    // Only runs for i = 1 to 9!
}
```

**Fix:**
```manuscript
// Add 1 to end value
for i = 1 to 11 {
    // Now runs for i = 1 to 10
}

// Or use <= in while loop
i = 1;
while (i <= 10) {
    // Runs for i = 1 to 10
    i = i + 1;
}
```

---

## Using the Trace Window

### Opening the Trace Window

**File > Plug-ins > Plug-in Trace Window**

The trace window shows debug output and function calls.

### Basic Tracing

```manuscript
{
    trace("Starting plugin...");

    score = Sibelius.ActiveScore;
    trace("Got score: " & score.Title);

    staffCount = score.StaffCount;
    trace("Staff count: " & staffCount);

    for i = 1 to staffCount + 1 {
        staff = score.NthStaff(i);
        trace("Processing staff " & i & ": " & staff.FullInstrumentName);
    }

    trace("Plugin complete!");
}
```

### Tracing Variable Values

```manuscript
x = 42;
trace("x = " & x);

name = "John";
trace("name = " & name);

// Trace within loops
for i = 1 to 5 {
    trace("Loop iteration: " & i);
}
```

### Tracing Object Properties

```manuscript
note = someNoteRest.Highest;
trace("Pitch: " & note.Pitch);
trace("Name: " & note.Name);
trace("Tied: " & note.Tied);
```

### Tracing Arrays and Dictionaries

Can't trace directly - use WriteToString():

```manuscript
arr = CreateSparseArray(1, 2, 3, 4, 5);
trace("Array: " & arr.WriteToString());

dict = CreateDictionary("name", "John", "age", 30);
trace("Dict: " & dict.WriteToString());
```

### Conditional Tracing

```manuscript
if (debugMode) {
    trace("Debug: Processing bar " & i);
}
```

### Function Call Tracing

Enable in trace window to see all function calls automatically.

---

## Validation Checking

### Enabling Validation

Check if objects are still valid (haven't been deleted):

```manuscript
{
    // Enable validation for all objects
    ValidationChecking(True);

    // Your code here

    // Disable before releasing plugin
    ValidationChecking(False);
}
```

### Enable for Specific Objects

```manuscript
// Only check specific object types
ValidationChecking(True, Score, Staff, Bar);
```

### Checking Individual Objects

```manuscript
if (obj.IsValid()) {
    // Object is valid, safe to use
} else {
    trace("Object is no longer valid!");
}
```

### Getting Validation Errors

```manuscript
error = GetValidationError(score);
if (error != "") {
    trace("Validation error: " & error);
}
```

### Best Practice

**Always disable validation in released plugins:**

```manuscript
// Development version
ValidationChecking(True);
// ... your code ...

// Release version - comment it out
// ValidationChecking(True);
// ... your code ...
```

---

## StopPlugin and ExitPlugin

### StopPlugin()

Stops plugin and opens editor at the error line:

```manuscript
if (errorCondition) {
    StopPlugin("Error: Something went wrong!");
}
```

**Use for:** Development debugging

### ExitPlugin()

Exits plugin cleanly without opening editor:

```manuscript
if (userCancelled) {
    ExitPlugin();
}
```

**Use for:** Normal exits, user cancellations

### Example: Input Validation

```manuscript
{
    score = Sibelius.ActiveScore;

    if (score = null) {
        StopPlugin("No score is open!");
    }

    if (score.StaffCount < 2) {
        StopPlugin("Score must have at least 2 staves!");
    }

    // Continue with plugin...
}
```

### Example: User Cancellation

```manuscript
{
    result = Sibelius.ShowDialog("MyDialog", Self);

    if (not result) {
        // User clicked Cancel
        ExitPlugin();
    }

    // Continue processing...
}
```

---

## Debugging Strategies

### Strategy 1: Divide and Conquer

Comment out sections to isolate the problem:

```manuscript
{
    // Section 1: Get score
    score = Sibelius.ActiveScore;
    trace("Got score");

    // Section 2: Process staves
    // for each staff in score {
    //     // ... commented out
    // }

    // Section 3: Save results
    // ... rest of code
}
```

Uncomment sections one at a time to find the problematic code.

### Strategy 2: Add Checkpoints

```manuscript
{
    trace("Checkpoint 1: Starting");

    score = Sibelius.ActiveScore;
    trace("Checkpoint 2: Got score");

    for each staff in score {
        trace("Checkpoint 3: Processing staff");

        for each bar in staff {
            trace("Checkpoint 4: Processing bar");
            // ... code ...
        }
    }

    trace("Checkpoint 5: Complete");
}
```

### Strategy 3: Test with Simple Data

Create a simple test score:
- 1 staff
- 4 bars
- Simple notes

Then test with more complex scores.

### Strategy 4: Print Everything

```manuscript
{
    score = Sibelius.ActiveScore;
    trace("Score title: " & score.Title);
    trace("Staff count: " & score.StaffCount);

    staff = score.NthStaff(1);
    trace("Staff name: " & staff.FullInstrumentName);
    trace("Bar count: " & staff.BarCount);

    bar = staff.NthBar(1);
    trace("Bar objects: " & bar.BarObjectCount);

    // Print everything!
}
```

### Strategy 5: Use the Stop Plug-in Button

When your plugin runs, a "Stop Plug-in" button appears.

**Use it when:**
- Plugin is stuck in infinite loop
- Plugin is taking too long
- You need to interrupt execution

---

## Error Prevention

### Check Before Use

```manuscript
// Check if score exists
score = Sibelius.ActiveScore;
if (score = null) {
    Sibelius.MessageBox("Please open a score first!");
    return;
}

// Check if selection exists
selection = score.Selection;
if (not selection.IsPassage) {
    Sibelius.MessageBox("Please make a passage selection!");
    return;
}

// Check if object exists
staff = score.NthStaff(index);
if (staff = null) {
    trace("Staff " & index & " doesn't exist!");
    return;
}
```

### Use Check Syntax Button

Before running your plugin:
1. Click "Check Syntax" in the editor
2. Fix any reported errors
3. Then run the plugin

### Validate User Input

```manuscript
// From dialog
result = Sibelius.ShowDialog("MyDialog", Self);

if (not result) {
    return;  // User cancelled
}

// Check if value is valid
if (userValue < 1 or userValue > 100) {
    Sibelius.MessageBox("Please enter a value between 1 and 100!");
    return;
}
```

### Handle Edge Cases

```manuscript
// Empty staff
for each staff in score {
    hasNotes = False;

    for each NoteRest n in staff {
        if (n.NoteCount > 0) {
            hasNotes = True;
        }
    }

    if (not hasNotes) {
        trace("Warning: Staff " & staff.FullInstrumentName & " is empty");
        // Handle empty staff appropriately
    }
}
```

### Avoid Adding/Removing During Iteration

**Wrong:**
```manuscript
// DON'T DO THIS!
for each obj in bar {
    bar.AddText(0, "text", "Plain");  // ERROR: can't modify while iterating
}
```

**Right:**
```manuscript
// Collect first, then modify
objects = CreateSparseArray();
for each obj in bar {
    objects.Push(obj);
}

// Now safe to add/remove
for i = 0 to objects.Length {
    // Add or remove objects
}
```

---

## Testing Techniques

### Test Incrementally

Test after each small change:

1. Write 5-10 lines of code
2. Test
3. Fix any issues
4. Continue

**Don't** write 100 lines then test!

### Create Test Scores

Make dedicated test scores:
- **Simple**: 1 staff, 4 bars, simple notes
- **Medium**: 4 staves, 16 bars, varied content
- **Complex**: Full orchestral score

### Test Edge Cases

Test with:
- Empty score
- Empty staff
- Single bar
- Single note
- Extreme values (very high/low pitches)

### Use Debug Mode

```manuscript
// At top of plugin
debugMode = True;  // Set to False for release

// Throughout code
if (debugMode) {
    trace("Debug info here");
}
```

### Create Test Functions

```manuscript
TestBasicFunctionality() {
    trace("Testing basic functionality...");

    score = Sibelius.ActiveScore;
    if (score = null) {
        trace("FAIL: No score");
        return False;
    }

    trace("PASS: Basic functionality");
    return True;
}

Run() {
    if (debugMode) {
        TestBasicFunctionality();
    }

    // Rest of plugin...
}
```

### Reduce Undo Buffer Size

**File > Preferences > Other > Undo**

Set to minimum (drag slider left).

This exposes problems with:
- Adding/removing during iteration
- Invalid object access

**Restore** normal size after debugging!

---

## Debugging Checklist

Before releasing a plugin:

- [ ] Check Syntax passes without errors
- [ ] Tested with simple score
- [ ] Tested with complex score
- [ ] Tested with edge cases (empty staff, etc.)
- [ ] All trace() calls removed (or disabled)
- [ ] ValidationChecking() disabled
- [ ] No infinite loops
- [ ] No hard-coded paths or values
- [ ] Error messages are helpful to users
- [ ] Handles user cancellation gracefully
- [ ] Doesn't crash on unexpected input

---

## Quick Reference

### Essential Debug Commands

```manuscript
// Trace output
trace("Message");
trace("Value: " & variable);
trace("Array: " & arr.WriteToString());

// Stop execution
StopPlugin("Error message");  // Opens editor
ExitPlugin();                 // Clean exit

// Validation
ValidationChecking(True);     // Enable for all objects
ValidationChecking(True, Score, Staff);  // Enable for specific types
if (obj.IsValid()) { }       // Check if object is valid

// Check for null
if (obj = null) { }

// Check object type
if (IsObject(obj)) { }
```

### Common Debugging Pattern

```manuscript
{
    // Enable debugging
    debugMode = True;

    if (debugMode) {
        trace("=== Plugin Starting ===");
        ValidationChecking(True);
    }

    // Check preconditions
    score = Sibelius.ActiveScore;
    if (score = null) {
        Sibelius.MessageBox("Please open a score first!");
        return;
    }

    if (debugMode) {
        trace("Score: " & score.Title);
        trace("Staves: " & score.StaffCount);
    }

    // Your code here
    // ...

    if (debugMode) {
        trace("=== Plugin Complete ===");
    }
}
```

---

**Version**: 1.0
**Last Updated**: 2025
**Source**: Based on ManuScript Language Guide for Sibelius | Ultimate

**Related Files**:
- [08_Troubleshooting_Guide.md](08_Troubleshooting_Guide.md) - Common problems and solutions
- [05_Working_Examples.md](05_Working_Examples.md) - Working code examples
- [03_Core_Concepts.md](03_Core_Concepts.md) - Core programming concepts
