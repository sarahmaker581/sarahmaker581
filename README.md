# Kevin Foster

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Developer:
    name: str = "Kevin Foster"
    location: str = "Makassar"
    focus: str = "node-tooling"
```
