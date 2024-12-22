## Introduction
[Test Forge](https://github.com/varev-dev/test-forge) is an desktop application designed to simplify the process of creating tests for C++ developers. Using the Google Test framework, this application provides a comprehensive suite of tools to the creation and execution of various types of unit tests. 

The development of [Test Forge](https://github.com/varev-dev/test-forge) will follow a gradual roadmap. 
1. The initial phase focuses on a local version, enabling users to manage projects and generate tests directly on their computers.
2. Subsequent phases will introduce integration with an external database and server for centralized project management. 
3. Ultimately, the project aims to deliver a fully-featured web application and enhanced desktop version, unifying all functionalities.

## Objectives
Creating version of desktop application that allows to:
- Creating new tests projects.
- Generating test based on the provided source code. 
- Manage local projects with export-import functionality.
- Intuitive UI focused on simplicity and usability.

## Key Functionalities
1. **Project management** – Create, modify, and delete projects, enabling efficient management and organization of tests.
2. **Importing source code** – Receive source code files in `*.cpp` and `*.h` formats, which will later serve as the basis for tests.
3. **Code structure mapping** – Automatically process the source code into a clear and intuitive data structure.
4. **Tests management** – Create new unit test cases based on the mapped data, modify existing tests, and manage them.
5. **Report generation** – Executing tests and presenting the results and coverage in the form of a readable report.
6. **Project Migration** – Ability to export and import project, preserving source code, tests and generated reports.
7. **Basic Logging** – System logging tracking operations and errors, helping in debugging and monitoring application state.