# Decision Table

| Rule | Weight  | Distance | Member | Action   |
|:----:|:-------:|:--------:|:------:|:--------:|
| R1   | Valid   | Valid    | VIP    | sale 15% |
| R2   | Valid   | Valid    | Normal | sale 5%  |
| R3   | Valid   | Valid    | None   | No sale  |
| R4   | Invalid | Any      | Any    | Invalid  |
| R5   | Valid   | Valid    | Any    | Valid    |
