# Chess Game Project

## A Functional Console Chess Game in C#

This is a guided project developed during the [C# COMPLETO Programação Orientada a Objetos + Projetos](https://www.udemy.com/course/programacao-orientada-a-objetos-csharp/) course, designed to put the C# and Object-Oriented Programming concepts covered throughout the lessons into practice.

This application runs in the Windows Console and serves as a hands-on implementation of Object-Oriented Programming (OOP) principles, game state management, and custom exception handling in C#.

---

## How to Run

### Prerequisites

* [.NET 10 SDK](https://dotnet.microsoft.com/download) installed on your machine.

* A Windows console/terminal (recommended for proper console rendering and colors) or an IDE such as **Visual Studio**.

### Running via Terminal / CLI

1. Clone the repository:

   ```bash
   git clone https://github.com/RenanTelini/Chess-Game-Project.git
   ```

2. Navigate to the project folder containing the `.csproj` file (for example, `ChessConsole`):

   ```bash
   cd Chess-Game-Project/ChessConsole
   ```

3. Run the application:

   ```bash
   dotnet run
   ```

   > **Note:** Alternatively, you can run the application from any directory by copying the full path to the `.csproj` file on your machine and executing:
   > ```bash
   > dotnet run --project "C://file path/Chess Console/ChessConsole.csproj"
   > ```

### Running via Visual Studio

1. Open the project/solution file in **Visual Studio**.

2. Ensure the console project is set as the startup project.

3. Press `F5` (with debugging) or `Ctrl + F5` (without debugging) to build and run the application.

---

## Screenshots

| **Starting the Game** | **Possible Moves Highlight** |
| :---: | :---: |
| ![Starting Position](images/Chess%20Game%20-%20Start%20Game.png) | ![Queen Movement](images/Chess%20Game%20-%20Queen%20movement.png) |
| **Piece Capture & Scoreboard** | **Special Moves (Queenside Castling)** |
| ![Queen Capturing Rook](images/Chess%20Game%20-%20Queen%20catch%20rook.png) | ![Queenside Castling](images/Chess%20Game%20-%20Queenside%20castling.png) |
| **Self-Check Validation** | **Checkmate** |
| ![Self-Check Prevention](images/Chess%20Game%20-%20You%20cannot%20put%20yourself%20in%20check.png) | ![Checkmate](images/Chess%20Game%20-%20Checkmate.png) |

---

## Features

### Core Gameplay
- **8x8 Chessboard:** Classic board layout with standard initial piece placement.
- **Two-Player Turn-Based System:** Alternates turns between White and Black pieces, clearly displaying the current turn and active player.
- **Coordinate-Based Input:** Intuitive origin and target position selection using standard chess coordinates (e.g., `e2` to `e4`).
- **Move Highlighting:** Visually highlights all valid destination squares on the console board once a piece is selected.
- **Capture Tracking:** Tracks and displays captured pieces for both players throughout the match.

### Rules & Special Moves
- **Standard Piece Movements:** Complete movement logic for King, Queen, Rook, Bishop, Knight, and Pawn.
- **Pawn Mechanics:** Supports initial two-square advance and diagonal captures.
- **Castling:** Supports both Kingside (short) and Queenside (long) castling.
- **En Passant:** Implements the special pawn capture rule.
- **Pawn Promotion:** Automatically promotes a pawn upon reaching the opposite end of the board.

### Match State Control
- **Check & Checkmate Detection:** Automatically evaluates board states to detect check and declare checkmate.
- **Self-Check Prevention:** Validates moves by simulating them beforehand, preventing players from making moves that leave their own King in check (`"You cannot put yourself in check!"`).

---

## Chess Pieces

Each piece is represented by a dedicated class inheriting from a common base structure, encapsulating its specific movement rules:

- **King (`King.cs`):** Moves one square in any direction; handles castling logic.
- **Queen (`Queen.cs`):** Combines rook and bishop movements across ranks, files, and diagonals.
- **Rook (`Rook.cs`):** Moves horizontally and vertically across unoccupied squares.
- **Bishop (`Bishop.cs`):** Moves diagonally across unoccupied squares.
- **Knight (`Knight.cs`):** Moves in an "L" shape, capable of jumping over other pieces.
- **Pawn (`Pawn.cs`):** Moves forward, captures diagonally, and handles initial double-steps and *en passant*.

---

## Technologies & Concepts Practiced

- **Language:** C# (Console Application)
- **OOP & C# Fundamentals Applied:**
  - **Classes & Objects:** Modeling real-world chess entities (board, pieces, positions, match).
  - **Inheritance & Abstraction:** Using an abstract base class (`Piece`) to define shared properties and enforce a contract for concrete pieces.
  - **Polymorphism & Method Overriding:** Overriding `PossibleMoves()` in each piece subclass to compute specific valid trajectories.
  - **Encapsulation:** Restricting direct state mutation through proper access modifiers and constructors.
  - **Multidimensional Arrays:** Representing the 8x8 board matrix and boolean matrices for possible moves.
  - **Collections (`HashSet<Piece>`):** Efficiently managing active and captured pieces on the board.
  - **Enums:** Defining piece colors (`Color.cs`) cleanly and type-safely.
  - **Custom Exception Handling:** Throwing and catching `BoardException` to handle invalid coordinates, illegal moves, and rule violations gracefully without crashing the application.

---

## Project Architecture

The codebase is organized into namespaces separating game logic, board representation, enumerations, exceptions, and console rendering:

```text
Chess-Game-Project/
├── imagens/
│   ├── Chess Game - Start Game.png
│   ├── Chess Game - Queen movement.png
│   ├── Chess Game - Queen catch rook.png
│   ├── Chess Game - Queenside castling.png
│   ├── Chess Game - You cannot put yourself in check.png
│   └── Chess Game - Checkmate.png
└── ChessConsole/
    ├── Entities/
    │   ├── Chessboard/      # Core board mechanics (Board.cs, Piece.cs, Position.cs)
    │   ├── Chess/           # Chess rules, match control, and pieces (ChessMatch.cs, ChessPosition.cs, King.cs, etc.)
    │   └── Enums/           # Game enumerations (Color.cs)
    ├── Exceptions/          # Custom domain exceptions (BoardException.cs)
    ├── Screen.cs            # Console UI rendering and board formatting
    └── Program.cs           # Application entry point and main game loop
```
---

## Known Limitations

While the game is fully playable from start to checkmate, it was built with an educational focus and does not implement every official FIDE rule:

- **Automatic Pawn Promotion:** When a pawn reaches the final rank, it is automatically promoted to a Queen. Players cannot choose to underpromote to a Rook, Bishop, or Knight.
- **Castling Validation:** The current implementation does not fully verify whether the squares the King passes through or lands on during castling are under attack by an opponent's piece.
- **Stalemate Detection:** Draw by stalemate (when a player is not in check but has no legal moves) is not implemented.
- **Draw Conditions:** Advanced draw rules such as the fifty-move rule, threefold repetition, or insufficient material are not implemented.
- **Move History:** The application does not record or export match history using standard algebraic notation.

---

## Future Improvements

- Add an interactive prompt allowing players to choose the promotion piece (Queen, Rook, Bishop, or Knight).
- Enhance castling validation to ensure the King never crosses or finishes on an attacked square.
- Implement stalemate and draw condition checks.
- Add a move log displaying algebraic notation alongside the board.
- Implement unit tests to validate piece trajectories and edge-case board states.

---

## Learning Experience

Developing this project provided practical experience in translating complex domain rules into clean, modular object-oriented code. Key takeaways include structuring multi-layered applications, using polymorphism to eliminate conditional complexity in piece movements, and designing defensive game loops using custom exceptions and state rollback mechanisms.