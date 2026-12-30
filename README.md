# Turn-Based Combat System

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Application](https://img.shields.io/badge/Type-Console%20Application-0284C7?style=for-the-badge)

A small C# console application targeting **.NET 8**. The program asks for a hero name, creates a battle session and delegates the encounter to BattleSystem.

## 📌 Table of Contents
- [Overview](#-overview)
- [How It Works](#-how-it-works)
- [Code Structure](#-code-structure)
- [Technology](#-technology)
- [Run Locally](#-run-locally)

## 🎯 Overview

This project is a compact object-oriented combat simulation. Its entry point gathers the player's hero name and starts the battle engine.

## ⚔️ How It Works

| Component | Responsibility |
|---|---|
| Program | Reads the hero name and starts the battle. |
| BattleSystem | Coordinates the battle flow. |
| Character | Base model for combat characters. |
| Hero | Player-controlled character. |
| Enemy | Enemy character model and behavior. |

## 🗂️ Code Structure

~~~text
Turn-BasedCombat/
├── Core/
│   └── BattleSystem.cs
├── Model/
│   ├── Character.cs
│   ├── Hero.cs
│   └── Enemy.cs
└── Program.cs
~~~

## 🧰 Technology

| Category | Technology |
|---|---|
| Language | C# |
| Runtime | .NET 8 |
| Application | Console |
| Design | Object-Oriented Programming |
| Project / Solution | Turn-BasedCombat.csproj, Turn-BasedCombatSystem.sln |

## 🚀 Run Locally

### Requirements
- .NET 8 SDK
- Windows, macOS or Linux

### Steps

~~~bash
git clone https://github.com/ahmadyoussefabuhassan/Turn-BasedCombatSystem.git
cd Turn-BasedCombatSystem
dotnet restore Turn-BasedCombat/Turn-BasedCombat.csproj
dotnet run --project Turn-BasedCombat/Turn-BasedCombat.csproj
~~~

Enter a hero name when prompted to begin the session.

---

**Maintainer:** Ahmad Youssef Abu Hassan
