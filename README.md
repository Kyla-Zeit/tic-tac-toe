# Tic-Tac-Toe

A two-player Tic-Tac-Toe game built with C# and Windows Forms. X goes first, players take turns clicking squares on the 3x3 grid, and a message announces the winner or a tie. The board then resets for a new game.

This is a small learning project. Both players share one computer and mouse; there is no computer opponent and no score tracking.

## Build and run

This is a .NET Framework 4.8 project, so it builds and runs on Windows.

1. Install [Visual Studio 2022](https://visualstudio.microsoft.com/) with the
   ".NET desktop development" workload.
2. Open `TicTacToe\TicTacToe.sln`.
3. Press F5 to build and run.

From a Developer PowerShell for Visual Studio, the equivalent commands are:

```powershell
msbuild TicTacToe\TicTacToe.sln /p:Configuration=Release
.\TicTacToe\bin\Release\TicTacToe.exe
```

## Project layout

- `TicTacToe/Form1.cs` - turn handling, win and tie detection, and reset.
- `TicTacToe/Form1.Designer.cs` - the generated form layout.
- `TicTacToe/Program.cs` - application entry point.
