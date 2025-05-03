# Lua vs C# UI Benchmarking in Unity

## Project Motivation & Goals

This project was created as part of an academic evaluation to explore the **trade-offs of using embedded scripting languages**—specifically **Lua via MoonSharp**—inside the Unity game engine. Many large-scale applications and games utilize scripting layers for flexibility, modding, or runtime behavior changes. However, this flexibility comes at the cost of performance.

The central **research question** explored is:

> *“What is the computational cost of using Lua (embedded with MoonSharp) for UI-based operations in Unity compared to native C#?”*

### Objectives

* Build a test framework to run identical logic in Lua and C#.
* Allow side-by-side performance comparisons across several levels of computational complexity.
* Visualize performance differences through UI and exportable data (CSV).
* Analyze results using statistical tools (mean, stdev, charts).
* Justify when/why one system might be preferred over the other in real-world scenarios.

## Project Overview

This Unity application serves as a lightweight benchmarking tool designed to:

* Compare **runtime performance** between **native C#** and **Lua scripting via MoonSharp**
* Focus on **UI logic**, which is commonly scripted in games and apps
* Offer a **consistent, repeatable testing framework** with results that are measurable and exportable

The benchmark system allows the user to select a test, choose between Lua or C#, and run it for a defined number of iterations (e.g., 1000). It automatically times the execution of each run and logs the results into a structured `.csv` file that includes:

* Per-run execution times
* Readiness for importing into data analysis tools like Excel or Google Sheets<s>Summary statistics (average, min, max)</s>
* <s>Summary statistics (average, min, max)</s>

Results are displayed visually in the Unity UI, using a traffic-light color system to indicate performance severity (low, medium, high).

## Why Lua?

Lua is a lightweight, embeddable scripting language popular in the game industry. It is often used for:

* Game modding and customization (Used in games such as WoW and Roblox)
* Defining dialogue trees or event systems
* Allowing designers to write game logic without touching core code
* Dynamically loading and executing logic at runtime

Using Lua inside Unity is less common than in engines like Roblox or custom C++ engines, but with the **MoonSharp interpreter**, Lua becomes a viable option for Unity-based scripting.

## Test Overview

Tests are designed to be progressively more complex, with identical logic implemented in both Lua and C#:

### Test 1 - "Hello World Loop"

* UI text set to "Hello from \[LANGUAGE]" 1000 times
* Measures basic loop and UI assignment cost

### Test 2 - "Dynamic UI Element instantiation"

* Instantiate prefab UI elements within a panel
* Slightly more computational

### Test 3+ (Advanced Tests)

* Include conditionals, nested loops, string operations, and simulated workloads
* Designed to emphasize differences in computation efficiency

## Evaluation Methodology

* Each test is executed \~20 times (by default, but it can be changed easily within the editor PER test) per language
* Run times recorded and saved in CSV
* Data imported into Google Sheets / Excel
* Graphs generated for each test:

  * **Bar or Line Charts** comparing C# vs Lua
  * **Error Bars** based on standard deviation

## Export Format (CSV)

```
RUNS,LUA,C#
1,16.3593,0.1688
2,0.947,0.0067
...
20,0.968,0.0067
```

## Justification & Understanding

This benchmark suite meets the rubric requirements by:

* Providing **multiple comparative tests** with **consistent iterations** and **scaling complexity**
* Demonstrating **clear understanding** of embedded languages in game engines
* Using a **data-driven approach** to support conclusions
* Documenting the technical setup, logic structure, and export format for reproducibility

## Conclusion

This Unity project not only benchmarks Lua vs C# for UI tasks but also presents a useful academic and technical exploration into scripting performance. It can be extended to support other scripting engines or applied to real-world projects that need a data-driven evaluation of runtime efficiency.

---

For full source code, test definitions, and data files, visit the \[main].
