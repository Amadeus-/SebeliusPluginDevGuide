# Working Examples

**20+ Complete, Runnable Plugin Examples**

---

## Table of Contents

- [Notes and Chords](#notes-and-chords)
- [Text Operations](#text-operations)
- [Bar Manipulation](#bar-manipulation)
- [Selection Processing](#selection-processing)
- [Staff Operations](#staff-operations)
- [Transposition](#transposition)
- [Dynamics and Articulations](#dynamics-and-articulations)
- [Lines and Symbols](#lines-and-symbols)
- [Score Information](#score-information)
- [Batch Processing](#batch-processing)

---

## Notes and Chords

### Example 1: Add Middle C to Every Chord

Adds middle C (MIDI pitch 60) to every chord in the score.

```manuscript
{
    score = Sibelius.ActiveScore;

    // Iterate through all NoteRests in score
    for each NoteRest n in score {
        // Only process notes/chords, not rests
        if (n.NoteCount > 0) {
            n.AddNote(60);  // Add middle C
        }
    }

    Sibelius.MessageBox("Added middle C to all chords!");
}
```

**What it does:**
- Loops through every NoteRest in the entire score
- Checks if it's a note or chord (not a rest)
- Adds middle C to each one

---

### Example 2: Double Notes in Octaves

Doubles every note an octave higher.

```manuscript
{
    score = Sibelius.ActiveScore;

    for each NoteRest n in score {
        if (n.NoteCount > 0) {
            // Get the highest note
            highest = n.Highest;
            // Add a note 12 semitones (1 octave) higher
            n.AddNote(highest.Pitch + 12);
        }
    }

    Sibelius.MessageBox("Doubled all notes in octaves!");
}
```

**What it does:**
- Finds the highest note in each chord
- Adds a new note one octave (12 semitones) above it

---

### Example 3: Find All High Notes

Reports how many notes are above C5.

```manuscript
{
    score = Sibelius.ActiveScore;
    count = 0;

    for each NoteRest n in score {
        for each note in n {
            if (note.Pitch > 72) {  // C5 = MIDI 72
                count = count + 1;
            }
        }
    }

    Sibelius.MessageBox("Found " & count & " notes above C5");
}
```

**What it does:**
- Iterates through every individual note
- Counts notes with pitch above 72 (C5)

---

### Example 4: Color Notes by Pitch

Colors notes: low=blue, middle=black, high=red.

```manuscript
{
    score = Sibelius.ActiveScore;

    for each NoteRest n in score {
        for each note in n {
            if (note.Pitch < 60) {
                // Low notes = blue
                note.ColorRed = 0;
                note.ColorGreen = 0;
                note.ColorBlue = 255;
            } else {
                if (note.Pitch > 72) {
                    // High notes = red
                    note.ColorRed = 255;
                    note.ColorGreen = 0;
                    note.ColorBlue = 0;
                } else {
                    // Middle notes = black
                    note.ColorRed = 0;
                    note.ColorGreen = 0;
                    note.ColorBlue = 0;
                }
            }
        }
    }

    Sibelius.MessageBox("Colored notes by pitch!");
}
```

**What it does:**
- Colors notes below C4 (60) in blue
- Colors notes above C5 (72) in red
- Colors middle range in black

---

### Example 5: Remove All Ties

Removes all tied notes from the score.

```manuscript
{
    score = Sibelius.ActiveScore;
    count = 0;

    for each NoteRest n in score {
        for each note in n {
            if (note.Tied) {
                note.Tied = False;
                count = count + 1;
            }
        }
    }

    Sibelius.MessageBox("Removed " & count & " ties");
}
```

**What it does:**
- Finds all tied notes
- Sets their Tied property to False
- Counts how many ties were removed

---

## Text Operations

### Example 6: Add Technique Text

Adds "pizz." to the first bar of every staff.

```manuscript
{
    score = Sibelius.ActiveScore;

    for each staff in score {
        bar = staff.NthBar(1);
        bar.AddText(0, "pizz.", "Technique");
    }

    Sibelius.MessageBox("Added pizzicato markings!");
}
```

**What it does:**
- Loops through each staff
- Gets the first bar
- Adds "pizz." at the start (position 0)

---

### Example 7: Add Dynamic Every Bar

Adds "mf" at the start of each bar.

```manuscript
{
    score = Sibelius.ActiveScore;
    staff = score.NthStaff(1);

    for i = 1 to staff.BarCount + 1 {
        bar = staff.NthBar(i);
        bar.AddText(0, "mf", "Expression");
    }

    Sibelius.MessageBox("Added dynamics to all bars!");
}
```

**What it does:**
- Gets the first staff
- Loops through all bars
- Adds "mf" expression text at the start of each

---

### Example 8: Add Tempo Marking

Adds "Allegro" at the start of the score.

```manuscript
{
    score = Sibelius.ActiveScore;

    // System staff for system-wide text
    sys = score.SystemStaff;
    bar = sys.NthBar(1);

    bar.AddText(0, "Allegro", "Tempo");

    Sibelius.MessageBox("Added tempo marking!");
}
```

**What it does:**
- Gets the system staff (for system text)
- Adds "Allegro" tempo marking to first bar

---

### Example 9: Add Title and Composer

Adds title and composer info to the score.

```manuscript
{
    score = Sibelius.ActiveScore;
    sys = score.SystemStaff;
    bar = sys.NthBar(1);

    // Add title
    bar.AddText(0, "My Composition", "Title");

    // Add composer (you may need to adjust position)
    bar.AddText(0, "Composer Name", "Composer");

    Sibelius.MessageBox("Added title and composer!");
}
```

**What it does:**
- Adds title using "Title" style
- Adds composer using "Composer" style
- Both attached to first system bar

---

### Example 10: Find and Report All Text

Lists all text in the score.

```manuscript
{
    score = Sibelius.ActiveScore;
    result = "";
    count = 0;

    for each Text txt in score {
        result = result & txt.StyleAsText & ": " & txt.Text & "\n";
        count = count + 1;
    }

    if (count > 0) {
        Sibelius.MessageBox("Found " & count & " text items:\n" & result);
    } else {
        Sibelius.MessageBox("No text found");
    }
}
```

**What it does:**
- Finds all Text objects
- Builds a list showing style and content
- Displays the list

---

## Bar Manipulation

### Example 11: Add 10 Bars at End

Adds 10 empty bars to the end of the score.

```manuscript
{
    score = Sibelius.ActiveScore;
    score.AddBars(10);
    Sibelius.MessageBox("Added 10 bars!");
}
```

**What it does:**
- Uses the AddBars method to add bars at the end

---

### Example 12: Count Bars in Score

Reports the total number of bars.

```manuscript
{
    score = Sibelius.ActiveScore;
    staff = score.NthStaff(1);
    barCount = staff.BarCount;

    Sibelius.MessageBox("Score has " & barCount & " bars");
}
```

**What it does:**
- Gets the bar count from the first staff
- All staves have the same number of bars

---

### Example 13: Add Barline

Adds a double barline at bar 10.

```manuscript
{
    score = Sibelius.ActiveScore;
    sys = score.SystemStaff;
    bar = sys.NthBar(10);

    // Add special barline at start of bar
    bar.AddSpecialBarline(0, "DoubleBarline");

    Sibelius.MessageBox("Added double barline at bar 10!");
}
```

**What it does:**
- Uses system staff for barlines
- Adds double barline at bar 10

---

## Selection Processing

### Example 14: Process Selected Notes

Adds an accent to all selected notes.

```manuscript
{
    score = Sibelius.ActiveScore;
    selection = score.Selection;

    if (not selection.IsPassage) {
        Sibelius.MessageBox("Please make a passage selection first!");
        return;
    }

    count = 0;
    for each NoteRest n in selection {
        if (n.NoteCount > 0) {
            n.SetArticulation(0, True);  // 0 = accent
            count = count + 1;
        }
    }

    Sibelius.MessageBox("Added accents to " & count & " notes/chords");
}
```

**What it does:**
- Checks if there's a passage selection
- Adds accent articulation to all selected notes
- Counts and reports how many were processed

---

### Example 15: Transpose Selected Notes

Transposes selection up by a major third.

```manuscript
{
    score = Sibelius.ActiveScore;
    selection = score.Selection;

    if (not selection.IsPassage) {
        Sibelius.MessageBox("Please select a passage!");
        return;
    }

    for each NoteRest n in selection {
        for each note in n {
            note.Pitch = note.Pitch + 4;  // Major third = 4 semitones
        }
    }

    Sibelius.MessageBox("Transposed selection!");
}
```

**What it does:**
- Checks for selection
- Adds 4 semitones to each note (major third up)

---

### Example 16: Color Selected Notes Red

Colors all selected notes red.

```manuscript
{
    score = Sibelius.ActiveScore;
    selection = score.Selection;

    if (not selection.IsPassage) {
        Sibelius.MessageBox("Please select a passage!");
        return;
    }

    count = 0;
    for each NoteRest n in selection {
        for each note in n {
            note.ColorRed = 255;
            note.ColorGreen = 0;
            note.ColorBlue = 0;
            count = count + 1;
        }
    }

    Sibelius.MessageBox("Colored " & count & " notes red");
}
```

**What it does:**
- Colors all notes in selection red
- Reports count

---

## Staff Operations

### Example 17: Report Staff Information

Lists all staves with their instrument names.

```manuscript
{
    score = Sibelius.ActiveScore;
    result = "Staves in score:\n\n";

    for i = 1 to score.StaffCount + 1 {
        staff = score.NthStaff(i);
        result = result & "Staff " & i & ": " &
                 staff.FullInstrumentName & "\n";
    }

    Sibelius.MessageBox(result);
}
```

**What it does:**
- Loops through all staves
- Builds a list with staff numbers and names

---

### Example 18: Add Staff Above First

Adds a new staff above the first staff.

```manuscript
{
    score = Sibelius.ActiveScore;
    staff = score.NthStaff(1);

    // Add regular staff above (not ossia)
    newStaff = staff.AddStaffAbove(False);

    if (newStaff != null) {
        Sibelius.MessageBox("Added new staff!");
    } else {
        Sibelius.MessageBox("Failed to add staff");
    }
}
```

**What it does:**
- Gets first staff
- Adds a new staff above it
- First parameter: False = regular staff, True = ossia

---

### Example 19: Mark Empty Staves

Adds "empty" text to staves with no notes.

```manuscript
{
    score = Sibelius.ActiveScore;
    emptyCount = 0;

    for each staff in score {
        isEmpty = True;

        // Check if staff has any notes
        for each NoteRest n in staff {
            if (n.NoteCount > 0) {
                isEmpty = False;
            }
        }

        if (isEmpty) {
            bar = staff.NthBar(1);
            bar.AddText(0, "Empty staff", "Plain");
            emptyCount = emptyCount + 1;
        }
    }

    Sibelius.MessageBox("Found " & emptyCount & " empty staves");
}
```

**What it does:**
- Checks each staff for notes
- Marks empty staves with text

---

## Transposition

### Example 20: Transpose All Up an Octave

Transposes entire score up by one octave.

```manuscript
{
    score = Sibelius.ActiveScore;

    for each NoteRest n in score {
        for each note in n {
            note.Pitch = note.Pitch + 12;  // 12 semitones = 1 octave
        }
    }

    Sibelius.MessageBox("Transposed score up one octave!");
}
```

**What it does:**
- Adds 12 semitones to every note

---

### Example 21: Transpose First Staff Down

Transposes only the first staff down by a fifth.

```manuscript
{
    score = Sibelius.ActiveScore;
    staff = score.NthStaff(1);

    for each NoteRest n in staff {
        for each note in n {
            note.Pitch = note.Pitch - 7;  // Perfect fifth = 7 semitones
        }
    }

    Sibelius.MessageBox("Transposed first staff down a fifth!");
}
```

**What it does:**
- Gets first staff only
- Subtracts 7 semitones from each note

---

## Dynamics and Articulations

### Example 22: Add Staccato to All Notes

Adds staccato marking to every note.

```manuscript
{
    score = Sibelius.ActiveScore;
    count = 0;

    for each NoteRest n in score {
        if (n.NoteCount > 0) {
            n.SetArticulation(1, True);  // 1 = staccato
            count = count + 1;
        }
    }

    Sibelius.MessageBox("Added staccato to " & count & " notes");
}
```

**What it does:**
- Adds staccato articulation (ID 1) to all notes

**Common articulation IDs:**
- 0 = Accent
- 1 = Staccato
- 2 = Tenuto
- 3 = Staccatissimo
- 4 = Marcato

---

### Example 23: Add Crescendo Pattern

Adds crescendo every 4 bars.

```manuscript
{
    score = Sibelius.ActiveScore;
    staff = score.NthStaff(1);

    for i = 1 to staff.BarCount step 4 {
        if (i + 4 <= staff.BarCount) {
            bar = staff.NthBar(i);
            // Add cresc. text
            bar.AddText(0, "cresc.", "Expression");
        }
    }

    Sibelius.MessageBox("Added crescendo markings!");
}
```

**What it does:**
- Every 4 bars, adds "cresc." text

---

## Lines and Symbols

### Example 24: Add Slur to Selection

Adds a slur across the selection.

```manuscript
{
    score = Sibelius.ActiveScore;
    selection = score.Selection;

    if (not selection.IsPassage) {
        Sibelius.MessageBox("Please select a passage!");
        return;
    }

    // Get selection boundaries
    startBar = selection.StartBar;
    startPos = selection.StartPosition;
    endBar = selection.EndBar;
    endPos = selection.EndPosition;

    staff = score.NthStaff(selection.TopStaff);
    bar = staff.NthBar(startBar);

    // Calculate duration
    duration = (endBar - startBar) * 1024 + (endPos - startPos);

    // Add slur
    bar.AddLine(startPos, duration, "Slur");

    Sibelius.MessageBox("Added slur!");
}
```

**What it does:**
- Gets selection boundaries
- Calculates duration
- Adds a slur line

---

## Score Information

### Example 25: Score Report

Generates a comprehensive score report.

```manuscript
{
    score = Sibelius.ActiveScore;

    // Gather information
    title = score.Title;
    if (title = "") {
        title = "Untitled";
    }

    composer = score.Composer;
    if (composer = "") {
        composer = "Unknown";
    }

    staffCount = score.StaffCount;
    staff = score.NthStaff(1);
    barCount = staff.BarCount;

    // Count notes
    noteCount = 0;
    for each NoteRest n in score {
        noteCount = noteCount + n.NoteCount;
    }

    // Build report
    report = "SCORE REPORT\n\n" &
             "Title: " & title & "\n" &
             "Composer: " & composer & "\n" &
             "Staves: " & staffCount & "\n" &
             "Bars: " & barCount & "\n" &
             "Notes: " & noteCount;

    Sibelius.MessageBox(report);
}
```

**What it does:**
- Collects score metadata
- Counts staves, bars, and notes
- Displays formatted report

---

## Batch Processing

### Example 26: Standardize First Bar

Ensures first bar of every staff has consistent setup.

```manuscript
{
    score = Sibelius.ActiveScore;

    for each staff in score {
        bar = staff.NthBar(1);

        // Clear existing text
        for each Text txt in bar {
            if (txt.StyleAsText = "Technique") {
                txt.Delete();
            }
        }

        // Add standard marking
        bar.AddText(0, "mp", "Expression");
    }

    Sibelius.MessageBox("Standardized first bar of all staves!");
}
```

**What it does:**
- Loops through all staves
- Removes existing Technique text from bar 1
- Adds consistent "mp" marking

---

### Example 27: Clean Up Empty Voices

Removes rests from unused voices.

```manuscript
{
    score = Sibelius.ActiveScore;
    count = 0;

    for each staff in score {
        for each bar in staff {
            for each NoteRest n in bar {
                // If it's a rest in voices 2, 3, or 4
                if (n.NoteCount = 0 and n.Voice > 1) {
                    n.Delete();
                    count = count + 1;
                }
            }
        }
    }

    Sibelius.MessageBox("Removed " & count & " unused voice rests");
}
```

**What it does:**
- Finds rests in voices 2-4
- Deletes them
- Useful for cleaning up scores

---

**Version**: 1.0
**Last Updated**: 2025
**Source**: Based on ManuScript Language Guide for Sibelius | Ultimate
**Note**: All examples are complete and ready to use. Copy the code between `{}` into your plugin's Run method.

**Related Files**:
- [QUICK_START_GUIDE.md](QUICK_START_GUIDE.md) - Getting started
- [03_Core_Concepts.md](03_Core_Concepts.md) - Understanding the basics
- [01_API_Reference.md](01_API_Reference.md) - Complete API documentation
