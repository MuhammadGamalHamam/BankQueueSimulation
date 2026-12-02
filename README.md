# BankQueueSimulation

> A bank queue simulation in C++ - enter customers, sort them by entry time and serve them across three windows with waiting-time statistics - built with C++ and Visual Studio.

![C++](https://img.shields.io/badge/C%2B%2B-Console-00599C)
![Visual Studio](https://img.shields.io/badge/Visual_Studio-2019-5C2D91)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6)

## What is it?

A console bank-queue simulation: you enter customers (ID, entry time, transaction period), the program sorts them by entry time with bubble sort, assigns each one to the least busy of three service windows, serves them, and prints per-window totals, "Window Performance" and grand averages. It is a data-structures exercise (doubly-linked list + queue), not a real bank system - there are no accounts, no balances and no persistence.

## Features

- `Customer` doubly-linked node (id, timeEntry, transactionPeriod, prev/next) with `Display()`
- `LinkedListed` doubly-linked list: Create, Add, Search, SearchAll, InsertionBefore/After, Deletion, DisplayAll
- `Queue` with front/rear, Enqueue/Dequeue and EmptyWindow; waiting time = sum of the transaction periods of the customers ahead
- `BubbleSort` sorts the entered list by entry time (ascending)
- `main()` loop: "Do you want to enter a new customer ? yes or no : ", then three windows (window1/2/3) serve the sorted customers - ties favour window1, then window2 - and the program prints per-window totals, Window Performance (total transaction / total customers), grand totals and averages

## Tech stack

| Layer | Technology |
|---|---|
| Language | C++ (single file, `Project/Source.cpp`, 411 lines, 9.5 KB) |
| Includes | Only `<iostream>` and `<string.h>` - no external libraries |
| IDE | Visual Studio - `Project.sln` is VS 2017 format, `Project.vcxproj` uses the v142 (VS 2019) toolset, Windows SDK 10.0, MultiByte charset, x86 + x64, Debug/Release |
| Storage | None - everything is in memory, no file I/O, no database |

## Getting started

```bash
git clone https://github.com/MuhammadGamalHamam/BankQueueSimulation.git
cd BankQueueSimulation
# Open Project.sln in Visual Studio and run (Debug/Release, Win32/x64)
```

## Project structure

```
Project.sln           # Solution (VS 2017 format)
Project/
  Project.vcxproj     # VS 2019 toolset v142, Windows SDK 10.0, MultiByte
  Source.cpp          # The whole program (411 lines)
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
