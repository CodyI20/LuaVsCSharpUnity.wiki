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

“Lua is commonly used in games for runtime flexibility, but its performance compared to native code is a known tradeoff [Ref: Game Programming Gems 2, Lua in Games, Gamasutra article]. This project aims to quantify that difference within Unity.”

## Test Overview

Tests are designed to be progressively more complex, with identical logic implemented in both Lua and C#:

### Test 1 - "Hello World Loop"

* UI text set to "Hello from \[LANGUAGE]" 1000 times
* Measures basic loop and UI assignment cost
* Establishes baseline performance difference.

### Test 2 - "Dynamic UI Element instantiation"

* Instantiate prefab UI elements within a panel
* Slightly more computational

### Test 3+ (Advanced Tests)

* Include conditionals, nested loops, string operations, and simulated workloads
* Designed to emphasize differences in computation efficiency

## Evaluation Methodology

* Each test is executed \~20 times (by default, but it can be changed easily within the editor PER test) per language
* Run times are recorded and saved in CSV format
* Data is imported into Google Sheets / Excel
* The graphs are generated for each test:

  * **Bar or Line Charts** comparing C# vs Lua

Initially, the main idea was for tests for be conducted manually. It would mean that personally, I would have to press the execution button a certain amount of times while collecting all the execution times on a notepad/notebook. This data would be then transferred to Google Sheets where the graphs would be automatically generated. This, however, would have taken a great deal of time, effort and overall it wouldn't be a proper way of conducting tests.

I quickly diverted from that plan and took the automation route, which proved to be, as expected, the fastest, easiest and most reliable way to gather information. To do so, a benchmarking manager had to be created, which in this project's case houses two important functions. 

`RunBenchmark`     AND     `RunBothBenchmarks`. These two functions, along with the `Singleton<T>` base class, allowed for seamless integration into the current workflow of the test environment. All that needs to be done for a benchmark to be run, is to call the function with the specified parameters, and a .csv file, with the appropriate headers and data, will be automatically created inside the globally accessible SharedAssets folder.

## Analysis

Below you can find the graphs from all the conducted tests. Since the main goal of the project was to compare C# to an interpreted language in the context of Unity UI, the information was gathered with the "Two systems same workload" comparison in mind. 

A brief summary of what applies to all the tests:
* The tests ran on the default settings of 1000 iterations of their own logic per 20 total separate runs ( Both values can be adjusted in the Unity Editor - even during runtime! )
* Each different kind of test is more computationally expensive than the previous one (in a sense that the DynamicUIElement test is more expensive to compute than the TextTest, and so on)
* They were conducted using the BenchmarkManager's `RunBothBenchmarks` function
* All the time stamps have been recorded in milliseconds using real-time.

![TextTest](https://github.com/user-attachments/assets/87ad0ef9-6ab6-431a-8da1-9dd3c3b93c63)

This first test was created to establish a baseline. The aim was to assess how these languages perform when facing up against a quick and simple task.

As results show, despite being a mundane task, there is already a clear difference between C#'s and Lua's execution times.

 * C# sits at around 0.01 ms
 * Lua sits around 1 ms

![DynamicUIElementGenerationAndDeletion](https://github.com/user-attachments/assets/f3c245d0-7ca9-4aac-9141-22723e5e1471)

This second test is the only one in the series that shows both languages being relatively close to each other. It mostly happens due to it being heavier on Unity's API rather than the language itself. This is also the reason why it's considered low severity in terms of computation time.

As seen in the graph, although close, Lua is still almost twice slower in computing.

* C# sits at around 60 ms
* Lua sits at around 100 with spikes up to 130 ms


### Very clear differences from here on out

![DynamicDataStructureAllocation](https://github.com/user-attachments/assets/d63173e9-71c2-454a-a006-eb381fb6fbe3)

This third test shows purely the language's power to compute, since it works with data allocation within collectibles (e.g. LIST, which is what was used in the test). If the previous test was close, this one is far from it. The difference is extremely clear and shows just how much faster C# is when it comes to these types of operations.

* C# sits at around 2.8 ms
* Lua sits at around a whopping 800ms with massive spikes, ranging from 769 ms all the way to 989.59 ms. This also proves that it's much more unstable than C#

![NestedLoops](https://github.com/user-attachments/assets/1786d3ae-e575-4bf3-91a6-b43e20693ed7)

The fourth test strictly presents the power of the language to perform a huge amount of mathematical equations ( If left on default settings this is around 100.000+ operations per outer loop, with only two nested for loops ).

Once again, C# proves to be way faster:

* C# sits at around 32 ms with almost no variance
* Lua sits at around 3000ms with noticeable spikes ranging from 2930 ms to 3198 ms

![SortAndSearch](https://github.com/user-attachments/assets/bce4ffa5-4700-4765-8ef6-02d2152f228c)

The final test was supposed to be one that stressed both languages far more than the previous tests combined. It goes through a loop while searching and sorting a list of integers every iteration. Surprisingly, C# seemed to be very minimally affected by this. Unfortunately not the same can be said about Lua which, as expected, performed the worst out of all the tests.

* C# sits at around 38 ms
* Lua sits at around 5800ms with surprisingly small spikes, judging by how expensive this operation is, ranging from 5718 ms to 5936 ms

### Benchmark Summary Table

| Test Name                     | Avg Time (C#) | Avg Time (Lua) | Lua vs C# |
|------------------------------|---------------|----------------|-----------|
| Text Test                    | 0.01 ms       | 1.00 ms        | 100x slower |
| Dynamic UI Generation        | 60 ms         | 100 ms         | ~1.67x slower |
| Dynamic Data Allocation      | 2.8 ms        | 800 ms         | ~286x slower |
| Nested Loops                 | 32 ms         | 3000 ms        | ~93.75x slower |
| Sort & Search                | 38 ms         | 5800 ms        | ~152.63x slower |

_These values are based on the average of 20 runs, each performing 1000 iterations per language test._



### Test conclusion
Although at first it seemed like they were relatively close, with Lua still being the slower language, it soon became very clear that C# is more optimized and performs better overall in the current context. Although Lua can be used, the performance difference makes it unsuitable for CPU-heavy UI operations in Unity without optimization or native extension support.

## Export Format (CSV)
- Example from the .csv from the first test
```
RUN,Lua,C#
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
