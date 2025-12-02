# Contributing Guidelines

This document provides guidelines for contributing to the Task Manager CLI project, which is implemented in Rust.

## Code Style and Standards

### Naming Conventions

- **Types (structs, enums, traits)**: PascalCase - `Task`, `TaskRepository`, `Command`
- **Functions and methods**: snake_case - `add_task()`, `is_completed()`, `parse_command()`
- **Variables and parameters**: snake_case - `display_number`, `task_manager`, `description`
- **Constants**: SCREAMING_SNAKE_CASE - `MAX_TASKS`, `DEFAULT_CAPACITY`
- **Module names**: snake_case - `task_manager`, `memory`

### Code Formatting

- Use `cargo fmt` to automatically format code according to Rust conventions
- Maximum line length: 100 characters (Rust default)
- Use 4 spaces for indentation (no tabs)
- Place opening braces on the same line as function/struct declarations
- Add a trailing comma in multi-line function calls and struct definitions

### Documentation

- Add rustdoc comments (`///`) for all public APIs
- Include examples in doc comments where helpful
- Document parameters with `# Arguments` section
- Document return values with `# Returns` section
- Document possible panics with `# Panics` section
- Document errors with `# Errors` section for Result-returning functions

Example:
```rust
/// Adds a new task with the given description
///
/// # Arguments
/// * `description` - The task description (must not be empty)
///
/// # Returns
/// Ok with success message if added, Err with verbose message if validation fails
///
/// # Examples
/// ```
/// let mut manager = TaskManager::new();
/// manager.add_task("Buy groceries".to_string())?;
/// ```
pub fn add_task(&mut self, description: String) -> Result<String, String>
```

### File Organization

- Group related functionality in modules
- Use `mod.rs` to expose public APIs from modules
- Keep tests in the same file using `#[cfg(test)]` modules
- Place integration tests in `tests/` directory
- One main type per file (e.g., `task.rs` contains `Task`)

## Architecture and Design Principles

### Design Patterns

- **Layered Architecture**: Clear separation between CLI, service, repository, and models
- **Repository Pattern**: Abstract data storage behind a trait interface
- **Result Type**: Use `Result<T, E>` for operations that can fail
- **Builder Pattern**: Consider for complex object construction (if needed in future)

### Error Handling

- Use `Result<T, String>` for operations that can fail (MVP uses String for simple verbose messages)
- Provide verbose, user-friendly error messages with context
- Include suggestions for recovery in error messages
- Use `?` operator for error propagation
- Never use `unwrap()` or `expect()` in production code (only in tests)
- Return errors rather than panicking

Example:
```rust
if self.tasks.is_empty() {
    Err("No tasks found. The task list is empty. Add a task first with: add \"task description\"".to_string())
} else {
    Err(format!(
        "Task #{} does not exist. Valid task numbers: 1-{}. Task #1 is the most recent task.",
        display_number,
        self.tasks.len()
    ))
}
```

### Performance Considerations

- For MVP, clarity and correctness over premature optimization
- Use `&str` for string parameters when ownership isn't needed
- Prefer borrowing (`&T`) over cloning when possible
- Use `Vec` for dynamic collections (fine for MVP scale)
- Consider `Box`, `Rc`, or `Arc` for shared ownership only when needed

## Language-Specific Best Practices

### Rust-Specific Guidelines

1. **Ownership and Borrowing**
   - Follow the borrow checker's guidance
   - Prefer borrowing over cloning
   - Use `&mut self` only when modifying state
   - Use `&self` for read-only operations

2. **Type System**
   - Leverage strong typing for correctness
   - Use enums for representing different states/commands
   - Implement appropriate traits (`Debug`, `Clone`, `PartialEq`, etc.)
   - Use `Option<T>` for optional values, not null

3. **Error Handling**
   - Use `Result` for fallible operations
   - Use `Option` for values that may not exist
   - Propagate errors with `?` operator
   - Provide context in error messages

4. **Testing**
   - Write tests before implementation (test-first approach)
   - Use `#[cfg(test)]` for unit tests in the same file
   - Use `tests/` directory for integration tests
   - Run `cargo test` before committing
   - Aim for high test coverage of critical paths

5. **Dependencies**
   - Minimize external dependencies for MVP
   - Standard library is preferred when sufficient
   - Document why each dependency is needed in Cargo.toml

6. **Linting and Quality**
   - Run `cargo clippy` and fix all warnings
   - Run `cargo fmt` before committing
   - Address all compiler warnings
   - Use `cargo check` for fast compilation checks

### Development Workflow

1. Write tests first (per custom instructions)
2. Implement functionality to pass tests
3. Run `cargo test` to verify all tests pass
4. Run `cargo clippy` to check for issues
5. Run `cargo fmt` to format code
6. Verify no regression in existing tests
7. Update documentation as needed

### Code Review Checklist

- [ ] All tests pass (`cargo test`)
- [ ] No clippy warnings (`cargo clippy`)
- [ ] Code is formatted (`cargo fmt`)
- [ ] Public APIs have rustdoc comments
- [ ] Error messages are verbose and helpful
- [ ] No `unwrap()` or `expect()` in production code
- [ ] Follows naming conventions
- [ ] No compiler warnings
- [ ] README updated if needed


