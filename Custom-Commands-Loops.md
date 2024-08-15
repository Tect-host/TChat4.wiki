# [FOR]
Execute a loop for a specific number of executions.
You can use the placeholder %i% to get the current run number.

Example:
```yaml
for:
  permission-required: false
  cooldown: 0
  actions:
    - "[FOR] 5"
    - "[MESSAGE] Action %i%"
    - "[ROF]"
    - "[MESSAGE] Actions outside the loop"
```

# [ROF]
Marks the end of a loop, everything behind the ROF does not belong to the loop

Example:
```yaml
for:
  permission-required: false
  cooldown: 0
  actions:
    - "[FOR] 10"
    - "[MESSAGE] Action %i%"
    - "[ROF]"
    - "[MESSAGE] Actions outside the loop"
```