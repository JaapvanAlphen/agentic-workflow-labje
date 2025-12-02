---
title: Task Manager CLI - MVP Implementation
version: 1.0
date_created: 2025-12-02
last_updated: 2025-12-02
---
# Implementation Plan: Task Manager CLI

A minimal task manager CLI application for quick demos. This implementation focuses on delivering the core MVP features: adding tasks, listing tasks, and completing tasks with a simple, maintainable codebase.

## Architecture and design

### High-Level Architecture
Following the layered architecture pattern with clear separation of concerns:

1. **Presentation Layer (CLI Interface)**
   - Command parser to handle user input
   - Output formatter for displaying tasks
   - Main entry point for the application

2. **Business Logic Layer**
   - Task model (data structure)
   - Task manager service (core business logic)
   - Validation and business rules

3. **Data Layer**
   - Repository pattern for data access
   - Initial implementation: in-memory storage
   - Design allows for future file-based persistence

### Key Design Decisions
- **Simplicity First**: MVP focuses on core functionality only
- **Layered Architecture**: Clear separation between CLI, business logic, and data
- **Repository Pattern**: Abstract storage to allow easy future enhancements
- **Test-First Approach**: Unit tests written before implementation (per custom instructions)

### Data Model
```rust
struct Task {
    id: usize,              // unique identifier
    description: String,    // task description
    completed: bool,        // completion status
}
```

### Task Numbering Logic
- Tasks displayed with decreasing numbers (newest = #1)
- Internal IDs remain sequential for uniqueness
- Display number = (total_tasks - index) when listing
- Example: 5 tasks → newest is #1, oldest is #5

## Tasks

### Phase 1: Project Setup and Core Structure
- [ ] Initialize Rust project with `cargo new task-manager`
- [ ] Set up project directory structure (src/models, src/repository, src/service, src/cli)
- [ ] Configure Cargo.toml with project metadata
- [ ] Create basic README with usage examples
- [ ] Set up .gitignore for Rust (target/, Cargo.lock for binaries)

### Phase 2: Data Layer (Test-First)
- [ ] Write tests for Task struct
- [ ] Implement Task struct with methods
  - [ ] new() constructor
  - [ ] is_completed() getter
  - [ ] complete() method
- [ ] Write tests for TaskRepository trait
- [ ] Define TaskRepository trait interface
- [ ] Implement MemoryRepository with Vec<Task>
  - [ ] add() - adds task and returns Result
  - [ ] get_all() - returns all tasks in decreasing order (newest first)
  - [ ] find_by_display_number() - converts display number to task
  - [ ] complete_task() - marks task complete by display number, returns Result

### Phase 3: Business Logic Layer (Test-First)
- [ ] Write tests for TaskManager service
- [ ] Implement TaskManager service
  - [ ] add_task(&mut self, description: String) -> Result<(), String>
  - [ ] list_tasks(&self) -> Vec<(usize, &Task)> (returns display number and task)
  - [ ] complete_task(&mut self, display_number: usize) -> Result<String, String>
  - [ ] Input validation (non-empty descriptions)
  - [ ] Verbose error handling with context

### Phase 4: Presentation Layer (Test-First)
- [ ] Write tests for command parser
- [ ] Implement Command enum (Add, List, Complete, Invalid)
- [ ] Implement parse_command(args: &[String]) -> Command
  - [ ] Parse 'add "description"' command
  - [ ] Parse 'list' command
  - [ ] Parse 'complete N' command
  - [ ] Handle invalid commands with helpful messages
- [ ] Write tests for output formatter
- [ ] Implement output formatter functions
  - [ ] format_task_list() - display with decreasing numbers
  - [ ] format_success_message()
  - [ ] format_error_message() - verbose with context
- [ ] Implement main.rs entry point
  - [ ] Parse std::env::args()
  - [ ] Route to TaskManager methods
  - [ ] Print formatted output
  - [ ] Verbose error handling and user feedback

### Phase 5: Integration and Testing
- [ ] Integration tests for end-to-end workflows (tests/integration_tests.rs)
  - [ ] Add task workflow
  - [ ] List tasks workflow with decreasing order verification
  - [ ] Complete task workflow
  - [ ] Multiple tasks with correct numbering
- [ ] Run `cargo test` to verify all unit tests pass
- [ ] Run `cargo build --release` to ensure it compiles
- [ ] Manual testing of CLI commands
- [ ] Edge case testing
  - [ ] Empty task list
  - [ ] Invalid task numbers (too high, zero, negative)
  - [ ] Empty descriptions
  - [ ] Completing already completed tasks
  - [ ] Invalid command formats

### Phase 6: Documentation and Polish
- [ ] Update README with:
  - [ ] Installation instructions (`cargo build --release`)
  - [ ] Usage examples for all three commands
  - [ ] Command reference
  - [ ] Explanation of decreasing task numbering
- [ ] Add rustdoc comments for public APIs
- [ ] Add code comments for complex logic (especially numbering conversion)
- [ ] Run `cargo fmt` to format code
- [ ] Run `cargo clippy` for linting suggestions
- [ ] Verify code follows Rust best practices
- [ ] Update CONTRIBUTING.md with Rust-specific guidelines
- [ ] Final review against ARCHITECTURE.md and PRODUCT.md

## Implementation Decisions

1. **Programming Language**: **Rust**
   - Fast, memory-safe, single binary executable
   - Excellent error handling with Result types
   - Strong type system ensures reliability
   - Need to update CONTRIBUTING.md with Rust-specific guidelines

2. **Error Message Strategy**: **Verbose error messages**
   - Provide detailed, user-friendly error messages
   - Example: "Task #5 does not exist. Valid task numbers: 1-3" instead of "Task not found"
   - Include context and suggestions for recovery where applicable
   - Helps users understand and correct their mistakes quickly

3. **Task Numbering**: **Decreasing numbering strategy**
   - Newest tasks get lower numbers (1, 2, 3...)
   - Most recent task is always #1
   - Older tasks have higher numbers
   - Makes it easier to work with recent tasks (common use case)

## Rust-Specific Technical Details

### Project Structure
```
task-manager/
├── Cargo.toml
├── src/
│   ├── main.rs           (entry point)
│   ├── lib.rs            (library root)
│   ├── models/
│   │   └── task.rs       (Task struct)
│   ├── repository/
│   │   ├── mod.rs
│   │   └── memory.rs     (in-memory implementation)
│   ├── service/
│   │   └── task_manager.rs
│   └── cli/
│       ├── mod.rs
│       ├── parser.rs
│       └── formatter.rs
└── tests/
    └── integration_tests.rs
```

### Dependencies (Cargo.toml)
- No external dependencies needed for MVP
- Standard library sufficient for core functionality
- Future: consider `clap` for advanced CLI parsing

### Testing Strategy
- Unit tests in same file as implementation (`#[cfg(test)]` modules)
- Integration tests in `tests/` directory
- Use `cargo test` to run all tests
