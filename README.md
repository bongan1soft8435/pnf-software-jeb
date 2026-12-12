<h1 align="center">Pnf Software Jeb - Android Reverse Engineering Suite for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-ffa500?style=flat&labelColor=161b22" alt="Release v1.0"></p>

<p align="center"><i>Pnf Software Jeb - Android decompiler, Dalvik bytecode analysis, ARM native code debugging</i></p>

<p align="center"><img src="./assets/cover.png" alt="Pnf Software Jeb on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Download and Install</h2>

<p align="center">
  <a href="https://bongan1soft8435.github.io/pnf-software-jeb/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Pnf Software Jeb

Pnf Software Jeb is a commercial reverse engineering and decompilation environment from Pnf Software, built for Android application analysis on Windows. It combines Dalvik bytecode decompilation, native ARM code inspection, and interactive Java debugging in a single workbench.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Quad-core x86-64 | 8-core x86-64 |
| RAM | 8 GB | 16 GB or more |
| GPU or network | No GPU required, license activation needs network | Wired network for license server |
| Storage | 2 GB free | 10 GB free SSD |
| Product-specific | Valid Jeb license key | Floating license server for teams |

## Recipes

### Recipe 1: Decompile an APK to Java source

Open a packaged Android app and read its decompiled Java output.
​
1. Choose File, then Open, and select the target `.apk` file.
2. Wait for the analysis progress dialog to finish indexing classes.
3. Expand the bytecode tree in the left panel and pick a class.
4. Switch to the Decompiler tab to read the reconstructed Java.

**Gotcha:** Obfuscated apps may produce decompiler warnings, so cross-check against the bytecode view.

### Recipe 2: Trace a method across smali and Java views

Follow one method's logic in both representations without losing your place.

1. Open the class in the Decompiler tab.
2. Right-click the method signature and choose Show in Bytecode.
3. Inspect the smali instructions in the bytecode pane.
4. Use the navigation history buttons to return to the Java view.

**Gotcha:** Inlined or synthetic methods can shift line mappings, so verify offsets before setting breakpoints.

### Recipe 3: Analyze native ARM libraries in an APK

Inspect `libarm64-v8a` shared objects loaded by the application.

1. Load the APK and expand the native libraries node in the project tree.
2. Double-click a `.so` file to open it in the disassembly view.
3. Navigate to exported functions via the Symbols panel.
4. Rename functions with the context menu to keep your notes.

**Gotcha:** Stripped libraries expose few symbols, so start from cross-references at JNI entry points.

### Recipe 4: Set up interactive Java debugging on a device

Attach Jeb's debugger to a running app on a connected Android device.

1. Enable USB debugging on the device and confirm it appears in the Debugger configuration.
2. Open Debugger, then Attach, and select the target process.
3. Set breakpoints in the Decompiler tab by clicking the gutter.
4. Step through execution and inspect locals in the Variables panel.

**Gotcha:** Apps with `android:debuggable="false"` reject attachment unless the manifest is patched first.

### Recipe 5: Export decompiled sources for offline review

Save reconstructed Java files to disk for reading outside the workbench.
​
1. Select the package or class node in the project tree.
2. Choose File, then Export, and pick the Java source option.
3. Choose a destination folder and confirm the export settings.
4. Open the exported `.java` files in any editor.

**Gotcha:** Decompiler output is reconstruction, not original source, so comments and formatting will differ.

### Recipe 6: Search strings and API calls across the whole APK

Find where a URL or API method is referenced throughout the app.

1. Press Ctrl+Shift+F to open the global search dialog.
2. Enter the string or method signature and scope the search to the project.
3. Review hits in the results panel and double-click one.
4. Jump to each reference using the cross-reference list.

**Gotcha:** String encryption and reflection hide references, so search bytecode constants as a fallback.

## FAQ

### Does Jeb handle both DEX and native ARM code in the same project?

Yes. A single APK project exposes Dalvik classes and bundled `.so` libraries side by side, so you can move between Java and ARM views without reopening files.

### Can I run Jeb against multiple APK versions for comparison?

You can open separate projects for each build and use the diff tooling to compare decompiled classes between them.

### Which Android versions' bytecode does the decompiler support?

The Dalvik decompiler covers DEX formats produced across modern Android releases, including multidex APKs and split APK sets.

### Does the debugger require a rooted device?

No root is needed. Debugging relies on the standard Android debug bridge, provided the target app is debuggable.

## Notes

Jeb is a commercial product of Pnf Software. Android, Java, and Windows are trademarks of their respective owners. Feature availability and licensing terms follow the vendor's published documentation.

<!-- m:6cd7d9df15 -->
