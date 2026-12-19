# Student Management Program

A simple terminal program written in Rust. It stores, adds, searches, deletes, sorts, and saves a list of students to a file.

[![Rust](https://github.com/yadigar89/telebe-proqrami/actions/workflows/rust.yml/badge.svg)](https://github.com/yadigar89/telebe-proqrami/actions)

## Running the program

## Menu

1. List of students
2. Add a student
3. Save to file
4. Search for a student
5. Delete a student
6. Update age
7. Sort by age
8. Count of students older than a given age
9. Exit

## Data storage

Data is stored in the `telebeler.txt` file with one student per line:

When the program starts, the file is read. If the file does not exist, it starts with an empty list.

## Tests

## Topics learned

Rust: struct, enum, Result, file reading/writing, modules, tests, traits, iter/filter/map.