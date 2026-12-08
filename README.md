
```python
@dataclass(frozen=True)
class Role:
    title: str
    org: str
    is_current: bool = True


@dataclass(frozen=True)
class HumanConfig:
    roles: tuple[Role, ...] = (
        Role("MSc Student", "Uni Heidelberg"),
        Role("Research Intern", "Aleph Alpha"),
        Role("Algorithm Engineer", "Qiyuan Lab", is_current=False),
        Role("BSc Data Science", "Tongji University", is_current=False),
    )
    interests: tuple[str, ...] = ("LLMs", "training_dynamics", "3d_vision")
```
