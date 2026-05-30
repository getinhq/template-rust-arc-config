# Arc-shared Config Cache

## Description
Build a thread-safe config cache using `Arc<RwLock<...>>` loaded from a TOML/JSON file. Multiple readers, rare writers; demonstrate clone-on-read without data races.

## Grading Rubric
- Config loaded once and shared via Arc
- Concurrent reads do not block each other (RwLock)
- Reload or write path is documented and tested
- Tests use multiple threads without deadlocks
