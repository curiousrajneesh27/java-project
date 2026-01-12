# Java Project

A basic Java project setup with the following structure:

## Project Structure
```
.
├── src/           # Source files
│   └── Main.java  # Main application class
├── bin/           # Compiled .class files
├── lib/           # External libraries (.jar files)
└── .vscode/       # VS Code configuration
```

## Getting Started

### Prerequisites
- Java Development Kit (JDK) 8 or higher
- VS Code with Java Extension Pack

### Running the Project
1. Open the project in VS Code
2. Press F5 or use the Run button to execute Main.java
3. Alternatively, compile and run from terminal:
   ```
   javac -d bin src/Main.java
   java -cp bin Main
   ```

## Adding Libraries
Place any external JAR files in the `lib/` directory. They will be automatically included in the classpath.
