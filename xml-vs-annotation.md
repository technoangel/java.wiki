# XML vs. Annotations

## Annotations

### Pros
* Shorter, concise configuration
* Dependencies closer to source
* Ensure type-safety
* Self-documentation

### Cons
* Strewn all over source
* Changes require recompilation
* Less control over configuration
* Clutter POJOs with metadata

## XML

### Pros
* XML helps with separation of concerns.   
   * The blueprint is separate from the code  
   * The blueprint is in a single location  
   * Changes do not require a recompilation  
* XML centralizes metadata
* More verbose is easier for beginners

### Cons
* Error-prone
* No type validation
