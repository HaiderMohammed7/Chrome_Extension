# Text-to-Binary Chrome Extension

A lightweight Chrome extension that converts text into binary and decodes binary back into readable text.

**CS50x 2024 — Week 10: Final Project**

**Project Demo:** [Watch on YouTube](https://www.youtube.com/watch?v=6zJvxZqhjFI)

## Overview

Text-to-Binary is a simple Chrome extension designed to help users understand and experiment with binary representation of text.

It provides a straightforward interface for converting text into binary code and decoding binary back into text. The extension works directly in the browser and does not require an internet connection.

Whether you are a student learning about binary systems or simply curious about how computers represent text, this extension provides a simple way to explore the concept.

## Features

- **Text to Binary:** Convert text into its binary representation.
- **Binary to Text:** Decode binary values back into readable text.
- **Copy Output:** Copy the generated output to the clipboard.
- **Simple Interface:** A clean and easy-to-use popup interface.
- **Offline Support:** All conversion operations run locally without requiring an internet connection.

## Example: Text to Binary

**Input:**
```text
Hello
```

**Output:**
```text
01001000 01100101 01101100 01101100 01101111
```

Each character is represented using an 8-bit binary value in this example.

| Character | ASCII (Decimal) | Binary |
|---|---:|---|
| H | 72 | 01001000 |
| e | 101 | 01100101 |
| l | 108 | 01101100 |
| l | 108 | 01101100 |
| o | 111 | 01101111 |

## Installation

The extension can be installed manually using Chrome's Developer Mode.

1. Download or clone this repository.
2. Extract the ZIP file if you downloaded it.
3. Open Google Chrome.
4. Navigate to `chrome://extensions`.
5. Enable **Developer mode**.
6. Click **Load unpacked**.
7. Select the project folder containing `manifest.json`.

The extension should now appear in your Chrome extensions list.

## How to Use

1. Click the extension icon in the Chrome toolbar.
2. Enter or paste your text into the input box.
3. Click **Translate to Binary** to convert the text into binary.
4. To decode binary, enter the binary values and click **Decode Binary**.
5. Click **Copy Output** to copy the generated result.

## Project Structure

```text
Chrome_Extension/
│
├── manifest.json
├── README.md
│
└── src/
    ├── background.js
    ├── translate.html
    ├── translate.css
    └── translate.js
```

### Key Files

- **manifest.json:** Contains the extension configuration and popup reference.
- **src/translate.html:** Defines the extension's popup interface.
- **src/translate.css:** Contains the styling for the popup.
- **src/translate.js:** Implements the text-to-binary and binary-to-text conversion logic.
- **src/background.js:** Background script placeholder.

## Technical Notes

- The extension uses JavaScript for text and binary conversion.
- Each character is converted using its character code and represented in binary.
- Binary values are separated by spaces for readability.
- The current implementation is designed around ASCII-compatible text and does not provide full UTF-8 encoding support.

## Why Binary?

Binary is the foundation of digital computing. Computers represent and process information using two states: `0` and `1`.

Text, images, videos, and other types of data are ultimately represented as binary information inside computer systems.

For example, the character `A` has an ASCII decimal value of `65`, which is represented in binary as:

```text
01000001
```

This extension provides a simple way to visualize how text can be represented using binary values.

---

**Created as part of CS50x 2024 — Week 10 Final Project.**
