This page keeps a record on all potential features identified to toggle based on system metrics. Note that not all features must be binary, hence some feature settings can also exist on a spectrum between min and max.


| Feature                   | Description                                                                                                  | Type     | Alternative     |
|---------------------------|--------------------------------------------------------------------------------------------------------------|----------|-----------------|
| Real-time Code Execution  | Executes code as it’s written, providing immediate feedback on errors or successful compilation. 	 	   | Binary   | On-Demand       |
| On-Demand Code Execution  | Executes code as it's requested by the client via explicit request			. 	 	   | Binary   | Timeout         |
| Compilation regulation    | Compiles code with different regulation levels; only for compiled languages				   | Spectrum | Smaller amount  |
| Autocompletion            | Creates suggestions for code based on current editor content   						   | Binary   | Client          |
| Error Checking            | Identifies and highlights syntax or logical errors in the code as students type.                             | Spectrum | Client          |
| Code Analysis             | Performs deeper analysis of code for optimization, potential vulnerabilities, or code smells.                | Binary   | Client          |
| Auto-Formatting           | Automatically formats written code according to predefined style guidelines.                                 | Binary   | Client          |
| Data Polling              | Adjusts the frequency at which the IDE checks for updates or new data.                                       | Spectrum | Lower frequency |
| Non-Essential Widgets     | Toggles widgets like calculators or additional tools that are not core to the IDE’s functionality.           | Binary   | None            |

### Compilation regulation

To show this option we take the C language as example. The Gnu Compiler GCC offers several compile options that can affect optimization and resource usage. Here are some common options:

<ul>
 <li>O0: No optimization (fastest compilation time, highest resource usage at runtime)</li>
 <li>O1: Moderate optimization (balance between compilation time and runtime performance)</li>
 <li>O2: More optimization (recommended for production builds, a good balance of optimization and resource usage)</li>
 <li>O3: Maximum optimization (longest compilation time, can improve or sometimes degrade runtime performance)</li>
 <li>Os: Optimize for size (minimizes executable size, can be useful for resource-constrained environments)</li>
 <li>Ofast: Disregards strict standards compliance, focuses on speed (can lead to faster code, but with potential side effects)</li>
</ul>

<ul>
 <li>Higher optimization levels (-O2, -O3, -Ofast) generally consume more CPU and memory during compilation but can result in faster executing code</li>
 <li>Lower optimization levels (-O0, -O1) are quicker to compile but may lead to less efficient runtime performance</li>
 <li>Optimization for size (-Os) is a good compromise when executable size is a concern</li>
</ul>

One has to test the overall combined compilation and execution time to be able to order these options regarding resource consumption. Then we are able to create a spectrum of options and to switch from one option to the other based on overall system load.
