# Turn-Based Combat System — Circular Linked List Edition

![C#](https://img.shields.io/badge/C%23-239120?logo=csharp)
![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet)

A C# console-based tactical combat simulation between a player-controlled hero and procedurally generated enemies. The project focuses on object-oriented design and data-structure-driven turn management.

## Core Concepts
- **Circular turn rotation:** Uses a LinkedList-based sequence to cycle through active characters.
- **Dynamic removal:** Defeated characters are removed from the active combat list.
- **Battle history:** Defeated enemies are stored in a separate list for a final summary.
- **Polymorphism:** A shared Character base type is extended by Hero and Enemy.
- **LINQ:** Used for filtering and selecting valid targets.
- **Randomized encounters:** Enemy count and stats vary between sessions.

## Tech Stack
- C#
- .NET 8
- Object-Oriented Programming
- LinkedList&lt;T&gt; and List&lt;T&gt;
- LINQ

## Project Structure
```text
Turn_BasedCombat/
├── Core/
│   └── BattleSystem.cs
├── Model/
│   ├── Character.cs
│   ├── Hero.cs
│   └── Enemy.cs
└── Program.cs
```

## Run
1. Install the .NET 8 SDK.
2. Clone the repository:
   ```bash
   git clone https://github.com/ahmadyoussefabuhassan/Turn-BasedCombatSystem.git
   ```
3. Open the project in Visual Studio or run `dotnet run` from the project directory.

---
Author: Ahmad Youssef Abu Hassan.
