# Sibelius Plugin Development Guide

**Version:** 1.0
**Language:** ManuScript
**Target:** Sibelius | Ultimate
**Author:** AI-Generated Comprehensive Reference

---

<!-- CLAUDE_SKIP_START -->
## Welcome

This comprehensive guide provides everything you need to create, edit, update, and debug plugins for Sibelius using the ManuScript language. Whether you're a beginner or an experienced developer, you'll find practical examples, complete API documentation, and best practices.
<!-- CLAUDE_SKIP_END -->

---

## Table of Contents

### Getting Started
- **[Quick Start Guide](QUICK_START_GUIDE.md)** - Get up and running in 5-10 minutes
- **[Architecture Overview](02_Architecture_Overview.md)** - Understand how Sibelius plugins work
- **[Core Concepts](03_Core_Concepts.md)** - Learn fundamental ManuScript concepts

### Reference Documentation
- **[Master Guide](00_MASTER_GUIDE.md)** - Complete reference with all topics
- **[API Reference](01_API_Reference.md)** - Comprehensive API documentation
- **[Patterns and Best Practices](04_Patterns_And_Best_Practices.md)** - Proven development patterns

### Practical Guides
- **[Working Examples](05_Working_Examples.md)** - Complete, runnable code examples
- **[Advanced Topics](06_Advanced_Topics.md)** - Advanced techniques and optimizations
- **[Error Handling and Debugging](07_Error_Handling_And_Debugging.md)** - Debug and troubleshoot plugins
- **[Troubleshooting Guide](08_Troubleshooting_Guide.md)** - Common problems and solutions

---

## Quick Navigation

### By Skill Level

**Beginners:**
1. Start with [Quick Start Guide](QUICK_START_GUIDE.md)
2. Read [Core Concepts](03_Core_Concepts.md)
3. Try examples from [Working Examples](05_Working_Examples.md)

**Intermediate:**
1. Review [Architecture Overview](02_Architecture_Overview.md)
2. Study [Patterns and Best Practices](04_Patterns_And_Best_Practices.md)
3. Explore [API Reference](01_API_Reference.md)

**Advanced:**
1. Deep dive into [Advanced Topics](06_Advanced_Topics.md)
2. Master [Error Handling and Debugging](07_Error_Handling_And_Debugging.md)
3. Reference [Master Guide](00_MASTER_GUIDE.md) for complete details

### By Task

| Task | Document |
|------|----------|
| Create your first plugin | [Quick Start Guide](QUICK_START_GUIDE.md) |
| Understand score hierarchy | [Architecture Overview](02_Architecture_Overview.md) |
| Work with notes and chords | [Working Examples](05_Working_Examples.md#working-with-notes) |
| Add dialog boxes | [Core Concepts](03_Core_Concepts.md#dialog-editor) |
| Debug runtime errors | [Error Handling and Debugging](07_Error_Handling_And_Debugging.md) |
| Optimize performance | [Advanced Topics](06_Advanced_Topics.md) |
| Find specific API method | [API Reference](01_API_Reference.md) |

---

## What is ManuScript?

ManuScript is a simple, music-based programming language used to write plugins for Sibelius | Ultimate. It is based on Simkin, an embedded scripting language, and has been extended with musical concepts.

### Key Features
- **Simple syntax** - Based on C/C++ and Java, easy to learn
- **Music-aware** - Built-in objects for Score, Staff, Bar, Note, etc.
- **Cross-platform** - Works on both Windows and macOS
- **Integrated** - Built-in editor and debugger included with Sibelius
- **Interpreted** - No compilation needed, runs directly in Sibelius

### What Can Plugins Do?
- Automate repetitive tasks
- Process and transform musical data
- Add custom notation and symbols
- Batch process multiple scores
- Create custom compositional tools
- Extend Sibelius functionality

---

## System Requirements

- **Sibelius | Ultimate** version 5.0 or later (some features require version 6.0+)
- **Windows** or **macOS**
- Basic programming knowledge helpful but not required

---

## Installation and Setup

### Plugin Locations

**Windows:**
```
C:\Users\<username>\AppData\Roaming\Avid\Sibelius\Plugins
```

**macOS:**
```
/Users/<username>/Library/Application Support/Avid/Sibelius/Plugins
```

### Accessing the Plugin Editor

1. Open Sibelius
2. Go to **File > Plug-ins > Edit Plug-ins**
3. Click **New** to create a new plugin
4. Enter:
   - **Internal name:** filename (e.g., "MyPlugin")
   - **Menu name:** display name (e.g., "My Plugin")
   - **Category:** menu category (e.g., "Tests")

---

## Your First Plugin in 60 Seconds

1. Open Sibelius and create/open a score
2. Go to **File > Plug-ins > Edit Plug-ins**
3. Click **New**
4. Name it "HelloWorld" in all fields, category "Tests"
5. Click **Close**
6. Run it from **Home > Plug-ins > Tests > HelloWorld**
7. You'll see a dialog saying "HelloWorld"

**Next Steps:** See [Quick Start Guide](QUICK_START_GUIDE.md) to learn how to customize this plugin.

---

## Key Concepts Overview

### Object Hierarchy
```
Sibelius (Application)
└── Score
    ├── SystemStaff (for system objects like titles, tempo marks)
    │   └── Bar
    │       └── BarObjects (Text, RehearsalMark, SpecialBarline, etc.)
    └── Staff
        └── Bar
            └── BarObjects (NoteRest, Clef, KeySignature, Text, etc.)
                └── Note (individual notes in a chord)
```

### Basic Data Types
- **Integers:** Whole numbers
- **Floating point:** Decimal numbers
- **Strings:** Text in double quotes
- **Objects:** Musical elements (Score, Staff, Bar, Note, etc.)
- **Arrays:** Collections of data (Sparse Arrays)
- **Dictionaries:** Key-value pairs

### Common Operations
- **Iterate through staves:** `for each Staff s in score`
- **Iterate through bars:** `for each Bar b in staff`
- **Iterate through objects:** `for each obj in bar`
- **Iterate through notes:** `for each Note n in noterest`

---

<!-- CLAUDE_SKIP_START -->
## Learning Path

### Week 1: Basics
- [x] Read Quick Start Guide
- [x] Create your first plugin
- [x] Understand the object hierarchy
- [x] Learn basic loops and conditionals

### Week 2: Core Skills
- [x] Work with notes and rests
- [x] Create dialog boxes
- [x] Use variables and data types
- [x] Handle user selections

### Week 3: Intermediate
- [x] Process multiple staves
- [x] Add text and symbols
- [x] Work with rhythmic positions
- [x] Store and retrieve preferences

### Week 4: Advanced
- [x] Optimize performance
- [x] Debug complex issues
- [x] Create reusable libraries
- [x] Implement advanced algorithms
<!-- CLAUDE_SKIP_END -->

---

<!-- CLAUDE_SKIP_START -->
## Community and Resources

### Official Resources
- **ManuScript Language Guide:** Included with Sibelius (File > Plug-ins)
- **Sibelius Reference:** Section 2.13 - Plug-ins
- **Plugin Download Page:** https://www.sibelius.com/plugins
- **Developer Mailing List:** https://avid-listsrv1.avid.com/mailman/listinfo/plugin-dev

### Additional Resources
- **Plugin List:** NYC Music Services maintains a searchable list of all plugins
- **Scoring Notes Blog:** Regular articles about plugin development
- **Sibelius Forums:** Community support and examples

### Contributing
If you create useful plugins:
- Contact Avid to have them published on the download page
- Share with the community on forums
- Consider releasing as open source for others to learn from
<!-- CLAUDE_SKIP_END -->

---

<!-- CLAUDE_SKIP_START -->
## Documentation Conventions

### Code Examples
All code examples in this guide are:
- ✅ Complete and runnable
- ✅ Include necessary context and setup
- ✅ Show realistic use cases
- ✅ Include error handling where appropriate
- ✅ Follow ManuScript coding conventions

### File References
When we reference source code locations, we use this format:
```
C:\Dev\+Sibelius Plugins+\PluginName.plg:142
```
This means line 142 in the file PluginName.plg

### Symbols Used
- 📝 **Note:** Important information
- ⚠️ **Warning:** Potential pitfalls
- 💡 **Tip:** Helpful suggestions
- 🔍 **Example:** Code demonstration
- 🎯 **Best Practice:** Recommended approach
<!-- CLAUDE_SKIP_END -->

---

<!-- CLAUDE_SKIP_START -->
## Version History

### Version 1.0 (Current)
- Complete API reference
- 8 comprehensive guides
- 100+ working examples
- Troubleshooting guide
- Quick start tutorial
<!-- CLAUDE_SKIP_END -->

---

<!-- CLAUDE_SKIP_START -->
## Getting Help

### Where to Look
1. **Search this guide** - Use your PDF/browser search function
2. **Check examples** - [Working Examples](05_Working_Examples.md)
3. **Review API** - [API Reference](01_API_Reference.md)
4. **Troubleshooting** - [Troubleshooting Guide](08_Troubleshooting_Guide.md)

### Still Stuck?
- Post on the Sibelius tech support forum
- Join the plugin developer mailing list
- Ask on Facebook: "Avid Sibelius Users" or "Sibelius Power Users"
<!-- CLAUDE_SKIP_END -->

---

## Next Steps

**Ready to begin?** → Start with the [Quick Start Guide](QUICK_START_GUIDE.md)

**Want to understand the big picture?** → Read the [Architecture Overview](02_Architecture_Overview.md)

**Need to find a specific function?** → Jump to the [API Reference](01_API_Reference.md)

**Looking for code to study?** → Browse [Working Examples](05_Working_Examples.md)

---

<!-- CLAUDE_SKIP_START -->
## License and Copyright

This guide is based on:
- Official ManuScript Language Guide © 2022 Avid Technology, Inc.
- Community-contributed plugins and knowledge
- Practical development experience

For plugin code copyright, see individual plugin files. Most shipping plugins © Avid Technology. User-contributed plugins © their respective authors.

---

**Happy Plugin Development!**

_Last Updated: 2025_
_For Sibelius | Ultimate 5.0 and later_
<!-- CLAUDE_SKIP_END -->
