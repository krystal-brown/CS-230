# CS-230 Operating Platforms

## GameRoom Management Application

### Overview

The GameRoom Management Application was developed as part of CS-230 at Southern New Hampshire University.

This project demonstrates object-oriented programming principles and software design patterns through a game management system that supports games, teams, and players using unique identifiers.

### Features

- Create and manage games
- Create and manage teams
- Create and manage players
- Generate unique IDs for entities
- Prevent duplicate game names
- Centralized game management

### Technologies Used

- Java
- Object-Oriented Programming (OOP)
- Singleton Design Pattern

### Project Structure

```text
src
├── Entity.java
├── Game.java
├── GameService.java
├── Player.java
├── Team.java
├── ProgramDriver.java
└── SingletonTester.java
```

### Key Concepts Demonstrated

#### Inheritance

The abstract Entity class provides common attributes and behavior that can be shared by other classes in the application.

#### Encapsulation

Each class manages its own data through methods and controlled access to attributes.

#### Singleton Pattern

GameService uses the Singleton design pattern to ensure there is only one instance responsible for managing game data.

### Learning Outcomes

This project strengthened my understanding of:

- Object-oriented design
- Inheritance
- Encapsulation
- Design patterns
- Java application development
- Software architecture

## Author

Krystal Brown  
Computer Science Student  
Southern New Hampshire University
