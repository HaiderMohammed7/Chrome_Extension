# Text-to-Binary Chrome Extension

A Chrome extension for converting text to binary and binary back to text.

## Overview

Text-to-Binary Chrome Extension is a small browser extension project created as a CS50 Week 10 final project. It provides a simple interface for converting text into binary values and decoding binary values back into text.

## Features

- Convert text into binary.
- Decode binary values into text.
- Copy the output to the clipboard.
- Lightweight popup interface built with HTML, CSS, and JavaScript.

## Source Files

| File | Description |
| --- | --- |
| `translate.html` | Popup interface and controls. |
| `translate.css` | Popup styling. |
| `translate.js` | Text/binary conversion and clipboard interaction. |
| `background.js` | Placeholder for background processes; no background behavior is currently implemented. |

## How It Works

The popup accepts text or binary input. Use **Translate to Binary** to convert text into binary, or **Decode Binary** to convert binary input back into text. The **Copy Output** button copies the displayed result.

## Project Structure

The source files are currently kept together in the `Chrome extension/` directory. The repository is being reorganized, so this structure may change during cleanup.

## Project Status

This repository preserves the source files that were uploaded for the original student project. The current repository snapshot does not include a `manifest.json` file, so the extension's installable package is incomplete at this time. Installation instructions will be added after the manifest and required extension metadata are restored or verified.

## Original Project

Created as a CS50 Week 10 final project.

