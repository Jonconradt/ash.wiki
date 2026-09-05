# flip_a_coin Plugin

`flip_a_coin` is a reference Rust native plugin for Ash. It simulates a fair coin toss and returns random binary decisions (`HEADS` or `TAILS`) or structured JSON statistics.

## Capabilities and Arguments

### Discovery & Documentation
```bash
flip_a_coin --ai-docs
```
Returns structured JSON:
```json
{
  "Capabilities": [
    "Simulate flipping one or more fair coins.",
    "Return random outcomes (HEADS or TAILS) with count statistics."
  ],
  "Arguments": {
    "--count": "Number of coins to flip (positive integer, default: 1)",
    "--format": "Output format: 'text' (default) or 'json'",
    "--ai-docs": "Print AI documentation and exit",
    "--version": "Print version and exit",
    "--help": "Print help and exit"
  },
  "Return format": {
    "status": "success or error",
    "result": "HEADS or TAILS when count=1",
    "flips": "array of flip outcomes",
    "heads_count": "number of HEADS",
    "tails_count": "number of TAILS"
  }
}
```

### CLI Usage Examples
- Single flip:
  ```bash
  flip_a_coin
  # Output: HEADS
  ```
- Multiple flips with JSON output:
  ```bash
  flip_a_coin --count 5 --format json
  ```
- Version check:
  ```bash
  flip_a_coin --version
  ```
