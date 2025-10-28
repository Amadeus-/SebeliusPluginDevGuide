# Architecture Overview

**System Architecture and Score Representation**

---

## Table of Contents

- [Object Hierarchy](#object-hierarchy)
- [Score Representation](#score-representation)
- [Plugin Lifecycle](#plugin-lifecycle)
- [Memory Management](#memory-management)
- [Object Types](#object-types)
- [Coordinate Systems](#coordinate-systems)

---

## Object Hierarchy

### Complete Hierarchy Diagram

```
Sibelius (Application)
  │
  ├── Score
  │     ├── DocumentSetup
  │     ├── EngravingRules
  │     ├── NoteSpacingRule
  │     ├── Selection
  │     ├── Staff (1..n)
  │     │     └── Bar (1..m)
  │     │           └── BarObject
  │     │                 ├── NoteRest
  │     │                 │     └── Note (individual noteheads)
  │     │                 ├── Text
  │     │                 ├── Clef
  │     │                 ├── KeySignature
  │     │                 ├── TimeSignature
  │     │                 ├── Line
  │     │                 ├── BarRest
  │     │                 ├── Tuplet
  │     │                 ├── LyricItem
  │     │                 ├── SymbolItem
  │     │                 ├── GuitarFrame
  │     │                 └── InstrumentChange
  │     │
  │     └── SystemStaff
  │           └── Bar (1..m)
  │                 └── BarObject
  │                       ├── Text (system text)
  │                       ├── SpecialBarline
  │                       ├── RehearsalMark
  │                       ├── TimeSignature
  │                       ├── KeySignature
  │                       ├── Line (system lines)
  │                       └── SystemSymbolItem
  │
  ├── PluginList
  ├── InstrumentTypeList
  └── Utils
```

### Hierarchy Levels

**Level 1: Application**
- `Sibelius` - The main application object

**Level 2: Score**
- `Score` - Represents one musical score document

**Level 3: Staves**
- `Staff` - Individual staves (one per instrument/voice)
- `SystemStaff` - Special staff for system-wide objects

**Level 4: Bars**
- `Bar` - Measures/bars within each staff

**Level 5: Bar Objects**
- `BarObject` - Base class for all musical objects in bars
- `NoteRest`, `Text`, `Clef`, etc. - Specific musical elements

**Level 6: Notes**
- `Note` - Individual noteheads within chords

---

## Score Representation

### How Sibelius Stores Music

#### Hierarchical Storage

Music is stored hierarchically, not linearly:

```
Score
  Staff 1 → Bar 1 → NoteRest at position 0 → Note at pitch 60
         → Bar 2 → NoteRest at position 256 → Note at pitch 64
  Staff 2 → Bar 1 → NoteRest at position 0 → Note at pitch 48
         → Bar 2 → ...
```

#### Position-Based System

Every object has a **rhythmic position** within its bar:

- **Unit**: 1/256ths of a quarter note
- **Quarter note** = 256 units
- **Half note** = 512 units
- **Bar start** = position 0

```manuscript
// Position examples
0        = Start of bar
256      = After 1 quarter note
512      = After 2 quarter notes (1 half note)
768      = After 3 quarter notes
1024     = After 4 quarter notes (1 whole note)
```

#### Voice System

Each staff has up to 4 voices:

```
Voice 1 (stems up): Main voice
Voice 2 (stems down): Secondary voice
Voice 3 (stems up): Additional voice
Voice 4 (stems down): Additional voice
```

Each `NoteRest` belongs to one voice.

---

### Staff vs. System Staff

#### Regular Staff

Contains objects specific to that instrument:
- Notes and rests
- Staff text (Technique, Expression, etc.)
- Staff-specific dynamics
- Staff clefs

```manuscript
staff = score.NthStaff(1);
bar = staff.NthBar(1);
bar.AddText(0, "pizz.", "Technique");  // Staff-specific
```

#### System Staff

Contains objects that apply to all staves:
- Titles
- Tempo markings
- Rehearsal marks
- Special barlines
- System text

```manuscript
sys = score.SystemStaff;
bar = sys.NthBar(1);
bar.AddText(0, "Allegro", "Tempo");  // Applies to all staves
```

---

## Plugin Lifecycle

### Initialization Phase

When Sibelius starts up:

```manuscript
Initialize() {
    // Called once when Sibelius starts
    // Used to register the plugin in menus
    AddToPluginsMenu("My Plugin", "My Category");

    // Can also initialize default values for Data variables
    defaultValue = "some default";
}
```

### Execution Phase

When user selects the plugin from menu:

```manuscript
Run() {
    // Called each time user runs the plugin
    // This is where your main code goes

    score = Sibelius.ActiveScore;
    // ... do work ...
}
```

### Complete Plugin Lifecycle

```
1. User starts Sibelius
   ↓
2. Initialize() called for all plugins
   ↓
3. Plugins added to menus
   ↓
4. User selects plugin from menu
   ↓
5. "Stop Plug-in" button appears
   ↓
6. Run() method executes
   ↓
7. Plugin completes or user stops it
   ↓
8. "Stop Plug-in" button disappears
```

---

## Memory Management

### Object Lifetime

ManuScript uses **reference counting** for memory management.

#### Creating Objects

```manuscript
// Get existing object from score
score = Sibelius.ActiveScore;  // Reference count increases
staff = score.NthStaff(1);     // Reference count increases

// Create new objects
arr = CreateSparseArray();     // New object created
dict = CreateDictionary();     // New object created
```

#### Object Validity

Objects can become invalid if the underlying score is modified:

```manuscript
// Get a note
score = Sibelius.ActiveScore;
staff = score.NthStaff(1);
bar = staff.NthBar(1);
noterest = bar.NthBarObject(0);

// Later, if the bar is deleted, noterest becomes invalid!
// Always check:
if (noterest.IsValid()) {
    // Safe to use
} else {
    // Object no longer valid
}
```

#### Storing Objects

```manuscript
// Storing in variable keeps object alive
myNote = noterest.Highest;  // Note object stays in memory

// Storing in array keeps object alive
notes = CreateSparseArray();
notes.Push(myNote);  // Object won't be deleted

// But underlying score data can still become invalid!
```

---

### Variables and Scope

#### Local Variables

Exist only within the method where they're declared:

```manuscript
MyMethod() {
    localVar = 42;  // Only exists in MyMethod
    // ...
}

AnotherMethod() {
    x = localVar;  // ERROR: localVar doesn't exist here
}
```

#### Global Data Variables

Defined in plugin editor, accessible by all methods:

```manuscript
// In Data section of plugin editor
_Data
{
    globalVar = "initial value";
}

// In any method
Run() {
    x = globalVar;       // Can read
    globalVar = "new";   // Can write
}
```

#### User Properties (Persistent)

Attached to the Plugin object, persist between runs:

```manuscript
Run() {
    // Check if property exists
    if (Self._property:counter = null) {
        Self._property:counter = 0;
    }

    // Use it
    counter = counter + 1;
    trace("Run count: " & counter);
    // Value persists between plugin runs!
}
```

---

## Object Types

### BarObject Types

All objects in bars derive from `BarObject`:

| Type | Description | Common Use |
|------|-------------|------------|
| `NoteRest` | Notes, chords, rests | Main musical content |
| `Text` | Staff text | Performance instructions |
| `Clef` | Clef changes | Treble, bass, alto clefs |
| `KeySignature` | Key changes | Key signatures |
| `TimeSignature` | Meter changes | Time signatures |
| `Line` | Lines and slurs | Slurs, hairpins, 8va lines |
| `BarRest` | Full-bar rests | Whole bar rests |
| `Tuplet` | Tuplet brackets | Triplets, quintuplets |
| `LyricItem` | Lyric syllables | Song lyrics |
| `SymbolItem` | Symbols | Articulations, ornaments |
| `GuitarFrame` | Chord diagrams | Guitar chord symbols |
| `InstrumentChange` | Instrument changes | Mid-staff instrument changes |

### System Object Types

Objects in the system staff:

| Type | Description |
|------|-------------|
| `Text` (system) | Titles, tempo, rehearsal marks |
| `SpecialBarline` | Double bars, repeat signs |
| `RehearsalMark` | Boxed rehearsal letters/numbers |
| `TimeSignature` | System time signatures |
| `KeySignature` | System key signatures |
| `SystemSymbolItem` | System symbols |

### Checking Object Type

```manuscript
for each obj in bar {
    trace("Type: " & obj.Type);

    if (obj.Type = "NoteRest") {
        // Process NoteRest
    }
    if (obj.Type = "Text") {
        // Process Text
    }
    if (obj.Type = "Clef") {
        // Process Clef
    }
}
```

---

## Coordinate Systems

### Rhythmic Position

Position within a bar, measured in 1/256ths of a quarter note:

```manuscript
// Position constants
Whole = 1024        // 4 quarters
Half = 512          // 2 quarters
Quarter = 256       // 1 quarter
Eighth = 128        // 1/2 quarter
Sixteenth = 64      // 1/4 quarter

// Calculations
position = Quarter * 2;        // 512 = half note
position = Quarter + Eighth;   // 384 = dotted quarter
```

### Bar Numbering

Bars are numbered from 1 within each staff:

```manuscript
bar = staff.NthBar(1);   // First bar
bar = staff.NthBar(10);  // Tenth bar

// Get bar count
count = staff.BarCount;

// Loop through all bars
for i = 1 to staff.BarCount + 1 {
    bar = staff.NthBar(i);
}
```

### Staff Numbering

Staves are numbered from 1 (top staff):

```manuscript
staff = score.NthStaff(1);   // Top staff
staff = score.NthStaff(2);   // Second staff

// Get staff count
count = score.StaffCount;

// Loop through all staves
for i = 1 to score.StaffCount + 1 {
    staff = score.NthStaff(i);
}
```

### MIDI Pitch Numbers

Notes are identified by MIDI pitch (0-127):

```
Octave:  C    C#   D    D#   E    F    F#   G    G#   A    A#   B
----------------------------------------------------------------------
C-1:     0    1    2    3    4    5    6    7    8    9    10   11
C0:      12   13   14   15   16   17   18   19   20   21   22   23
C1:      24   25   26   27   28   29   30   31   32   33   34   35
C2:      36   37   38   39   40   41   42   43   44   45   46   47
C3:      48   49   50   51   52   53   54   55   56   57   58   59
C4:      60   61   62   63   64   65   66   67   68   69   70   71  ← Middle C
C5:      72   73   74   75   76   77   78   79   80   81   82   83
C6:      84   85   86   87   88   89   90   91   92   93   94   95
C7:      96   97   98   99   100  101  102  103  104  105  106  107
C8:      108  109  110  111  112  113  114  115  116  117  118  119
```

**Key values:**
- Middle C (C4) = 60
- A4 (concert A) = 69
- Each semitone = +1
- Each octave = +12

### Diatonic Pitch

Separate from MIDI pitch, counts note names (7 per octave):

```
Middle C (C4) = 35
D4 = 36
E4 = 37
F4 = 38
G4 = 39
A4 = 40
B4 = 41
C5 = 42
```

Used when you care about note name regardless of accidental.

---

## Data Flow Patterns

### Pattern 1: Top-Down Processing

Process entire score systematically:

```manuscript
score = Sibelius.ActiveScore;
for each staff in score {
    for each bar in staff {
        for each NoteRest n in bar {
            // Process each note
        }
    }
}
```

### Pattern 2: Type-Specific Processing

Process only specific object types:

```manuscript
score = Sibelius.ActiveScore;
for each NoteRest n in score {
    // Automatically gets all NoteRests in score
    // in chronological order
}
```

### Pattern 3: Selection-Based Processing

Process only selected items:

```manuscript
score = Sibelius.ActiveScore;
selection = score.Selection;

if (selection.IsPassage) {
    for each NoteRest n in selection {
        // Process only selected notes
    }
}
```

### Pattern 4: Collect and Process

Collect items first, then modify:

```manuscript
// Phase 1: Collect
items = CreateSparseArray();
for each obj in bar {
    items.Push(obj);
}

// Phase 2: Process
for i = 0 to items.Length {
    obj = items[i];
    // Safe to add/remove objects now
}
```

---

## Architecture Best Practices

### 1. Respect the Hierarchy

Always navigate the hierarchy properly:

```manuscript
// Right
score = Sibelius.ActiveScore;
staff = score.NthStaff(1);
bar = staff.NthBar(1);
obj = bar.NthBarObject(0);

// Don't skip levels without good reason
```

### 2. Use Type Specifiers

When appropriate, skip hierarchical levels:

```manuscript
// Instead of nested loops
for each staff in score {
    for each bar in staff {
        for each NoteRest n in bar {
            // ...
        }
    }
}

// Use type specifier
for each NoteRest n in score {
    // Same result, clearer code
}
```

### 3. Check Object Validity

Always verify objects exist:

```manuscript
score = Sibelius.ActiveScore;
if (score = null) {
    return;  // No score open
}

staff = score.NthStaff(index);
if (staff = null) {
    return;  // Staff doesn't exist
}
```

### 4. Understand Position Units

Use named constants for clarity:

```manuscript
// Clear
bar.AddText(Quarter, "text", "Technique");
bar.AddText(Quarter * 2, "text", "Technique");

// Less clear
bar.AddText(256, "text", "Technique");
bar.AddText(512, "text", "Technique");
```

---

**Version**: 1.0
**Last Updated**: 2025
**Source**: Based on ManuScript Language Guide for Sibelius | Ultimate

**Related Files**:
- [00_MASTER_GUIDE.md](00_MASTER_GUIDE.md) - Complete language reference
- [03_Core_Concepts.md](03_Core_Concepts.md) - Programming concepts
- [01_API_Reference.md](01_API_Reference.md) - Object and method details
