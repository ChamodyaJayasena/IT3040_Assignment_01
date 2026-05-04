# Chat-style Singlish to Sinhala Translator - Automation Testing

## Project Overview
This project contains an automated testing suite for a Singlish-to-Sinhala chat translator. The purpose of these tests is to identify 50 specific scenarios where the translation engine fails to correctly convert informal chat-style Singlish into the corresponding Sinhala script. This repository fulfills the requirements for **IT3040 - Assignment 1**.

## Features
*   **Automated Testing**: Uses Playwright to interact with the web interface.
*   **Excel Integration**: Reads test cases from an Excel file and writes actual results and pass/fail status back to the file.
*   **Coverage**: Includes at least two test cases for each of the 24 required Singlish input types.

## Installation
1. Clone this repository.
2. Install the required Python libraries:
   ```bash
   pip install playwright pandas openpyxl
