# tiny-checkers-4k

An English draughts (8x8) engine in under 4 KB of Python 3.13, standard library only.

- Negamax alpha-beta with iterative deepening, a transposition table and forced-capture extension
- Searches to a fixed node budget, never a clock, so every game replays move for move

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```
