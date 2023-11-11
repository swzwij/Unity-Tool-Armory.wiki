# Sheets - Spreadsheet Reader

---

## Overview

Sheets is a C# class designed to facilitate the reading and processing of CSV data within the Unity game engine. This utility is particularly useful for handling spreadsheet data exported to CSV format.

---

## Installation

To use Sheets, follow these steps:

1. Copy the `Sheets.cs` file into your Unity project's scripts directory.
2. Ensure that your CSV files are placed in the `Resources` folder.

---

## Usage

| Function| Description|
| ------------- |-------------|
| Read              | Reads a CSV file from the Unity Resources folder and returns the data from the CSV file as a list of dictionaries, where each dictionary represents a row of data with column headers as keys. |
| GetValue          | Retrieves the value at a specified row index and under a given header in a CSV file and returns the value if found; otherwise, logs an error and returns null.|
| GetRowValues      | Retrieves the values of a specific row from a CSV file parsed into an array and returns an array containing the values of the specified row, or an empty array if the index is out of bounds.|
| GetCollumValues   | Retrieves the values of a specific column (header) from a CSV file parsed into a collection of dictionaries and returns an array containing the values of the specified column, or an array of null values if the header is not found.|