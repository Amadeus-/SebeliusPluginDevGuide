# Advanced Topics

**Advanced Techniques and Features**

---

## Table of Contents

- [User Properties in Depth](#user-properties-in-depth)
- [Indirection and Dynamic Code](#indirection-and-dynamic-code)
- [Advanced Array Operations](#advanced-array-operations)
- [Dictionary Advanced Usage](#dictionary-advanced-usage)
- [Performance Optimization](#performance-optimization)
- [Complex Algorithms](#complex-algorithms)
- [Preferences System](#preferences-system)

---

## User Properties in Depth

### Creating User Properties

Attach custom data to any object:

```manuscript
// Create a user property
obj._property:customName = value;

// Example: Mark notes as processed
for each NoteRest n in selection {
    n._property:processed = True;
    n._property:timestamp = "2025-01-15";
    n._property:userData = CreateDictionary("type", "flagged");
}
```

### Accessing User Properties

```manuscript
// Two ways to access
value = obj.customName;                    // Direct access
value = obj._property:customName;          // Explicit access

// Check existence (returns null if doesn't exist)
if (obj._property:customName = null) {
    // Property doesn't exist yet
    obj._property:customName = "default";
}
```

### Listing All Properties

```manuscript
// Get array of property names
names = obj._propertyNames;

for i = 0 to names.Length {
    propName = names[i];
    trace("Property: " & propName);
}
```

### Persistent Plugin Data

Store data between plugin runs:

```manuscript
Run() {
    // Initialize counter if it doesn't exist
    if (Self._property:runCount = null) {
        Self._property:runCount = 0;
    }

    // Increment and use
    runCount = runCount + 1;
    Sibelius.MessageBox("Plugin has been run " & runCount & " times");

    // Store configuration
    if (Self._property:config = null) {
        Self._property:config = CreateDictionary(
            "defaultDynamic", "mf",
            "defaultTempo", "Allegro"
        );
    }
}
```

### Advanced Pattern: Object Tagging System

```manuscript
// Tag objects with metadata
TagObject(obj, tagType, value) {
    if (obj._property:tags = null) {
        obj._property:tags = CreateDictionary();
    }

    tags = obj.tags;
    tags[tagType] = value;
}

// Get tag value
GetTag(obj, tagType) {
    if (obj._property:tags = null) {
        return null;
    }

    tags = obj.tags;
    return tags[tagType];
}

// Example usage
for each NoteRest n in selection {
    TagObject(n, "category", "important");
    TagObject(n, "priority", 5);
}

// Later, find tagged objects
for each NoteRest n in score {
    cat = GetTag(n, "category");
    if (cat = "important") {
        // Process important notes
    }
}
```

---

## Indirection and Dynamic Code

### Basic Indirection

Use `@` to treat strings as variable names:

```manuscript
// Create dynamic variable names
varName = "myVariable";
myVariable = 42;
x = @varName;  // x = 42

// Create "arrays" using indirection
for i = 1 to 10 {
    name = "item" & i;
    @name = i * 10;  // Creates item1=10, item2=20, etc.
}

// Access them later
for i = 1 to 10 {
    name = "item" & i;
    value = @name;
    trace("item" & i & " = " & value);
}
```

### Dynamic Method Calls

```manuscript
// Call methods by name
methodName = "DoSomething";
@methodName();  // Calls DoSomething()

// With parameters
methodName = "ProcessNote";
@methodName(note, 60);
```

### Pseudo-Arrays

Create array-like structures:

```manuscript
// Store values
StoreValue(name, index, value) {
    varName = name & "_" & index;
    @varName = value;
}

// Retrieve values
GetValue(name, index) {
    varName = name & "_" & index;
    return @varName;
}

// Usage
for i = 0 to 10 {
    StoreValue("pitches", i, 60 + i);
}

for i = 0 to 10 {
    pitch = GetValue("pitches", i);
    trace("Pitch " & i & " = " & pitch);
}
```

---

## Advanced Array Operations

### Array Algorithms

**Finding maximum:**
```manuscript
FindMax(arr) {
    if (arr.Length = 0) {
        return null;
    }

    max = arr[0];
    for i = 1 to arr.Length {
        if (arr[i] > max) {
            max = arr[i];
        }
    }
    return max;
}
```

**Filtering:**
```manuscript
FilterArray(arr, condition) {
    result = CreateSparseArray();

    for i = 0 to arr.Length {
        if (MeetsCondition(arr[i], condition)) {
            result.Push(arr[i]);
        }
    }

    return result;
}

// Usage
allNotes = CollectAllNotes(score);
highNotes = FilterArray(allNotes, "high");
```

**Mapping:**
```manuscript
MapArray(arr, transformFunc) {
    result = CreateSparseArray();

    for i = 0 to arr.Length {
        result.Push(Transform(arr[i]));
    }

    return result;
}
```

**Sorting (simple bubble sort):**
```manuscript
SortArray(arr) {
    n = arr.Length;

    for i = 0 to n {
        for j = 0 to n - i - 1 {
            if (arr[j] > arr[j + 1]) {
                // Swap
                temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
            }
        }
    }

    return arr;
}
```

### Multi-dimensional Arrays

```manuscript
// Create 2D array
Create2DArray(rows, cols, defaultValue) {
    arr = CreateSparseArray();

    for i = 0 to rows {
        row = CreateSparseArray();
        for j = 0 to cols {
            row.Push(defaultValue);
        }
        arr.Push(row);
    }

    return arr;
}

// Usage
grid = Create2DArray(10, 10, 0);
grid[5][5] = 42;  // Set middle cell
value = grid[5][5];  // Get middle cell
```

---

## Dictionary Advanced Usage

### Nested Dictionaries

```manuscript
// Create complex data structure
scoreData = CreateDictionary(
    "metadata", CreateDictionary(
        "title", "Symphony No. 1",
        "composer", "John Smith",
        "year", 2025
    ),
    "statistics", CreateDictionary(
        "noteCount", 1000,
        "barCount", 50,
        "duration", "15:30"
    )
);

// Access nested data
title = scoreData.metadata.title;
noteCount = scoreData.statistics.noteCount;
```

### Dictionary as Object Factory

```manuscript
// Create "class-like" objects
CreateNote(pitch, duration, voice) {
    return CreateDictionary(
        "pitch", pitch,
        "duration", duration,
        "voice", voice,
        "tags", CreateSparseArray()
    );
}

// Usage
notes = CreateSparseArray();
notes.Push(CreateNote(60, 256, 1));
notes.Push(CreateNote(64, 512, 1));
notes.Push(CreateNote(67, 256, 2));

// Access
for i = 0 to notes.Length {
    note = notes[i];
    trace("Pitch: " & note.pitch & " Duration: " & note.duration);
}
```

### Adding Methods to Dictionaries

```manuscript
// Define method
NoteToString(obj, pitch, duration) {
    return "Note: pitch=" & pitch & ", duration=" & duration;
}

// Create dictionary and add method
note = CreateDictionary("pitch", 60, "duration", 256);
note.SetMethod("toString", Self, "NoteToString");

// Call method
str = note.toString(note.pitch, note.duration);
trace(str);
```

---

## Performance Optimization

### Profiling Pattern

Measure performance:

```manuscript
Run() {
    startTime = Sibelius.GetMillisecondsSinceEpoch();

    // Your code here
    DoWork();

    endTime = Sibelius.GetMillisecondsSinceEpoch();
    elapsed = endTime - startTime;

    trace("Execution time: " & elapsed & " ms");
}
```

### Caching Strategy

```manuscript
// Cache expensive lookups
InitializeCache() {
    if (Self._property:cache = null) {
        Self._property:cache = CreateDictionary();
    }
}

GetFromCache(key) {
    InitializeCache();
    cache = Self.cache;

    if (cache._property:key != null) {
        return cache[key];  // Return cached value
    }

    // Calculate and cache
    value = ExpensiveCalculation(key);
    cache[key] = value;
    return value;
}
```

### Batch Operations

Process in batches:

```manuscript
ProcessInBatches(items, batchSize) {
    batches = CreateSparseArray();
    currentBatch = CreateSparseArray();

    for i = 0 to items.Length {
        currentBatch.Push(items[i]);

        if (currentBatch.Length = batchSize) {
            batches.Push(currentBatch);
            currentBatch = CreateSparseArray();
        }
    }

    // Add remaining items
    if (currentBatch.Length > 0) {
        batches.Push(currentBatch);
    }

    // Process each batch
    for i = 0 to batches.Length {
        ProcessBatch(batches[i]);
    }
}
```

---

## Complex Algorithms

### Interval Analysis

Find melodic intervals:

```manuscript
AnalyzeIntervals(staff) {
    intervals = CreateSparseArray();
    lastPitch = null;

    for each NoteRest n in staff {
        if (n.NoteCount > 0) {
            currentPitch = n.Highest.Pitch;

            if (lastPitch != null) {
                interval = currentPitch - lastPitch;
                intervals.Push(interval);
            }

            lastPitch = currentPitch;
        }
    }

    return intervals;
}

// Find largest interval
FindLargestInterval(intervals) {
    maxInterval = 0;

    for i = 0 to intervals.Length {
        absInterval = intervals[i];
        if (absInterval < 0) {
            absInterval = -absInterval;
        }

        if (absInterval > maxInterval) {
            maxInterval = absInterval;
        }
    }

    return maxInterval;
}
```

### Chord Analysis

Identify chord types:

```manuscript
AnalyzeChord(noterest) {
    if (noterest.NoteCount < 3) {
        return "not a chord";
    }

    // Get all pitches
    pitches = CreateSparseArray();
    for each note in noterest {
        // Normalize to single octave
        normalizedPitch = note.Pitch % 12;
        pitches.Push(normalizedPitch);
    }

    // Sort pitches
    pitches = SortArray(pitches);

    // Identify chord type
    if (IsMajorTriad(pitches)) {
        return "major";
    }
    if (IsMinorTriad(pitches)) {
        return "minor";
    }

    return "unknown";
}

IsMajorTriad(pitches) {
    if (pitches.Length < 3) {
        return False;
    }

    // Check intervals: root, major 3rd, perfect 5th
    interval1 = (pitches[1] - pitches[0]) % 12;
    interval2 = (pitches[2] - pitches[0]) % 12;

    return (interval1 = 4 and interval2 = 7);
}
```

### Pattern Matching

Find melodic patterns:

```manuscript
FindPattern(staff, pattern) {
    matches = CreateSparseArray();

    notes = CollectAllPitches(staff);

    for i = 0 to notes.Length - pattern.Length {
        if (MatchesPattern(notes, i, pattern)) {
            matches.Push(i);
        }
    }

    return matches;
}

MatchesPattern(notes, startIndex, pattern) {
    for i = 0 to pattern.Length {
        if (notes[startIndex + i] != pattern[i]) {
            return False;
        }
    }
    return True;
}

// Usage
pattern = CreateSparseArray(60, 62, 64, 65);  // C D E F
matches = FindPattern(staff, pattern);
trace("Found pattern " & matches.Length & " times");
```

---

## Preferences System

### Using Built-in Preferences.plg

Store plugin preferences persistently:

```manuscript
Run() {
    // Open preferences database
    result = Preferences.Open("MyPlugin", "020000");

    if (result >= 0) {
        // Load preferences
        defaultDynamic = Preferences.GetKey("DefaultDynamic");

        if (defaultDynamic = null) {
            // Set default if not found
            defaultDynamic = "mf";
            Preferences.SetKey("DefaultDynamic", defaultDynamic);
        }

        // Use preference
        trace("Default dynamic: " & defaultDynamic);

        // Close preferences
        Preferences.Close();
    }
}
```

### Storing Arrays

```manuscript
// Store array
arr = CreateSparseArray("pizz.", "arco", "mute");
Preferences.SetArray("TechniqueList", arr, -1);

// Retrieve array
retrieved = CreateArray();
size = Preferences.GetArray("TechniqueList", retrieved);
```

### Scoped Preferences

Different settings for different contexts:

```manuscript
// Switch scope
Preferences.SwitchScope("StaffSettings");

// Store local preference
Preferences.SetKey("DefaultStaffType", "Piano");

// Switch to different scope
Preferences.SwitchScope("ScoreSettings");
Preferences.SetKey("DefaultKey", "C major");
```

---

## Advanced Pattern: State Machine

```manuscript
// State machine for complex processing
InitializeStateMachine() {
    Self._property:state = "initial";
    Self._property:data = CreateDictionary();
}

RunStateMachine(score) {
    InitializeStateMachine();

    while (state != "complete") {
        switch (state) {
            case ("initial") {
                StateInitial(score);
            }
            case ("collecting") {
                StateCollecting(score);
            }
            case ("processing") {
                StateProcessing(score);
            }
            case ("finishing") {
                StateFinishing(score);
            }
        }
    }
}

StateInitial(score) {
    trace("State: Initial");
    // Initialize
    state = "collecting";
}

StateCollecting(score) {
    trace("State: Collecting");
    // Collect items
    state = "processing";
}

StateProcessing(score) {
    trace("State: Processing");
    // Process items
    state = "finishing";
}

StateFinishing(score) {
    trace("State: Finishing");
    // Finish up
    state = "complete";
}
```

---

**Version**: 1.0
**Last Updated**: 2025
**Source**: Based on ManuScript Language Guide for Sibelius | Ultimate

**Related Files**:
- [03_Core_Concepts.md](03_Core_Concepts.md) - Fundamental concepts
- [04_Patterns_And_Best_Practices.md](04_Patterns_And_Best_Practices.md) - Best practices
- [05_Working_Examples.md](05_Working_Examples.md) - Practical examples
