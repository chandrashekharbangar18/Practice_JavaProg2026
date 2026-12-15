# JavaProject

A plain Java practice project with a starter application and standalone exercises.

## Project layout

- `src\Main.java` - starter application.
- `01_Practice_Java_Prog\Prog1.java` - basic console-output exercise.
- `02_LogicalProg\01_String_Reverse.java` - logical-programming exercise.
- `.vscode\` - VS Code Java project and launch settings.

## Run

From the project directory, compile and run the starter application:

```powershell
javac -d out src\Main.java
java -cp out Main
```

The exercise files can be compiled and run independently:

```powershell
javac -d out 01_Practice_Java_Prog\Prog1.java
java -cp out Prog1

javac -d out 02_LogicalProg\01_String_Reverse.java
java -cp out StringReverse
```
