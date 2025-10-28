# ManuScript Master Guide

**Comprehensive Reference for Sibelius Plugin Development**

---

## Table of Contents

- [Overview](#overview)
- [Language Basics](#language-basics)
  - [Syntax Overview](#syntax-overview)
  - [Variables and Data Types](#variables-and-data-types)
  - [Comments](#comments)
  - [Statements](#statements)
- [Expressions and Operators](#expressions-and-operators)
  - [Arithmetic Operators](#arithmetic-operators)
  - [Comparison Operators](#comparison-operators)
  - [Logical Operators](#logical-operators)
  - [String Operations](#string-operations)
- [Control Flow](#control-flow)
  - [if/else Statements](#ifelse-statements)
  - [while Loops](#while-loops)
  - [for Loops](#for-loops)
  - [for each Loops](#for-each-loops)
  - [switch Statements](#switch-statements)
- [Objects and Methods](#objects-and-methods)
  - [Object Hierarchy](#object-hierarchy)
  - [Calling Methods](#calling-methods)
  - [Accessing Properties](#accessing-properties)
- [Score Representation](#score-representation)
- [Working with Musical Elements](#working-with-musical-elements)
- [Advanced Features](#advanced-features)
  - [Sparse Arrays](#sparse-arrays)
  - [Dictionary Objects](#dictionary-objects)
  - [User Properties](#user-properties)
  - [Indirection](#indirection)
- [Complete Syntax Reference](#complete-syntax-reference)
- [Global Constants](#global-constants)
- [Best Practices](#best-practices)
- [Cross-Reference Guide](#cross-reference-guide)

---

## Overview

ManuScript is a simple, object-oriented programming language designed specifically for writing plugins for Sibelius | Ultimate. It is based on Simkin, an embedded scripting language, and has been extended with music-specific concepts.

<!-- CLAUDE_SKIP_START -->
### Key Characteristics

- **Interpreted**: No compilation required; runs on any platform
- **Object-oriented**: Works with musical objects (Score, Staff, Bar, Note, etc.)
- **Dynamically typed**: Variables can hold any type of data
- **Music-focused**: Built-in understanding of musical concepts
- **Integrated**: Editing tools built into Sibelius
<!-- CLAUDE_SKIP_END -->

### Basic Plugin Structure

Every plugin consists of:
- **Methods**: The actual program code (minimum: Initialize and Run)
- **Dialogs**: Optional user interface layouts
- **Data**: Optional global variables that persist between runs

---

## Language Basics

### Syntax Overview

ManuScript syntax is similar to C/C++ and Java:

```manuscript
// Every statement must end with a semicolon
x = 5;
y = x + 3;

// Blocks are enclosed in braces
if (x > 0) {
    Sibelius.MessageBox("Positive");
}

// Methods are called with parentheses
score = Sibelius.ActiveScore;
staff = score.NthStaff(1);
```

### Variables and Data Types

#### Variable Naming Rules

Variables can contain letters, digits, or underscore (`_`), but cannot start with a digit:

```manuscript
myVariable      // Valid
my_var_2        // Valid
_private        // Valid
2ndVariable     // INVALID - starts with digit
```

#### Dynamic Typing

Variables in ManuScript are **dynamically typed** - they can hold any type of data:

```manuscript
x = 56;                     // x holds an integer
x = "now this is text";     // x now holds a string
x = Sibelius.ActiveScore;   // x now holds a Score object
```

#### Data Types

ManuScript supports four main types:

1. **Integer**: Whole numbers
   ```manuscript
   count = 42;
   negative = -10;
   ```

2. **Floating Point**: Decimal numbers
   ```manuscript
   ratio = 3.14159;
   half = 0.5;
   ```

3. **String**: Text enclosed in double quotes
   ```manuscript
   name = "John Smith";
   note = "Middle C";
   ```

4. **Object**: Musical elements or other complex data
   ```manuscript
   score = Sibelius.ActiveScore;
   staff = score.NthStaff(1);
   ```

#### Type Conversion

ManuScript automatically converts between types when needed:

```manuscript
// Number to string
x = 1 + 1;
Sibelius.MessageBox(x);         // Displays "2"

// String to number (if the string starts with a number)
x = 1 + "5";                    // x = 6
y = 1 + "abc";                  // y = 1 (non-numeric text = 0)
```

#### String Escape Sequences

Special characters in strings:

```manuscript
text = "Line one\nLine two";    // \n = newline
quote = "He said \"Hello\"";    // \" = double quote
single = "It\'s working";       // \' = single quote
path = "C:\\Users\\Name";       // \\ = backslash
```

### Comments

```manuscript
// Single-line comment - everything after // is ignored

/* Multi-line comment
   Can span multiple lines
   Useful for longer explanations */

x = 5; // Comments can follow code on the same line

Sibelius /* even in the middle of code! */ .MessageBox("Hi");
```

### Statements

#### Assignment

```manuscript
x = 10;
name = "Sibelius";
score = Sibelius.ActiveScore;
```

#### Method Calls

```manuscript
Sibelius.MessageBox("Hello");
bar.AddText(0, "pizz.", "Technique");
staff = score.NthStaff(1);
```

#### Blocks

Blocks group multiple statements:

```manuscript
{
    x = 1;
    y = 2;
    z = x + y;
}
```

---

## Expressions and Operators

### Arithmetic Operators

**Important**: ManuScript evaluates operators **strictly left-to-right**, unlike most languages!

```manuscript
a + b       // Addition
a - b       // Subtraction
a * b       // Multiplication
a / b       // Division
a % b       // Remainder (modulo)
-a          // Negation
(a)         // Parentheses for grouping
```

**Examples:**

```manuscript
result = 2 + 3 * 4;         // = 20 (not 14!)
result = 2 + (3 * 4);       // = 14 (use parentheses to override)

// Integer vs. floating-point division
x = 3 / 2;                  // = 1 (integer division)
x = 3.0 / 2;                // = 1.5 (floating-point division)
x = 3 / 2.0;                // = 1.5 (floating-point division)
```

**Rounding Functions:**

```manuscript
x = Round(3.7);             // x = 4
x = RoundUp(3.2);           // x = 4
x = RoundDown(3.9);         // x = 3
```

### Comparison Operators

```manuscript
a = b       // Equal to
a != b      // Not equal to
a < b       // Less than
a > b       // Greater than
a <= b      // Less than or equal
a >= b      // Greater than or equal
```

**Examples:**

```manuscript
if (x = 5) {
    // x equals 5
}

if (count > 10) {
    // count is greater than 10
}
```

### Logical Operators

```manuscript
a and b     // Both must be true
a or b      // At least one must be true
not(a)      // Logical NOT (reverses true/false)
```

**Examples:**

```manuscript
if (x > 0 and x < 10) {
    // x is between 0 and 10
}

if (x = 1 or x = 2) {
    // x is either 1 or 2
}

if (not(finished)) {
    // finished is false
}
```

### String Operations

```manuscript
// Concatenation (joining strings)
text = "Hello" & " " & "World";     // "Hello World"
number = "Value: " & 42;            // "Value: 42"

// You CANNOT use + for strings!
text = "Hello" + "World";           // WRONG - treats as numbers!
```

---

## Control Flow

### if/else Statements

**Syntax:**

```manuscript
if (condition) {
    // statements
} else {
    // statements
}
```

**Braces are required**, even for single statements!

**Examples:**

```manuscript
// Simple if
if (x > 0) {
    Sibelius.MessageBox("Positive");
}

// if-else
if (x = 4) {
    text = x & ".";
} else {
    text = x & " potato,";
}

// Nested if-else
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

### while Loops

Repeats statements while a condition is true:

```manuscript
while (condition) {
    // statements
}
```

**Examples:**

```manuscript
x = 1;
while (x < 5) {
    Sibelius.MessageBox("x = " & x);
    x = x + 1;
}

// Prints: x = 1, x = 2, x = 3, x = 4
```

**Warning**: Make sure the condition eventually becomes false, or you'll have an infinite loop!

```manuscript
// INFINITE LOOP - BAD!
x = 1;
while (x > 0) {
    Sibelius.MessageBox(x);
    x = x + 1;  // x keeps increasing, never goes below 1!
}
```

### for Loops

Repeats with a counter variable:

```manuscript
for variable = start to end [step increment] {
    // statements
}
```

**Important**: The loop stops **before** reaching the `end` value!

**Examples:**

```manuscript
// Count from 1 to 4 (stops before 5)
for i = 1 to 5 {
    Sibelius.MessageBox(i);
}
// Prints: 1, 2, 3, 4

// Count by twos
for i = 0 to 10 step 2 {
    Sibelius.MessageBox(i);
}
// Prints: 0, 2, 4, 6, 8

// Count backwards
for i = 10 to 0 step -1 {
    Sibelius.MessageBox(i);
}
// Prints: 10, 9, 8, 7, 6, 5, 4, 3, 2, 1
```

### for each Loops

Iterates over objects in a collection:

```manuscript
for each [Type] variable in collection {
    // statements
}
```

**Examples:**

```manuscript
// Iterate through staves in a score
score = Sibelius.ActiveScore;
for each staff in score {
    Sibelius.MessageBox("Staff " & staff.ShortInstrumentName);
}

// Iterate through bars in a staff
for each bar in staff {
    // do something with each bar
}

// Iterate through bar objects in a bar
for each obj in bar {
    // do something with each object
}

// Specify the type of object to iterate
for each NoteRest n in score {
    n.AddNote(60);  // Add middle C to every chord
}
```

**Type specifiers** allow you to skip levels in the object hierarchy:

```manuscript
// Without type specifier - gets staves only
for each item in score {
    // item is a Staff
}

// With type specifier - gets all NoteRests in entire score
for each NoteRest n in score {
    // n is a NoteRest
}
```

### switch Statements

Multi-way branch based on a value:

```manuscript
switch (expression) {
    case (value1) {
        // statements
    }
    case (value2) {
        // statements
    }
    default {
        // statements if no case matches
    }
}
```

**Example:**

```manuscript
switch (note.Accidental) {
    case (DoubleSharp) {
        Sibelius.MessageBox("Double sharp");
    }
    case (DoubleFlat) {
        Sibelius.MessageBox("Double flat");
    }
    case (Sharp) {
        Sibelius.MessageBox("Sharp");
    }
    case (Flat) {
        Sibelius.MessageBox("Flat");
    }
    default {
        Sibelius.MessageBox("Natural");
    }
}
```

---

## Objects and Methods

### Object Hierarchy

ManuScript is **object-oriented**. Everything in a score is an object with properties and methods.

```
Sibelius (application)
  └── Score
        ├── Staff
        │     └── Bar
        │           └── BarObject (NoteRest, Text, Clef, etc.)
        │                 └── Note (in NoteRest)
        └── SystemStaff
              └── Bar
                    └── BarObject (system text, rehearsal marks, etc.)
```

### Calling Methods

Methods are called using dot notation:

```manuscript
object.MethodName(parameter1, parameter2, ...);
```

**Examples:**

```manuscript
// Call a method on the Sibelius application
Sibelius.MessageBox("Hello");
Sibelius.New();

// Call a method on a score
score = Sibelius.ActiveScore;
staff = score.NthStaff(1);
score.CreateInstrument("Flute");

// Call a method on a bar
bar = staff.NthBar(1);
bar.AddText(0, "pizz.", "Technique");
```

### Accessing Properties

Properties are accessed using dot notation (without parentheses):

```manuscript
value = object.PropertyName;
object.PropertyName = newValue;
```

**Examples:**

```manuscript
// Read properties
title = score.Title;
staffCount = score.StaffCount;
pitch = note.Pitch;

// Write properties
score.Title = "My New Piece";
note.Pitch = 60;  // Middle C
```

---

## Score Representation

### The Score Hierarchy

A Sibelius score is organized hierarchically:

**Score** → **Staff** → **Bar** → **BarObject**

#### Getting a Score

```manuscript
score = Sibelius.ActiveScore;  // The currently active score
```

#### Getting a Staff

Staves are numbered from 1 (top staff):

```manuscript
staff = score.NthStaff(1);     // First staff
staff = score.NthStaff(2);     // Second staff
```

#### Getting a Bar

Bars are numbered from 1 within each staff:

```manuscript
bar = staff.NthBar(1);         // First bar
bar = staff.NthBar(5);         // Fifth bar
```

#### The System Staff

System objects (titles, tempo, rehearsal marks) are stored in a special hidden staff:

```manuscript
sys = score.SystemStaff;       // Get system staff
bar = sys.NthBar(1);           // Get first bar of system staff
```

### Rhythmic Positions

Every object in a bar has a **rhythmic position** that indicates where it is in the bar.

**Units**: 1/256ths of a quarter note (so a quarter note = 256 units)

```manuscript
// Using numeric values
bar.AddText(0, "Start", "Technique");      // At bar start
bar.AddText(256, "Text", "Technique");     // After 1 quarter
bar.AddText(512, "Text", "Technique");     // After 2 quarters

// Using named constants (much clearer!)
bar.AddText(0, "Start", "Technique");
bar.AddText(Quarter, "Text", "Technique");
bar.AddText(Half, "Text", "Technique");
```

---

## Working with Musical Elements

### Notes, Rests, and Chords

In Sibelius, a **NoteRest** object can represent:
- A **rest** (0 noteheads)
- A **note** (1 notehead)
- A **chord** (2+ noteheads)

```manuscript
// Get a NoteRest
noterest = bar.NthBarObject(0);

// Check what it is
if (noterest.NoteCount = 0) {
    // It's a rest
}
if (noterest.NoteCount = 1) {
    // It's a single note
}
if (noterest.NoteCount > 1) {
    // It's a chord
}

// Access individual notes in a chord
for each note in noterest {
    pitch = note.Pitch;
    name = note.Name;
}

// Get highest and lowest notes
highest = noterest.Highest;
lowest = noterest.Lowest;
```

### Adding Text

#### Staff Text

```manuscript
bar.AddText(position, text, style);
```

Common staff text styles:
- `"Technique"` - Performance instructions (pizz., arco, mute, etc.)
- `"Expression"` - Expressive text (dolce, espress., con brio, etc.)
- `"Plain"` - Plain text

**Example:**

```manuscript
staff = score.NthStaff(1);
bar = staff.NthBar(1);
bar.AddText(0, "pizz.", "Technique");
bar.AddText(Quarter, "arco", "Technique");
```

#### System Text

For system-wide text (titles, tempo, etc.), use the system staff:

```manuscript
sys = score.SystemStaff;
bar = sys.NthBar(1);
bar.AddText(0, "Allegro", "Tempo");
bar.AddText(0, "My Title", "Title");
```

Common system text styles:
- `"Tempo"` - Tempo markings
- `"Title"` - Main title
- `"Subtitle"` - Subtitle
- `"Composer"` - Composer name
- `"Metronome mark"` - Metronome markings

---

## Advanced Features

### Sparse Arrays

JavaScript-style arrays that can hold any type of data:

```manuscript
// Create an array
arr = CreateSparseArray(1, 2, 3, 4, 5);
empty = CreateSparseArray();  // Empty array

// Access elements (zero-based)
first = arr[0];               // Gets 1
second = arr[1];              // Gets 2

// Modify elements
arr[0] = 10;
arr[10] = "value";            // Creates 11th element

// Array properties and methods
length = arr.Length;          // Get length
arr.Length = 20;              // Set length (pads with null)
arr.Push(6, 7, 8);           // Add to end
last = arr.Pop();            // Remove and return last element

// Get only populated indices
arr2 = arr.ValidIndices;

// Negative indices access from end
last = arr[-1];              // Last element
penultimate = arr[-2];       // Second-to-last
```

### Dictionary Objects

Hash tables for storing key-value pairs:

```manuscript
// Create a dictionary
dict = CreateDictionary("name", "John", "age", 30);
empty = CreateDictionary();

// Access values
name = dict["name"];         // "John"
age = dict.age;              // 30 (alternate syntax)

// Set values
dict["city"] = "New York";
dict.country = "USA";

// Store complex objects
dict["scores"] = CreateSparseArray(95, 87, 92);

// Return multiple values from a method
GetInfo() {
    return CreateDictionary("name", "John", "age", 30);
}

info = GetInfo();
Sibelius.MessageBox(info.name);  // "John"
```

### User Properties

Attach custom properties to any object:

```manuscript
// Create a user property
obj._property:myCustomProp = "some value";

// Access user property
value = obj.myCustomProp;

// Check if property exists (returns null if not)
if (obj._property:myCustomProp != null) {
    // Property exists
}

// Get all property names
names = obj._propertyNames;

// Example: Mark objects as processed
for each NoteRest n in selection {
    n._property:processed = true;
}

// Later, check if processed
for each NoteRest n in bar {
    if (n._property:processed = true) {
        // Skip already processed notes
    }
}
```

### Indirection

Use `@` to treat a string as a variable or method name:

```manuscript
varName = "myVariable";
myVariable = 42;
x = @varName;                // x = 42

methodName = "DoSomething";
@methodName();              // Calls DoSomething()

// Create "pseudo-arrays" using indirection
for i = 1 to 10 {
    name = "item" & i;      // "item1", "item2", etc.
    @name = i * 10;         // Creates item1=10, item2=20, etc.
}
```

---

## Complete Syntax Reference

### Statement Types

```manuscript
// Assignment
variable = expression;

// Method call
object.Method(parameters);

// Block
{
    statement1;
    statement2;
}

// if statement
if (condition) {
    statements;
}

// if-else statement
if (condition) {
    statements;
} else {
    statements;
}

// while loop
while (condition) {
    statements;
}

// for loop
for variable = start to end {
    statements;
}

for variable = start to end step increment {
    statements;
}

// for each loop
for each variable in collection {
    statements;
}

for each Type variable in collection {
    statements;
}

// switch statement
switch (expression) {
    case (value1) {
        statements;
    }
    case (value2) {
        statements;
    }
    default {
        statements;
    }
}
```

### All Operators

```manuscript
// Arithmetic
a + b       // Addition
a - b       // Subtraction
a * b       // Multiplication
a / b       // Division
a % b       // Modulo (remainder)
-a          // Negation

// Comparison
a = b       // Equal
a != b      // Not equal
a < b       // Less than
a > b       // Greater than
a <= b      // Less than or equal
a >= b      // Greater than or equal

// Logical
a and b     // Logical AND
a or b      // Logical OR
not(a)      // Logical NOT

// String
a & b       // Concatenation

// Object
a.b         // Property access
a.b()       // Method call

// Indirection
@a          // Variable indirection

// Array
a[i]        // Array/dictionary access
```

---

## Global Constants

### Note Values (in 1/256ths of a quarter note)

```manuscript
// American terms
Breve = 2048
Whole = 1024
Half = 512
Quarter = 256
Eighth = 128
Sixteenth = 64
ThirtySecond = 32
SixtyFourth = 16
HundredTwentyEighth = 8

// British terms
Breve = 2048
Semibreve = 1024
Minim = 512
Crotchet = 256
Quaver = 128
Semiquaver = 64
Demisemiquaver = 32
Hemidemisemiquaver = 16

// Dotted values
DottedBreve = 3072
DottedWhole = 1536
DottedHalf = 768
DottedQuarter = 384
DottedEighth = 192
DottedSixteenth = 96
DottedThirtySecond = 48
DottedSixtyFourth = 24

// (British dotted equivalents also available)
```

### Accidentals

```manuscript
DoubleFlat = -2
Flat = -1
Natural = 0
Sharp = 1
DoubleSharp = 2
```

### Clef Types

```manuscript
ClefTreble
ClefAlto
ClefTenor
ClefBass
ClefTreble8va
ClefBass8va
ClefTreble8vaBassa
ClefBass8vaBassa
ClefTreble15ma
ClefTreble15maBassa
ClefSoprano
ClefMezzoSoprano
ClefBaritone
ClefSubBass
ClefPercussion
ClefTab
```

### Line Styles

```manuscript
LineStyleSolid
LineStyleDashed
LineStyleDotted
LineStyleTrillFlat
LineStyleTrillNatural
LineStyleTrillSharp
// ... and many more
```

---

## Best Practices

### 1. Always Check Syntax

Use the "Check Syntax" button before running your plugin to catch obvious errors.

### 2. Use Named Constants

```manuscript
// BAD - hard to understand
bar.AddText(384, "text", "Technique");

// GOOD - clear and maintainable
bar.AddText(DottedQuarter, "text", "Technique");
```

### 3. Use Meaningful Variable Names

```manuscript
// BAD
s = Sibelius.ActiveScore;
t = s.NthStaff(1);
b = t.NthBar(1);

// GOOD
score = Sibelius.ActiveScore;
staff = score.NthStaff(1);
bar = staff.NthBar(1);
```

### 4. Comment Your Code

```manuscript
// Get the active score and first staff
score = Sibelius.ActiveScore;
staff = score.NthStaff(1);

// Add pizzicato markings to first 4 bars
for i = 1 to 5 {
    bar = staff.NthBar(i);
    bar.AddText(0, "pizz.", "Technique");
}
```

### 5. Use Proper Indentation

```manuscript
// Makes structure clear
for each staff in score {
    for each bar in staff {
        for each NoteRest n in bar {
            // Do something
        }
    }
}
```

### 6. Handle Edge Cases

```manuscript
// Check if score is active
score = Sibelius.ActiveScore;
if (score = null) {
    Sibelius.MessageBox("No score is open!");
    return;
}

// Check if there are enough bars
if (staff.BarCount < 10) {
    Sibelius.MessageBox("Need at least 10 bars!");
    return;
}
```

### 7. Use Trace for Debugging

```manuscript
trace("Starting plugin...");
trace("Staff count: " & score.StaffCount);
trace("Processing bar " & i);
```

### 8. Don't Add/Remove During Iteration

```manuscript
// BAD - can't add/remove while iterating
for each obj in bar {
    bar.AddText(0, "text", "Technique");  // ERROR!
}

// GOOD - collect first, then modify
objArray = CreateSparseArray();
for each obj in bar {
    objArray.Push(obj);
}
// Now safe to add/remove
```

---

<!-- CLAUDE_SKIP_START -->
## Cross-Reference Guide

### Related Documentation

- **[QUICK_START_GUIDE.md](QUICK_START_GUIDE.md)** - 5-10 minute tutorial for beginners
- **[01_API_Reference.md](01_API_Reference.md)** - Complete object and method reference
- **[02_Architecture_Overview.md](02_Architecture_Overview.md)** - How Sibelius represents music
- **[03_Core_Concepts.md](03_Core_Concepts.md)** - Detailed explanations of concepts
- **[04_Patterns_And_Best_Practices.md](04_Patterns_And_Best_Practices.md)** - Design patterns and optimization
- **[05_Working_Examples.md](05_Working_Examples.md)** - 20+ complete code examples
- **[06_Advanced_Topics.md](06_Advanced_Topics.md)** - Advanced techniques
- **[07_Error_Handling_And_Debugging.md](07_Error_Handling_And_Debugging.md)** - Debugging strategies
- **[08_Troubleshooting_Guide.md](08_Troubleshooting_Guide.md)** - Common problems and solutions

### Quick Topic Finder

**Want to...**
- **Create your first plugin?** → [QUICK_START_GUIDE.md](QUICK_START_GUIDE.md)
- **Look up an object or method?** → [01_API_Reference.md](01_API_Reference.md)
- **Understand score structure?** → [02_Architecture_Overview.md](02_Architecture_Overview.md)
- **Learn about loops and conditionals?** → [03_Core_Concepts.md](03_Core_Concepts.md)
- **See working code examples?** → [05_Working_Examples.md](05_Working_Examples.md)
- **Fix an error?** → [07_Error_Handling_And_Debugging.md](07_Error_Handling_And_Debugging.md)
- **Solve a specific problem?** → [08_Troubleshooting_Guide.md](08_Troubleshooting_Guide.md)

---

**Version**: 1.0
**Last Updated**: 2025
**Source**: Based on ManuScript Language Guide for Sibelius | Ultimate
**File**: `C:\Dev\+Sibelius Plugins+\+ManuScript_Language_Guide+.md`
<!-- CLAUDE_SKIP_END -->
