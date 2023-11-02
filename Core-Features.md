This page keeps a record on all potential features identified to toggle based on system metrics. Note that not all features must be binary, hence some feature settings can also exist on a spectrum between min and max.


| Feature                | Description                                                                                                 | Type      | Flexibility | Resource          | Impact  |                                                                     |
|------------------------|-------------------------------------------------------------------------------------------------------------|-----------|-------------|--------------------|---------|
| Real-time Code Compilation | Compiles code as it’s written, providing immediate feedback on errors or successful compilation.           | Binary    | Dynamic     | Compute-Intensive | Low | 
| Error Checking         | Identifies and highlights syntax or logical errors in the code as students type.                            | Spectrum  | Dynamic     | Compute/Memory    | Moderate| 
| Code Analysis          | Performs deeper analysis of code for optimization, potential vulnerabilities, or code smells.                | Binary    | Dynamic     | Compute-Intensive | Moderate| 
| Scheduled Tasks        | Tasks like automatic grading or code validation that are scheduled to run at certain times.                  | Binary    | Static      | Compute/Memory    | Moderate| 
| Auto-Formatting        | Automatically formats written code according to predefined style guidelines.                                | Binary    | Dynamic     | Compute-Intensive | Low     | 
| Non-Essential Widgets  | Toggles widgets like calculators or additional tools that are not core to the IDE’s functionality.           | Binary    | Dynamic     | Compute/Memory    | Low     | 
| Data Polling           | Adjusts the frequency at which the IDE checks for updates or new data.                                      | Spectrum  | Dynamic     | Network-Intensive | Moderate| 
