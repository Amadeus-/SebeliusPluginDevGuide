# Core Concepts

**Fundamental Programming Concepts in ManuScript**

---

## Table of Contents

- [Variables and Data Types](#variables-and-data-types)
- [Loops](#loops)
- [Conditionals](#conditionals)
- [Objects and Methods](#objects-and-methods)
- [Collections and Iteration](#collections-and-iteration)
- [Sparse Arrays](#sparse-arrays)
- [Dictionaries](#dictionaries)
- [Dialog Editor](#dialog-editor)
- [String Operations](#string-operations)
- [Mathematical Operations](#mathematical-operations)

---

## Variables and Data Types

### Variable Declaration and Assignment

ManuScript variables are dynamically typed - they don't need to be declared before use:

```manuscript
// Just assign a value
x = 5;
name = "John";
score = Sibelius.ActiveScore;
```

### Data Types

#### 1. Integer (Whole Numbers)

```manuscript
count = 42;
position = 0;
negative = -10;
```

#### 2. Floating Point (Decimals)

```manuscript
ratio = 3.14159;
half = 0.5;
percentage = 98.6;
```

#### 3. String (Text)

```manuscript
message = "Hello, World!";
pitch = "C4";
style = "Technique";
```

String escape sequences:
```manuscript
multiline = "Line 1\nLine 2";          // Newline
quotes = "He said \"Hello\"";          // Quote
apostrophe = "It\'s working";          // Apostrophe
backslash = "Path: C:\\Users\\Name";   // Backslash
```

#### 4. Object

```manuscript
score = Sibelius.ActiveScore;
staff = score.NthStaff(1);
bar = staff.NthBar(1);
```

#### 5. Boolean (True/False)

```manuscript
finished = True;
cancelled = False;

if (finished) {
    Sibelius.MessageBox("Done!");
}
```

#### 6. Null

Represents "no value":

```manuscript
obj = null;

if (obj = null) {
    Sibelius.MessageBox("Object doesn't exist");
}
```

### Type Conversion

#### Automatic Conversion

ManuScript automatically converts types when needed:

```manuscript
// Number to string (for display)
x = 42;
Sibelius.MessageBox(x);              // Displays "42"

// String to number (for math)
result = 10 + "5";                   // result = 15

// Non-numeric strings become 0
result = 10 + "abc";                 // result = 10
```

#### Manual Conversion

```manuscript
// String to number
numStr = "42";
num = 0 + numStr;                    // num = 42

// Number to string
num = 42;
str = "" & num;                      // str = "42"

// Rounding
x = Round(3.7);                      // x = 4
x = RoundUp(3.2);                    // x = 4
x = RoundDown(3.9);                  // x = 3
```

---

## Loops

### for Loop

Counts through a range of values:

```manuscript
for variable = start to end [step increment] {
    // statements
}
```

**Important**: Loop stops BEFORE reaching `end` value.

```manuscript
// Count 1, 2, 3, 4
for i = 1 to 5 {
    Sibelius.MessageBox(i);
}

// Count by 2: 0, 2, 4, 6, 8
for i = 0 to 10 step 2 {
    Sibelius.MessageBox(i);
}

// Count backwards: 10, 9, 8...1
for i = 10 to 0 step -1 {
    Sibelius.MessageBox(i);
}

// Add text to multiple bars
score = Sibelius.ActiveScore;
staff = score.NthStaff(1);
for i = 1 to 11 {
    bar = staff.NthBar(i);
    bar.AddText(0, "Bar " & i, "Plain");
}
```

### while Loop

Repeats while a condition is true:

```manuscript
while (condition) {
    // statements
}
```

```manuscript
// Count from 1 to 10
x = 1;
while (x <= 10) {
    Sibelius.MessageBox(x);
    x = x + 1;
}

// Process until complete
finished = False;
while (not finished) {
    // Do work
    if (someCondition) {
        finished = True;
    }
}
```

**Warning**: Make sure the condition eventually becomes false!

```manuscript
// INFINITE LOOP - DON'T DO THIS!
x = 1;
while (x > 0) {
    x = x + 1;  // x keeps growing, never goes below 0
}
```

### for each Loop

Iterates through collections of objects:

```manuscript
for each [Type] variable in collection {
    // statements
}
```

#### Basic Usage

```manuscript
// Iterate through staves
score = Sibelius.ActiveScore;
for each staff in score {
    Sibelius.MessageBox(staff.FullInstrumentName);
}

// Iterate through bars in a staff
staff = score.NthStaff(1);
for each bar in staff {
    // Process each bar
}

// Iterate through objects in a bar
bar = staff.NthBar(1);
for each obj in bar {
    // Process each object
}
```

#### With Type Specifier

Skip levels in the hierarchy:

```manuscript
// Get ALL NoteRests in entire score
score = Sibelius.ActiveScore;
for each NoteRest n in score {
    // n is a NoteRest from anywhere in the score
    // Processes in chronological order
}

// Get all text objects
for each Text txt in score {
    Sibelius.MessageBox(txt.Text);
}

// Process selection
selection = score.Selection;
for each NoteRest n in selection {
    // Process selected notes only
}
```

#### Nested Loops

```manuscript
// Process every bar in every staff
score = Sibelius.ActiveScore;
for each staff in score {
    for each bar in staff {
        // Do something with each bar
    }
}

// Add accents to all notes
for each staff in score {
    for each bar in staff {
        for each NoteRest n in bar {
            n.SetArticulation(0, True);  // Add accent
        }
    }
}
```

### Loop Control

#### Break Out Early

Use `return` to exit a method:

```manuscript
// Find first note above C5
for each NoteRest n in score {
    if (n.NoteCount > 0) {
        if (n.Highest.Pitch > 72) {  // C5 = 72
            Sibelius.MessageBox("Found high note!");
            return;  // Exit method
        }
    }
}
```

---

## Conditionals

### if Statement

```manuscript
if (condition) {
    // statements
}
```

**Braces are always required**, even for single statements!

```manuscript
// Simple if
if (x > 0) {
    Sibelius.MessageBox("Positive");
}

// Check note count
if (noterest.NoteCount > 0) {
    // It's a note or chord, not a rest
}
```

### if-else Statement

```manuscript
if (condition) {
    // statements when true
} else {
    // statements when false
}
```

```manuscript
if (x = 0) {
    Sibelius.MessageBox("Zero");
} else {
    Sibelius.MessageBox("Not zero");
}

// Check selection type
if (selection.IsPassage) {
    // Process passage selection
} else {
    Sibelius.MessageBox("Please make a passage selection");
}
```

### Nested if-else

```manuscript
if (x < 0) {
    Sibelius.MessageBox("Negative");
} else {
    if (x = 0) {
        Sibelius.MessageBox("Zero");
    } else {
        Sibelius.MessageBox("Positive");
    }
}
```

### Logical Operators

```manuscript
// AND - both conditions must be true
if (x > 0 and x < 10) {
    // x is between 0 and 10
}

// OR - at least one condition must be true
if (x = 1 or x = 2) {
    // x is either 1 or 2
}

// NOT - reverses true/false
if (not finished) {
    // finished is false
}

// Combined
if (x > 0 and not done) {
    // x is positive AND done is false
}
```

### switch Statement

Multi-way branching:

```manuscript
switch (expression) {
    case (value1) {
        // statements
    }
    case (value2) {
        // statements
    }
    default {
        // statements if no match
    }
}
```

```manuscript
// Handle different accidentals
switch (note.Accidental) {
    case (DoubleSharp) {
        Sibelius.MessageBox("Double sharp");
    }
    case (Sharp) {
        Sibelius.MessageBox("Sharp");
    }
    case (Natural) {
        Sibelius.MessageBox("Natural");
    }
    case (Flat) {
        Sibelius.MessageBox("Flat");
    }
    case (DoubleFlat) {
        Sibelius.MessageBox("Double flat");
    }
    default {
        Sibelius.MessageBox("Unknown accidental");
    }
}

// Handle voice numbers
switch (noterest.Voice) {
    case (1) {
        noterest.Color = "black";
    }
    case (2) {
        noterest.Color = "blue";
    }
    case (3) {
        noterest.Color = "green";
    }
    case (4) {
        noterest.Color = "red";
    }
}
```

---

## Objects and Methods

### Object-Oriented Basics

Everything in a Sibelius score is an object:

```manuscript
score = Sibelius.ActiveScore;    // Score object
staff = score.NthStaff(1);       // Staff object
bar = staff.NthBar(1);           // Bar object
```

### Dot Notation

Access object properties and methods using `.`:

```manuscript
// Property access (no parentheses)
title = score.Title;
staffCount = score.StaffCount;

// Method call (with parentheses)
staff = score.NthStaff(1);
bar.AddText(0, "text", "Technique");
```

### Object Properties

Read and write object properties:

```manuscript
// Read properties
title = score.Title;
pitch = note.Pitch;
duration = noterest.Duration;

// Write properties
score.Title = "My Symphony";
note.Pitch = 60;  // Middle C
note.Color = "red";
```

### Object Methods

Methods perform actions or return values:

```manuscript
// Methods that perform actions
score.CreateInstrument("Flute");
bar.AddText(0, "pizz.", "Technique");
noterest.AddNote(60);

// Methods that return values
staff = score.NthStaff(1);
bar = staff.NthBar(5);
obj = bar.NthBarObject(0);

// Chaining method calls
staff = Sibelius.ActiveScore.NthStaff(1);
bar = score.NthStaff(1).NthBar(1);
```

### Common Object Patterns

```manuscript
// Check if object exists
if (obj != null) {
    // Object exists, safe to use
}

// Check object type
if (IsObject(obj)) {
    // It's an object, not a number/string
}

// Validate object
if (obj.IsValid()) {
    // Object is still valid (hasn't been deleted)
}
```

---

## Collections and Iteration

### Understanding Object Hierarchy

```
Score
  ├── Staff (1, 2, 3...)
  │     └── Bar (1, 2, 3...)
  │           └── BarObject (NoteRest, Text, Clef...)
  │                 └── Note (individual noteheads)
  └── SystemStaff
        └── Bar (1, 2, 3...)
              └── BarObject (system objects)
```

### Navigating the Hierarchy

```manuscript
// Top to bottom
score = Sibelius.ActiveScore;
staff = score.NthStaff(1);
bar = staff.NthBar(1);
obj = bar.NthBarObject(0);

// Count items
staffCount = score.StaffCount;
barCount = staff.BarCount;
objCount = bar.BarObjectCount;
```

### Iteration Patterns

#### Pattern 1: Process All Items

```manuscript
// All staves
for i = 1 to score.StaffCount + 1 {
    staff = score.NthStaff(i);
    // Process staff
}

// All bars in a staff
for i = 1 to staff.BarCount + 1 {
    bar = staff.NthBar(i);
    // Process bar
}
```

#### Pattern 2: for each

```manuscript
// Simpler and clearer
for each staff in score {
    // Process staff
}

for each bar in staff {
    // Process bar
}
```

#### Pattern 3: Skip Levels

```manuscript
// Get all NoteRests directly
for each NoteRest n in score {
    // No need to loop through staves and bars
}
```

#### Pattern 4: Filter While Iterating

```manuscript
// Process only specific objects
for each obj in bar {
    if (obj.Type = "NoteRest") {
        // Process NoteRests only
    }
    if (obj.Type = "Text") {
        // Process Text only
    }
}
```

---

## Sparse Arrays

JavaScript-style arrays that can hold any data:

### Creating Arrays

```manuscript
// Create with initial values
arr = CreateSparseArray(1, 2, 3, 4, 5);

// Create empty array
arr = CreateSparseArray();

// Mixed types
arr = CreateSparseArray("text", 42, Sibelius.ActiveScore);
```

### Accessing Elements

Arrays are **zero-indexed** (first element is 0):

```manuscript
arr = CreateSparseArray(10, 20, 30, 40, 50);

first = arr[0];      // 10
second = arr[1];     // 20
last = arr[4];       // 50

// Negative indices count from end
last = arr[-1];      // 50 (last element)
penult = arr[-2];    // 40 (second-to-last)
```

### Modifying Arrays

```manuscript
arr = CreateSparseArray(1, 2, 3);

// Change element
arr[0] = 99;

// Add element (extends array)
arr[3] = 4;
arr[10] = "value";   // Creates element 10, 4-9 are null

// Get/set length
len = arr.Length;
arr.Length = 20;     // Extends array to 20 elements
```

### Array Methods

```manuscript
// Push - add to end
arr = CreateSparseArray(1, 2, 3);
arr.Push(4, 5, 6);   // Now: [1,2,3,4,5,6]

// Pop - remove from end
last = arr.Pop();    // Returns 6, arr is now [1,2,3,4,5]

// Get valid indices (non-null elements)
arr[10] = "value";
valid = arr.ValidIndices;  // Returns indices of non-null elements
```

### Practical Examples

```manuscript
// Collect all notes in a selection
notes = CreateSparseArray();
for each NoteRest n in selection {
    for each note in n {
        notes.Push(note);
    }
}
Sibelius.MessageBox("Found " & notes.Length & " notes");

// Store processing results
results = CreateSparseArray();
for i = 1 to 10 {
    results.Push(i * 2);
}

// Create a list of staff names
names = CreateSparseArray();
for each staff in score {
    names.Push(staff.FullInstrumentName);
}
```

---

## Dictionaries

Key-value stores (hash tables):

### Creating Dictionaries

```manuscript
// Create with key-value pairs
dict = CreateDictionary("name", "John", "age", 30);

// Create empty
dict = CreateDictionary();
```

### Accessing Values

```manuscript
// Bracket notation
name = dict["name"];
dict["city"] = "New York";

// Dot notation
name = dict.name;
dict.city = "New York";
```

### Practical Examples

```manuscript
// Store configuration
config = CreateDictionary(
    "tempo", "Allegro",
    "keySignature", "C major",
    "timeSignature", "4/4"
);

Sibelius.MessageBox(config.tempo);  // "Allegro"

// Return multiple values from a method
GetNoteInfo(note) {
    return CreateDictionary(
        "pitch", note.Pitch,
        "name", note.Name,
        "accidental", note.Accidental
    );
}

info = GetNoteInfo(someNote);
Sibelius.MessageBox("Pitch: " & info.pitch);
```

### Complex Data Structures

```manuscript
// Dictionary containing arrays
data = CreateDictionary(
    "pitches", CreateSparseArray(60, 64, 67),
    "durations", CreateSparseArray(256, 256, 512)
);

// Array of dictionaries
contacts = CreateSparseArray();
contacts.Push(CreateDictionary("name", "John", "phone", "555-1234"));
contacts.Push(CreateDictionary("name", "Jane", "phone", "555-5678"));

for i = 0 to contacts.Length {
    contact = contacts[i];
    Sibelius.MessageBox(contact.name & ": " & contact.phone);
}
```

---

## Dialog Editor

### Creating a Dialog

1. Open plugin editor
2. Select "Dialog" radio button
3. Click "Add"
4. Drag controls from palette onto dialog

### Dialog Controls

- **Button**: OK, Cancel, etc.
- **Static Text**: Labels
- **Edit Text**: Single-line text input
- **Checkbox**: On/off options
- **Radio Button**: Mutually exclusive choices
- **Combo Box**: Dropdown list
- **List Box**: Scrollable list
- **Group Box**: Visual grouping

### Showing a Dialog

```manuscript
// In your Run method
result = Sibelius.ShowDialog(dialogName, Self);

if (result) {
    // User clicked OK
    // Access dialog values through Data variables
} else {
    // User clicked Cancel
}
```

### Example: Simple Input Dialog

```manuscript
// Dialog has:
// - Edit control with Variable: "userInput"
// - OK button (Click closes dialog: True)
// - Cancel button (Click closes dialog: False)

Run() {
    result = Sibelius.ShowDialog("MyDialog", Self);

    if (result) {
        // userInput is a Data variable bound to the edit control
        Sibelius.MessageBox("You entered: " & userInput);
    } else {
        Sibelius.MessageBox("Cancelled");
    }
}
```

### Control Properties

Every control has:
- **ID**: Internal identifier
- **Text**: Display text
- **Position**: X, Y coordinates
- **Size**: Width, height
- **Variable**: Data variable to store value
- **Method**: Called when clicked
- **Click closes dialog**: Whether to close on click

---

## String Operations

### Concatenation

Use `&` to join strings:

```manuscript
first = "Hello";
last = "World";
full = first & " " & last;   // "Hello World"

// Numbers automatically convert
text = "Count: " & 42;        // "Count: 42"
```

### String Comparison

```manuscript
if (text = "Hello") {
    // Strings match
}

if (name != "") {
    // String is not empty
}
```

### Building Strings in Loops

```manuscript
result = "";
for i = 1 to 5 {
    result = result & i & " ";
}
// result = "1 2 3 4 "

// Better with arrays
parts = CreateSparseArray();
for i = 1 to 5 {
    parts.Push(i);
}
```

---

## Mathematical Operations

### Basic Arithmetic

```manuscript
sum = 5 + 3;         // 8
diff = 5 - 3;        // 2
product = 5 * 3;     // 15
quotient = 5 / 3;    // 1 (integer division!)
remainder = 5 % 3;   // 2
negative = -5;       // -5
```

### Integer vs. Float Division

```manuscript
// Integer division (both operands are integers)
x = 5 / 2;           // 2 (truncated)

// Float division (at least one float)
x = 5.0 / 2;         // 2.5
x = 5 / 2.0;         // 2.5
```

### Rounding

```manuscript
x = Round(3.7);      // 4
x = Round(3.2);      // 3
x = RoundUp(3.2);    // 4
x = RoundDown(3.9);  // 3
```

### Order of Operations

**Important**: ManuScript evaluates **left-to-right**!

```manuscript
result = 2 + 3 * 4;       // 20 (not 14!)
result = 2 + (3 * 4);     // 14 (use parentheses)
```

### Common Calculations

```manuscript
// Convert quarter notes to 1/256ths
quarters = 4;
units = quarters * Quarter;  // 1024

// Calculate percentage
percent = (count * 100) / total;

// Average
total = 0;
for i = 0 to arr.Length {
    total = total + arr[i];
}
average = total / arr.Length;
```

---

**Version**: 1.0
**Last Updated**: 2025
**Source**: Based on ManuScript Language Guide for Sibelius | Ultimate
**Related Files**:
- [QUICK_START_GUIDE.md](QUICK_START_GUIDE.md)
- [00_MASTER_GUIDE.md](00_MASTER_GUIDE.md)
- [05_Working_Examples.md](05_Working_Examples.md)
