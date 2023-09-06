
At Stackspot's App Studio, we are dedicated to providing developers with a versatile and developer-friendly experience. Our Application Stack covers a wide range of programming languages, each benefiting from our AI-driven enhancements.

## Embracing the AI-First Principle

We firmly believe in harnessing the power of artificial intelligence (AI) to elevate the developer experience. Our language support plugins are not just about simplifying coding tasks; they are designed with an "AI-first" approach. This means that we are always exploring how AI can enhance and optimize every aspect of the developer workflow.

## Supported Programming Languages

Here's a table summarizing the programming languages we support and the AI-driven enhancements they receive:

| Programming Language | Description                                     | AI-Driven Enhancements                                       |
|-----------------------|-----------------------------------------------|--------------------------------------------------------------|
| Java                  | Versatile, object-oriented language            | Intelligent code suggestions, performance optimizations, etc. |
| Python                | High-level language with readability           | Code analysis, predictive debugging, data processing, etc.   |
| .NET                  | Comprehensive ecosystem for applications       | Code quality improvements, task automation, recommendations |
| AngularJS             | JavaScript framework for dynamic web apps     | Component management, error detection, code generation, etc. |
| React                 | JavaScript library for UI                      | State management, rendering optimizations, component hints  |
| Node.js               | JavaScript runtime for server-side apps        | Asynchronous programming assistance, dependency management |

We are committed to the "AI-first" principle, ensuring that developers using any of these programming languages can benefit from intelligent tools and plugins. Whether you're building RESTful APIs, web applications, microservices, or cloud-native solutions, our AI-driven approach makes your development and deployment experience more thoughtful and more efficient.

If you have specific AI-related requirements or suggestions for our AI-enhanced language support plugins, please don't hesitate to reach out. Your feedback is invaluable as we continue to advance the boundaries of developer technology with AI.

# Best Practices: Folder Structure and Variable Naming Convention

This repository is organized into stacks dedicated to a specific framework or ecosystem solution. Each stack is divided into folders corresponding to different aspects of the chosen solution. The heart of each stack is the "base" plugin, which contains the essential requirements to kickstart a Java application development process.

## Folder Structure Example

```
stacks/
|-- spring-stack/
|   |-- base/
|   |   |-- ...
|   |-- web/
|   |   |-- ...
|   |-- data/
|       |-- ...
|-- microprofile-stack/
|   |-- base/
|   |   |-- ...
|   |-- security/
|   |   |-- ...
|   |-- messaging/
|       |-- ...
```

## Variable Naming Convention and Global Variables

We follow a specific variable naming convention to ensure consistency and simplicity across all projects within the Java stacks. All global variables are prefixed with "project_" and are essential for deploying your application. These variables provide crucial information about your project's configuration.

### Global Variable Table

We follow a specific variable naming convention to ensure consistency and simplicity across all projects within the Java stacks. All global variables are prefixed with "project_" and serve as essential components for deploying your application. These variables provide crucial information about your project's configuration.

This section overviews the global variables used within the Java stacks and their respective descriptions.

| Variable Name        | Description                                 | Value              |
|----------------------|---------------------------------------------|--------------------|
| project_name         | The name of the project                     | "{{ artifact_id }}"|
| project_package      | The package for code generation             | "{{ group_id }}.{{ artifact_id }}" |
| project_directory    | The directory where generated classes are placed | "{{ project_package \| replace('.', '/') }}" |
| project_language     | The primary programming language of the project | "java"             |
| project_build_tool  | The build tool used for automation          | "maven"            |
| project_source_encoding | The character encoding for the project   | "UTF-8"            |
| project_language_version | The Java version for the project      | "17"               |


## Available Stacks:

* [Java](https://github.com/stack-spot/supporting-content-app-java)