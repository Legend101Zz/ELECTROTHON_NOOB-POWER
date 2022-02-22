# Notes

Working notes for ELECTROTHON_NOOB-POWER.

### 2022-02-21
- Extract the cache key so a truncated input is rejected rather than silently accepted.
- Correct the read path so the cost is paid once instead of once per page.

### 2022-02-22
- Guard the dependency version so the slow path is only taken when it is needed.
- Correct the environment variable so a truncated input is rejected rather than silently accepted.
