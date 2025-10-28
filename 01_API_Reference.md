# API Reference

**Complete API Documentation for ManuScript Objects**

---

## Table of Contents

- [Sibelius Object](#sibelius-object)
- [Score Object](#score-object)
- [Staff Object](#staff-object)
- [Bar Object](#bar-object)
- [NoteRest Object](#noterest-object)
- [Note Object](#note-object)
- [Text Object](#text-object)
- [Selection Object](#selection-object)
- [Utility Methods](#utility-methods)
- [Global Constants](#global-constants)

---

## Sibelius Object

The main application object. Access via the global `Sibelius` variable.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `ActiveScore` | Score | The currently active score |
| `ProgramVersion` | Number | Version number (e.g., 20200600 for 2020.6) |

### Methods

#### Sibelius.MessageBox(text)
Shows a message dialog to the user.

**Parameters:**
- `text` (string): Message to display

**Example:**
```manuscript
Sibelius.MessageBox("Hello, World!");
Sibelius.MessageBox("Found " & count & " notes");
```

---

#### Sibelius.New()
Creates a new empty score.

**Returns:** Nothing

**Example:**
```manuscript
Sibelius.New();
score = Sibelius.ActiveScore;
```

---

#### Sibelius.Open(filename)
Opens a score file.

**Parameters:**
- `filename` (string): Full path to file

**Returns:** Boolean - True if successful

**Example:**
```manuscript
result = Sibelius.Open("C:\\Scores\\MyScore.sib");
if (result) {
    Sibelius.MessageBox("Opened successfully!");
}
```

---

#### Sibelius.ShowDialog(dialogName, pluginObject)
Displays a custom dialog.

**Parameters:**
- `dialogName` (string): Name of dialog defined in plugin
- `pluginObject`: Usually `Self`

**Returns:** Boolean - True if OK clicked, False if Cancel

**Example:**
```manuscript
result = Sibelius.ShowDialog("MyDialog", Self);
if (result) {
    // User clicked OK
} else {
    // User clicked Cancel
}
```

---

## Score Object

Represents a musical score. Obtain via `Sibelius.ActiveScore`.

### Properties

| Property | Type | Read/Write | Description |
|----------|------|------------|-------------|
| `Title` | String | R/W | Score title |
| `Composer` | String | R/W | Composer name |
| `StaffCount` | Number | Read only | Number of staves |
| `SystemStaff` | SystemStaff | Read only | System staff object |
| `Selection` | Selection | Read only | Current selection |

### Methods

#### score.NthStaff(n)
Gets the nth staff (1-based).

**Parameters:**
- `n` (number): Staff number (1 = top staff)

**Returns:** Staff object or null

**Example:**
```manuscript
score = Sibelius.ActiveScore;
firstStaff = score.NthStaff(1);
secondStaff = score.NthStaff(2);
```

---

#### score.CreateInstrument(styleID, [changeNames, fullName, shortName])
Adds a new instrument to the score.

**Parameters:**
- `styleID` (string): Instrument type (e.g., "Flute", "Violin", "Piano")
- `changeNames` (boolean, optional): Whether to provide custom names
- `fullName` (string, optional): Full instrument name
- `shortName` (string, optional): Abbreviated name

**Returns:** Boolean - True if successful

**Example:**
```manuscript
score.CreateInstrument("Flute");
score.CreateInstrument("Violin", True, "Violin I", "Vln. I");
```

---

#### score.AddBars(n)
Adds bars to the end of the score.

**Parameters:**
- `n` (number): Number of bars to add

**Returns:** Nothing

**Example:**
```manuscript
score.AddBars(10);  // Add 10 bars at end
```

---

## Staff Object

Represents a single staff. Obtain via `score.NthStaff(n)`.

### Properties

| Property | Type | Read/Write | Description |
|----------|------|------------|-------------|
| `FullInstrumentName` | String | R/W | Full instrument name |
| `ShortInstrumentName` | String | R/W | Short instrument name |
| `BarCount` | Number | Read only | Number of bars in staff |
| `InitialClef` | String | R/W | Starting clef style ID |

### Methods

#### staff.NthBar(n)
Gets the nth bar (1-based).

**Parameters:**
- `n` (number): Bar number

**Returns:** Bar object or null

**Example:**
```manuscript
staff = score.NthStaff(1);
bar1 = staff.NthBar(1);
bar5 = staff.NthBar(5);
```

---

#### staff.AddNote(position, pitch, duration, [tied, voice, diatonic, stringNumber])
Adds a note to the staff.

**Parameters:**
- `position` (number): Rhythmic position from start of score
- `pitch` (number): MIDI pitch (60 = middle C)
- `duration` (number): Note duration in 256ths of quarter
- `tied` (boolean, optional): Whether note is tied
- `voice` (number, optional): Voice number (1-4)
- `diatonic` (number, optional): Diatonic pitch
- `stringNumber` (number, optional): For tablature

**Returns:** Note object created

**Example:**
```manuscript
// Add middle C quarter note at start of bar 1
staff.AddNote(0, 60, 256);

// Add tied half note in voice 2
staff.AddNote(256, 64, 512, True, 2);
```

---

## Bar Object

Represents a single measure. Obtain via `staff.NthBar(n)`.

### Properties

| Property | Type | Read/Write | Description |
|----------|------|------------|-------------|
| `BarObjectCount` | Number | Read only | Number of objects in bar |
| `Length` | Number | Read only | Duration of bar |

### Methods

#### bar.AddText(position, text, style)
Adds text to the bar.

**Parameters:**
- `position` (number): Rhythmic position (0 = start)
- `text` (string): Text content
- `style` (string): Text style name

**Returns:** Text object created

**Example:**
```manuscript
bar.AddText(0, "pizz.", "Technique");
bar.AddText(Quarter, "arco", "Technique");
bar.AddText(0, "dolce", "Expression");

// System text (use SystemStaff)
sysBar = score.SystemStaff.NthBar(1);
sysBar.AddText(0, "Allegro", "Tempo");
```

**Common Staff Text Styles:**
- `"Technique"` - Performance instructions
- `"Expression"` - Expressive text
- `"Plain"` - Plain text

**Common System Text Styles:**
- `"Tempo"` - Tempo markings
- `"Title"` - Main title
- `"Subtitle"` - Subtitle
- `"Composer"` - Composer name

---

#### bar.AddLine(position, duration, lineStyle, [dx, dy, voice, hidden])
Adds a line to the bar.

**Parameters:**
- `position` (number): Starting position
- `duration` (number): Line duration
- `lineStyle` (string): Line style (e.g., "Slur", "Crescendo")
- `dx` (number, optional): Horizontal offset
- `dy` (number, optional): Vertical offset
- `voice` (number, optional): Voice number
- `hidden` (boolean, optional): Whether line is hidden

**Returns:** Line object created

**Example:**
```manuscript
// Add slur over one quarter note
bar.AddLine(0, Quarter, "Slur");

// Add crescendo over one bar
bar.AddLine(0, Whole, "Crescendo");
```

---

#### bar.NthBarObject(n)
Gets the nth object in the bar (0-based).

**Parameters:**
- `n` (number): Object index (0 = first object)

**Returns:** BarObject or null

**Example:**
```manuscript
obj = bar.NthBarObject(0);  // First object
if (obj.Type = "NoteRest") {
    // It's a NoteRest
}
```

---

## NoteRest Object

Represents a note, chord, or rest. A NoteRest with:
- 0 notes = rest
- 1 note = single note
- 2+ notes = chord

### Properties

| Property | Type | Read/Write | Description |
|----------|------|------------|-------------|
| `NoteCount` | Number | Read only | Number of noteheads (0 = rest) |
| `Duration` | Number | R/W | Duration in 256ths of quarter |
| `Position` | Number | Read only | Rhythmic position in bar |
| `Voice` | Number | Read only | Voice number (1-4) |
| `Highest` | Note | Read only | Highest note in chord |
| `Lowest` | Note | Read only | Lowest note in chord |
| `ParentBar` | Bar | Read only | Bar containing this object |

### Methods

#### noterest.AddNote(pitch, [tied, diatonic, stringNumber])
Adds a note to the chord.

**Parameters:**
- `pitch` (number): MIDI pitch (60 = middle C)
- `tied` (boolean, optional): Whether tied
- `diatonic` (number, optional): Diatonic pitch
- `stringNumber` (number, optional): For tablature

**Returns:** Note object created

**Example:**
```manuscript
noterest = bar.NthBarObject(0);
noterest.AddNote(60);  // Add middle C
noterest.AddNote(64);  // Add E
noterest.AddNote(67);  // Add G (creates C major triad)
```

---

#### noterest.RemoveNote(note)
Removes a specific note from the chord.

**Parameters:**
- `note` (Note): Note object to remove

**Returns:** Nothing

**Example:**
```manuscript
for each note in noterest {
    if (note.Pitch = 60) {
        noterest.RemoveNote(note);
    }
}
```

---

#### noterest[n]
Array-style access to notes (0-based, lowest to highest).

**Parameters:**
- `n` (number): Note index

**Returns:** Note object

**Example:**
```manuscript
if (noterest.NoteCount > 0) {
    lowestNote = noterest[0];
    highestNote = noterest[noterest.NoteCount - 1];
}
```

---

#### noterest.SetArticulation(articulationID, set)
Sets or clears an articulation.

**Parameters:**
- `articulationID` (number): Articulation ID
- `set` (boolean): True to add, False to remove

**Returns:** Nothing

**Example:**
```manuscript
noterest.SetArticulation(0, True);   // Add accent
noterest.SetArticulation(1, True);   // Add staccato
noterest.SetArticulation(2, True);   // Add tenuto
```

**Common Articulation IDs:**
- 0 = Accent
- 1 = Staccato
- 2 = Tenuto
- 3 = Staccatissimo
- 4 = Marcato

---

#### noterest.Delete()
Deletes all notes, converting to a rest.

**Example:**
```manuscript
if (noterest.NoteCount > 0) {
    noterest.Delete();  // Converts to rest
}
```

---

## Note Object

Represents a single notehead within a NoteRest.

### Properties

| Property | Type | Read/Write | Description |
|----------|------|------------|-------------|
| `Pitch` | Number | R/W | MIDI pitch (60 = middle C) |
| `Name` | String | Read only | Note name (e.g., "C4", "F#5") |
| `Accidental` | Number | Read only | -2 = double flat, -1 = flat, 0 = natural, 1 = sharp, 2 = double sharp |
| `Tied` | Boolean | R/W | Whether note is tied |
| `DiatonicPitch` | Number | R/W | Diatonic pitch (35 = C4) |
| `ParentNoteRest` | NoteRest | Read only | Containing NoteRest |
| `ColorRed` | Number | R/W | Red component (0-255) |
| `ColorGreen` | Number | R/W | Green component (0-255) |
| `ColorBlue` | Number | R/W | Blue component (0-255) |

### Methods

#### note.Delete()
Removes this note from the chord.

**Example:**
```manuscript
for each note in noterest {
    if (note.Pitch < 48) {  // Below C3
        note.Delete();
    }
}
```

---

## Text Object

Represents text in a score.

### Properties

| Property | Type | Read/Write | Description |
|----------|------|------------|-------------|
| `Text` | String | R/W | Text content |
| `StyleAsText` | String | Read only | Text style name |
| `Position` | Number | Read only | Rhythmic position |
| `ParentBar` | Bar | Read only | Containing bar |

### Methods

#### text.Delete()
Deletes the text object.

**Example:**
```manuscript
for each Text txt in bar {
    if (txt.StyleAsText = "Technique") {
        txt.Delete();
    }
}
```

---

## Selection Object

Represents the current selection in a score.

### Properties

| Property | Type | Read/Write | Description |
|----------|------|------------|-------------|
| `IsPassage` | Boolean | Read only | True if passage selection |
| `StartBar` | Number | Read only | First selected bar |
| `EndBar` | Number | Read only | Last selected bar |
| `StartPosition` | Number | Read only | Position in start bar |
| `EndPosition` | Number | Read only | Position in end bar |
| `TopStaff` | Number | Read only | Top staff in selection |
| `BottomStaff` | Number | Read only | Bottom staff in selection |

### Methods

#### selection.Clear()
Clears the selection.

**Example:**
```manuscript
selection = score.Selection;
selection.Clear();
```

---

## Utility Methods

### trace(text)
Outputs text to the trace window.

**Parameters:**
- `text` (string): Text to output

**Example:**
```manuscript
trace("Starting plugin...");
trace("Processing bar " & i);
trace("Array: " & arr.WriteToString());
```

---

### IsObject(value)
Checks if a value is an object.

**Parameters:**
- `value`: Value to check

**Returns:** Boolean

**Example:**
```manuscript
if (IsObject(obj)) {
    // It's an object
}
```

---

### StopPlugin([message])
Stops plugin execution and opens editor.

**Parameters:**
- `message` (string, optional): Error message

**Example:**
```manuscript
if (errorCondition) {
    StopPlugin("An error occurred!");
}
```

---

### ExitPlugin()
Exits plugin cleanly.

**Example:**
```manuscript
if (userCancelled) {
    ExitPlugin();
}
```

---

### ValidationChecking(enable, [object1, object2, ...])
Enables/disables object validation checking.

**Parameters:**
- `enable` (boolean): True to enable, False to disable
- `object1, object2...` (optional): Specific object types to check

**Example:**
```manuscript
ValidationChecking(True);  // Enable for all objects
ValidationChecking(True, Score, Staff, Bar);  // Enable for specific types
ValidationChecking(False);  // Disable
```

---

## Global Constants

### Note Values (in 256ths of a quarter note)

**American Terms:**
```manuscript
Breve = 2048
Whole = 1024
Half = 512
Quarter = 256
Eighth = 128
Sixteenth = 64
ThirtySecond = 32
SixtyFourth = 16
```

**British Terms:**
```manuscript
Breve = 2048
Semibreve = 1024
Minim = 512
Crotchet = 256
Quaver = 128
Semiquaver = 64
Demisemiquaver = 32
Hemidemisemiquaver = 16
```

**Dotted Values:**
```manuscript
DottedWhole = 1536
DottedHalf = 768
DottedQuarter = 384
DottedEighth = 192
DottedSixteenth = 96
```

---

### Accidentals

```manuscript
DoubleFlat = -2
Flat = -1
Natural = 0
Sharp = 1
DoubleSharp = 2
```

---

### Clef Styles

```manuscript
ClefTreble
ClefAlto
ClefTenor
ClefBass
ClefTreble8va
ClefBass8va
ClefTreble8vaBassa
ClefBass8vaBassa
ClefPercussion
ClefTab
```

---

### Boolean Constants

```manuscript
True
False
```

---

## Quick Reference

### Common Operations

```manuscript
// Get score
score = Sibelius.ActiveScore;

// Get staff and bar
staff = score.NthStaff(1);
bar = staff.NthBar(1);

// Add text
bar.AddText(0, "pizz.", "Technique");

// Add note to chord
noterest.AddNote(60);

// Loop through all notes
for each NoteRest n in score {
    // Process
}

// Check selection
selection = score.Selection;
if (selection.IsPassage) {
    for each NoteRest n in selection {
        // Process selected notes
    }
}

// Color a note
note.ColorRed = 255;
note.ColorGreen = 0;
note.ColorBlue = 0;

// Delete text
for each Text txt in bar {
    txt.Delete();
}
```

---

**Version**: 1.0
**Last Updated**: 2025
**Source**: Based on ManuScript Language Guide for Sibelius | Ultimate
**Full Source**: `C:\Dev\+Sibelius Plugins+\+ManuScript_Language_Guide+.md`

**Related Files**:
- [QUICK_START_GUIDE.md](QUICK_START_GUIDE.md) - Getting started
- [00_MASTER_GUIDE.md](00_MASTER_GUIDE.md) - Complete language reference
- [05_Working_Examples.md](05_Working_Examples.md) - Practical examples
