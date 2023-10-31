This page keeps a record on all potential features identified to toggle based on system metrics. Note that not all features must be binary, hence some feature settings can also exist on a spectrum between min and max.

| Feature                    | Binary/Spectrum | Static/Dynamic | Resource Dependency | User Impact | Scalability Scope | Description |
|----------------------------|-----------------|----------------|---------------------|-------------|------------------|-------------|
| Real-time Code Compilation | Binary          | Dynamic        | Compute-Intensive   | Critical    | Global           | Compiles code as it’s written, providing immediate feedback on errors or successful compilation. |
| Test Execution             | Binary          | Dynamic        | Compute-Intensive   | Moderate    | Global           | Runs predefined tests against students’ code submissions to validate correctness. |
| Error Checking             | Spectrum        | Dynamic        | Compute/Memory      | Moderate    | Individual       | Identifies and highlights syntax or logical errors in the code as students type. |
| Code Analysis              | Binary          | Dynamic        | Compute-Intensive   | Moderate    | Global           | Performs deeper analysis of code for optimization, potential vulnerabilities, or code smells. |
| Version Control            | Spectrum        | Static         | Storage-Intensive   | Moderate    | Global           | Allows students to save different versions of their code and revert back if needed. |
| File Operations            | Spectrum        | Dynamic        | Network-Intensive   | Low         | Global           | Includes uploading or downloading of assignment resources or submissions. |
| Statistics                 | Binary          | Dynamic        | Compute/Memory      | Low         | Global           | Displays real-time leaderboards or other statistics related to the exam performance. |
| Real-time Notifications    | Binary          | Dynamic        | Network-Intensive   | Low         | Global           | Sends instant alerts or notifications about test results, new assignments, etc. |
| Language Support           | Spectrum        | Static         | Compute-Intensive   | Moderate    | Global           | Supports various programming languages, which may vary in computational load for compilation or execution. |
| Scheduled Tasks            | Binary          | Static         | Compute/Memory      | Moderate    | Global           | Tasks like automatic grading or code validation that are scheduled to run at certain times. |
| Cloud Integration          | Binary          | Dynamic        | Network-Intensive   | Low         | Global           | Allows students to deploy and test code in a cloud environment directly from the IDE. |
| Outgoing Callbacks         | Binary          | Dynamic        | Network-Intensive   | Low         | Global           | Makes calls to third-party services for additional functionalities, such as code sharing. |
| Throttling                 | Spectrum        | Dynamic        | Network-Intensive   | Critical    | Global           | Limits the number of requests a user can make to the server in a given timeframe. |
| Resource-intensive APIs    | Binary          | Dynamic        | Compute/Memory      | Moderate    | Global           | APIs that provide extended functionalities but are heavy on resources. |
| Auto-Formatting            | Binary          | Dynamic        | Compute-Intensive   | Low         | Individual       | Automatically formats written code according to predefined style guidelines. |
| Database Caching           | Spectrum        | Static         | Memory-Intensive    | Moderate    | Global           | Temporarily stores frequently accessed data to reduce database reads. |
| API Rate Limiting          | Spectrum        | Dynamic        | Network-Intensive   | Low         | Global           | Restricts the number of calls made to external APIs to conserve resources. |
| Data Compression           | Spectrum        | Dynamic        | Compute-Intensive   | Low         | Global           | Compresses data sent to and from the server to reduce bandwidth usage. |
| Background Sync            | Binary          | Static         | Network-Intensive   | Low         | Global           | Syncs data in the background, ensuring data consistency without immediate user interaction. |
| Dynamic Data Fetching      | Spectrum        | Dynamic        | Network-Intensive   | Moderate    | Global           | Fetches data as needed rather than preloading, reducing initial load times. |
| Animation Reduction        | Spectrum        | Dynamic        | Compute/Memory      | Low         | Individual       | Reduces or disables UI animations to save computational resources. |
| Non-Essential Widgets      | Binary          | Dynamic        | Compute/Memory      | Low         | Individual       | Toggles widgets like calculators or additional tools that are not core to the IDE’s functionality. |
| Data Polling               | Spectrum        | Dynamic        | Network-Intensive   | Moderate    | Global           | Adjusts the frequency at which the IDE checks for updates or new data. |
| Feedback Forms             | Binary          | Dynamic        | Network-Intensive   | Low         | Global           | Enables or disables feedback or survey forms within the IDE. |

