# Text-to-Binary Chrome Extension

A Chrome extension for converting text to binary and binary back to text.

## Overview

Text-to-Binary Chrome Extension is a small browser extension project created as a CS50 Week 10 final project. It provides a simple interface for converting text into binary values and decoding binary values back into text.

## Features

- Convert text into binary.
- Decode binary values into text.
- Copy the output to the clipboard.
- Lightweight popup interface built with HTML, CSS, and JavaScript.

## Project Structure

```text
Chrome_Extension/
├── manifest.json
├── README.md
└── src/
    ├── background.js
    ├── translate.css
    ├── translate.html
    └── translate.js
```

## How It Works

The popup accepts text or binary input. Use **Translate to Binary** to convert text into binary, or **Decode Binary** to convert binary input back into text. The **Copy Output** button copies the displayed result.

## Installation (Developer Mode)

1. Download or clone this repository.
2. Open `chrome://extensions` in Google Chrome.
3. Enable **Developer mode**.
4. Select **Load unpacked**.
5. Choose the repository folder containing `manifest.json`.

## Project Status

The original uploaded repository did not contain a `manifest.json`. A minimal Manifest V3 file has now been added so Chrome can recognize the extension and load `src/translate.html) as its popup.

The manifest was reconstructed from the files currently available in this repository; it is not the recovered original manifest. The existing source files have been preserved without code changes as part of this cleanup.

## Original Project

Created as a CS50 Week 10 final project.
