# Troubleshooting Guide

**Common Problems and Solutions**

---

## Table of Contents

- [Plugin Won't Run](#plugin-wont-run)
- [Plugin Crashes or Freezes](#plugin-crashes-or-freezes)
- [Nothing Happens](#nothing-happens)
- [Wrong Results](#wrong-results)
- [Text Problems](#text-problems)
- [Note and Pitch Problems](#note-and-pitch-problems)
- [Selection Issues](#selection-issues)
- [Performance Issues](#performance-issues)
- [FAQ](#faq)
- [How Do I...?](#how-do-i)

---

## Plugin Won't Run

### Symptom: "Plugin not found" or menu item missing

**Causes:**
- Plugin not saved properly
- Wrong file location
- Syntax errors preventing load

**Solutions:**

1. **Check plugin is saved:**
   - File > Plug-ins > Edit Plug-ins
   - Look for your plugin in the list
   - If missing, recreate it

2. **Verify file location:**
   - Windows: `C:\Users\<username>\AppData\Roaming\Avid\Sibelius\Plugins\`
   - Mac: `/Users/<username>/Library/Application Support/Avid/Sibelius/Plugins/`

3. **Check for syntax errors:**
   - Edit plugin code
   - Click "Check Syntax"
   - Fix any reported errors

4. **Restart Sibelius:**
   - Sometimes needed after creating new plugins

---

### Symptom: Error message when running

**Error: "Expected ;"**

**Cause:** Missing semicolon

**Solution:**
```manuscript
// Wrong
x = 1
y = 2

// Right
x = 1;
y = 2;
```

---

**Error: "Expected }"**

**Cause:** Unmatched braces

**Solution:**
```manuscript
// Wrong
if (x > 0) {
    Sibelius.MessageBox("Hi");
// Missing }

// Right
if (x > 0) {
    Sibelius.MessageBox("Hi");
}
```

---

**Error: "Method/variable not found"**

**Cause:** Typo in method or object name

**Solution:**
```manuscript
// Wrong
score = Sibelius.ActiveSCore;  // Capital C

// Right
score = Sibelius.ActiveScore;  // Lowercase c
```

---

## Plugin Crashes or Freezes

### Symptom: Infinite loop

**Cause:** Loop condition never becomes false

**Solutions:**

```manuscript
// Wrong - infinite loop
x = 1;
while (x > 0) {
    x = x + 1;  // x keeps growing!
}

// Right
x = 1;
while (x <= 10) {
    x = x + 1;
}

// Or use for loop
for x = 1 to 11 {
    // Automatically stops
}
```

**Emergency:** Use "Stop Plug-in" button when it appears

---

### Symptom: Sibelius crashes

**Possible causes:**

1. **Adding/removing during iteration:**
```manuscript
// Wrong - DON'T DO THIS
for each obj in bar {
    bar.AddText(0, "text", "Plain");  // Modifying while iterating
}

// Right
objects = CreateSparseArray();
for each obj in bar {
    objects.Push(obj);
}
// Now safe to modify
```

2. **Recursive cycles in arrays/dictionaries:**
```manuscript
// Wrong - recursive cycle
arr1 = CreateSparseArray();
arr2 = CreateSparseArray();
arr1[0] = arr2;
arr2[0] = arr1;  // Creates infinite loop!

// Avoid circular references
```

3. **Invalid object access:**
```manuscript
// Use validation to catch these
ValidationChecking(True);
// Your code
ValidationChecking(False);
```

**Prevention:**
- Reduce undo buffer (File > Preferences > Other)
- Enable validation during development
- Test with simple scores first

---

## Nothing Happens

### Symptom: Plugin runs but does nothing

**Cause 1: No score open**

**Solution:**
```manuscript
{
    score = Sibelius.ActiveScore;
    if (score = null) {
        Sibelius.MessageBox("Please open a score first!");
        return;
    }

    // Rest of code...
}
```

---

**Cause 2: No selection when needed**

**Solution:**
```manuscript
{
    score = Sibelius.ActiveScore;
    selection = score.Selection;

    if (not selection.IsPassage) {
        Sibelius.MessageBox("Please make a passage selection!");
        return;
    }

    // Process selection...
}
```

---

**Cause 3: Wrong object type**

**Solution:**
```manuscript
// Check what you're getting
for each obj in bar {
    trace("Object type: " & obj.Type);

    if (obj.Type = "NoteRest") {
        // It's a NoteRest
    }
}
```

---

**Cause 4: Wrong bar/staff number**

**Solution:**
```manuscript
// Check bounds
if (staffNum < 1 or staffNum > score.StaffCount) {
    Sibelius.MessageBox("Invalid staff number: " & staffNum);
    return;
}

staff = score.NthStaff(staffNum);
```

---

## Wrong Results

### Symptom: Text appears in wrong place

**Cause:** Wrong position calculation

**Solution:**
```manuscript
// Use named constants
bar.AddText(Quarter, "text", "Technique");  // Clear
bar.AddText(256, "text", "Technique");      // Less clear

// Calculate positions
pos = Quarter * 3;  // 3 quarters into bar
bar.AddText(pos, "text", "Technique");
```

---

### Symptom: Wrong note pitches

**Cause:** MIDI numbering confusion

**Solution:**
```manuscript
// Middle C = 60
// Each semitone = +1
// Each octave = +12

middle_c = 60;
c_sharp = 61;
d = 62;
c_above = 72;  // 60 + 12
c_below = 48;  // 60 - 12
```

---

### Symptom: for loop runs wrong number of times

**Cause:** for loop stops BEFORE end value

**Solution:**
```manuscript
// Wrong - only runs 1-9
for i = 1 to 10 {
    // i = 1, 2, 3...9
}

// Right - runs 1-10
for i = 1 to 11 {
    // i = 1, 2, 3...10
}

// Or use while with <=
i = 1;
while (i <= 10) {
    // i = 1, 2, 3...10
    i = i + 1;
}
```

---

### Symptom: Transposition sounds wrong

**Cause:** Not accounting for accidentals/key

**Solution:**
```manuscript
// Simple chromatic transposition
note.Pitch = note.Pitch + semitones;

// For diatonic transposition, use Transpose method
note.Transpose(degree, intervalType);
```

---

## Text Problems

### Symptom: "Text style not found"

**Cause:** Style name doesn't exist or is misspelled

**Common staff text styles:**
- "Technique"
- "Expression"
- "Plain"

**Common system text styles:**
- "Tempo"
- "Title"
- "Subtitle"
- "Composer"

**Solution:**
```manuscript
// Check exact style name in Sibelius:
// Text > Styles > Edit Text Styles

// Use exact name, case-sensitive
bar.AddText(0, "pizz.", "Technique");  // Right
bar.AddText(0, "pizz.", "technique");  // Wrong - lowercase
```

---

### Symptom: Text appears but in wrong style

**Cause:** Using system style on staff or vice versa

**Solution:**
```manuscript
// Staff text - use regular staff
staff = score.NthStaff(1);
bar = staff.NthBar(1);
bar.AddText(0, "pizz.", "Technique");  // Staff style

// System text - use system staff
sys = score.SystemStaff;
bar = sys.NthBar(1);
bar.AddText(0, "Allegro", "Tempo");   // System style
```

---

### Symptom: Can't find text to modify

**Solution:**
```manuscript
// Iterate through text objects
for each Text txt in bar {
    if (txt.StyleAsText = "Technique") {
        txt.Text = "New text";
    }
}

// Or search entire score
for each Text txt in score {
    if (txt.Text = "Old text") {
        txt.Text = "New text";
    }
}
```

---

## Note and Pitch Problems

### Symptom: Can't add notes to rests

**Cause:** Trying to AddNote to a rest

**Solution:**
```manuscript
// Check if it's a rest first
if (noterest.NoteCount = 0) {
    // It's a rest - can't add notes directly
    // You need to create a new NoteRest
} else {
    // It's a note/chord - can add notes
    noterest.AddNote(60);
}
```

---

### Symptom: Notes appear in wrong octave

**Cause:** MIDI pitch calculation

**Solution:**
```manuscript
// MIDI numbers:
// C0 = 12, C1 = 24, C2 = 36, C3 = 48
// C4 (middle C) = 60
// C5 = 72, C6 = 84, C7 = 96, C8 = 108

middle_c = 60;
octave_above = middle_c + 12;
octave_below = middle_c - 12;

// Calculate pitch for any note
octave = 4;  // Middle octave
chromatic = 0;  // C=0, C#=1, D=2, etc.
pitch = (octave + 1) * 12 + chromatic;
```

---

### Symptom: Can't access individual notes in chord

**Solution:**
```manuscript
// Iterate through notes in chord
for each note in noterest {
    pitch = note.Pitch;
    // Process each note
}

// Or access by index (0-based, lowest to highest)
if (noterest.NoteCount > 0) {
    lowest = noterest[0];
    highest = noterest[noterest.NoteCount - 1];
}

// Or use properties
lowest = noterest.Lowest;
highest = noterest.Highest;
```

---

## Selection Issues

### Symptom: Can't get selection

**Cause:** No selection made

**Solution:**
```manuscript
selection = score.Selection;

if (not selection.IsPassage) {
    Sibelius.MessageBox("Please select a passage first!");
    return;
}

// Now safe to use selection
for each NoteRest n in selection {
    // Process
}
```

---

### Symptom: Selection includes unexpected items

**Cause:** Selection includes all object types

**Solution:**
```manuscript
// Filter by type
for each obj in selection {
    if (obj.Type = "NoteRest") {
        // Process only NoteRests
    }
}

// Or use type specifier
for each NoteRest n in selection {
    // Automatically filtered to NoteRests
}
```

---

### Symptom: Can't modify selection

**Cause:** Trying to modify while iterating

**Solution:**
```manuscript
// Collect first
objects = CreateSparseArray();
for each obj in selection {
    objects.Push(obj);
}

// Then modify
for i = 0 to objects.Length {
    obj = objects[i];
    // Safe to modify
}
```

---

## Performance Issues

### Symptom: Plugin is very slow

**Causes and solutions:**

1. **Too many message boxes:**
```manuscript
// Wrong - very slow
for i = 1 to 1000 {
    Sibelius.MessageBox(i);  // Shows 1000 dialogs!
}

// Right - collect and show once
result = "";
for i = 1 to 1000 {
    result = result & i & "\n";
}
Sibelius.MessageBox(result);
```

2. **Nested loops through entire score:**
```manuscript
// Slow
for each staff in score {
    for each bar in staff {
        for each NoteRest n in bar {
            // Process
        }
    }
}

// Faster - use type specifier
for each NoteRest n in score {
    // Same result, more efficient
}
```

3. **Repeated score access:**
```manuscript
// Slow - gets staff repeatedly
for i = 1 to 100 {
    staff = score.NthStaff(1);  // Same staff every time!
    // Process
}

// Fast - get once
staff = score.NthStaff(1);
for i = 1 to 100 {
    // Process
}
```

---

## FAQ

### Can I undo a plugin?

**No.** Plugins cannot be undone. Always test on a copy of your score!

---

### How do I debug my plugin?

1. Use `trace()` to print debug info
2. Use "Check Syntax" button
3. Enable ValidationChecking()
4. Test with simple scores first
5. Add checkpoints throughout code

See [07_Error_Handling_And_Debugging.md](07_Error_Handling_And_Debugging.md)

---

### Why does my for loop stop early?

`for` loops stop BEFORE the end value:

```manuscript
for i = 1 to 10 {
    // Runs for i = 1 to 9 only!
}

// Use to 11 to get to 10
for i = 1 to 11 {
    // Runs for i = 1 to 10
}
```

---

### How do I join strings?

Use `&`, not `+`:

```manuscript
// Right
text = "Hello" & " " & "World";

// Wrong
text = "Hello" + "World";  // Treats as numbers!
```

---

### How do I create a new plugin?

1. File > Plug-ins > Edit Plug-ins
2. Click "New"
3. Enter internal name, menu name, category
4. Edit the Run method
5. Test it!

See [QUICK_START_GUIDE.md](QUICK_START_GUIDE.md)

---

### Can I modify a built-in plugin?

Yes, but your modified version is saved separately in your user folder.
The original remains unchanged in the Sibelius installation.

---

### Where are my plugins saved?

- **Windows:** `C:\Users\<username>\AppData\Roaming\Avid\Sibelius\Plugins\`
- **Mac:** `/Users/<username>/Library/Application Support/Avid/Sibelius/Plugins/`

---

## How Do I...?

### Add text to a score?

```manuscript
// Staff text
staff = score.NthStaff(1);
bar = staff.NthBar(1);
bar.AddText(0, "pizz.", "Technique");

// System text (title, tempo, etc.)
sys = score.SystemStaff;
bar = sys.NthBar(1);
bar.AddText(0, "Allegro", "Tempo");
```

---

### Process only selected notes?

```manuscript
selection = score.Selection;
if (not selection.IsPassage) {
    Sibelius.MessageBox("Please select a passage!");
    return;
}

for each NoteRest n in selection {
    // Process selected notes only
}
```

---

### Add a note to a chord?

```manuscript
// Get the NoteRest
noterest = bar.NthBarObject(0);

// Add middle C (pitch 60)
noterest.AddNote(60);
```

---

### Transpose a note?

```manuscript
// Simple chromatic transposition
note.Pitch = note.Pitch + semitones;

// Example: up a major third (4 semitones)
note.Pitch = note.Pitch + 4;

// Down an octave
note.Pitch = note.Pitch - 12;
```

---

### Get all bars in a staff?

```manuscript
staff = score.NthStaff(1);

// Method 1: for each
for each bar in staff {
    // Process bar
}

// Method 2: for loop
for i = 1 to staff.BarCount + 1 {
    bar = staff.NthBar(i);
    // Process bar
}
```

---

### Count notes in a score?

```manuscript
count = 0;
for each NoteRest n in score {
    count = count + n.NoteCount;
}
Sibelius.MessageBox("Total notes: " & count);
```

---

### Check if something is a rest?

```manuscript
if (noterest.NoteCount = 0) {
    // It's a rest
} else {
    // It's a note or chord
}
```

---

### Add bars to a score?

```manuscript
// Add 10 bars at the end
score.AddBars(10);
```

---

### Create a new instrument?

```manuscript
// Create a flute
score.CreateInstrument("Flute");

// Create with custom names
score.CreateInstrument("Flute", True, "Fl. 1", "Fl. 1");
```

---

### Show a message to the user?

```manuscript
Sibelius.MessageBox("Hello, World!");

// With variables
count = 42;
Sibelius.MessageBox("Found " & count & " items");
```

---

### Exit a plugin early?

```manuscript
// With error (opens editor)
StopPlugin("Something went wrong!");

// Clean exit
ExitPlugin();

// Or just return
return;
```

---

### Loop through all notes in all staves?

```manuscript
// Easy way - type specifier
for each NoteRest n in score {
    // All notes in entire score
}

// Manual way - nested loops
for each staff in score {
    for each bar in staff {
        for each NoteRest n in bar {
            // Process
        }
    }
}
```

---

### Check what type an object is?

```manuscript
if (obj.Type = "NoteRest") {
    // It's a NoteRest
}

if (obj.Type = "Text") {
    // It's Text
}

if (obj.Type = "Clef") {
    // It's a Clef
}
```

---

### Store multiple values to use later?

```manuscript
// Use sparse array
values = CreateSparseArray();
values.Push(42);
values.Push("text");
values.Push(someObject);

// Or dictionary
data = CreateDictionary("name", "John", "age", 30);
```

---

## Quick Problem Solver

| Problem | Solution |
|---------|----------|
| Plugin won't run | Check syntax, restart Sibelius |
| Infinite loop | Check loop condition, use Stop Plug-in button |
| Nothing happens | Check for null, verify selection exists |
| Wrong note pitches | Middle C = 60, octave = 12 semitones |
| Can't find text style | Check exact name, case-sensitive |
| Slow performance | Reduce message boxes, optimize loops |
| Can't modify objects | Don't add/remove during iteration |
| Selection doesn't work | Check IsPassage, make selection first |
| for loop stops early | Loop stops BEFORE end value |
| Can't join strings | Use & not + |

---

**Version**: 1.0
**Last Updated**: 2025
**Source**: Based on ManuScript Language Guide for Sibelius | Ultimate

**Related Files**:
- [QUICK_START_GUIDE.md](QUICK_START_GUIDE.md) - Getting started
- [07_Error_Handling_And_Debugging.md](07_Error_Handling_And_Debugging.md) - Detailed debugging
- [05_Working_Examples.md](05_Working_Examples.md) - Working code examples
