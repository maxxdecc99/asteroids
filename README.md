# Asteroids

A classic Asteroids clone built in Python using [Pygame](https://www.pygame.org/), as a capstone project for Boot.dev's Object-Oriented Programming course.

## About

Pilot a ship through an asteroid field, shoot down asteroids before they hit you, and watch larger asteroids split into smaller, faster ones when destroyed.

This project was built to apply core object-oriented programming concepts in a real, interactive application:

- **Inheritance** – `Player`, `Asteroid`, and `Shot` all inherit from a shared `CircleShape` base class, which itself extends Pygame's `Sprite` class.
- **Polymorphism** – Each subclass overrides `draw()` and `update()` with its own behavior, while being managed uniformly through Pygame sprite groups.
- **Encapsulation** – Game logic (movement, shooting cooldowns, collision detection, splitting) is encapsulated within each class, exposing only what other parts of the game need.

## Controls

| Key | Action |
|-----|--------|
| `W` | Move forward |
| `S` | Move backward |
| `A` | Rotate left |
| `D` | Rotate right |
| `Space` | Shoot |

## Running the Project

**Prerequisites:**
- Python 3.13 (Pygame does not yet support 3.14)
- [uv](https://docs.astral.sh/uv/getting-started/installation/) package manager

**Setup:**

```sh
git clone https://github.com/maxxdecc99/asteroids.git
cd asteroids
uv venv
source .venv/bin/activate
uv sync
uv run main.py
```

## Gameplay Rules

- Large asteroids split into two medium asteroids when shot.
- Medium asteroids split into two small asteroids when shot.
- Small asteroids are destroyed completely when shot.
- The game ends when the player's ship collides with an asteroid.

## Potential Future Improvements

- Scoring system
- Multiple lives and respawning
- Screen wrapping instead of objects disappearing off-screen
- Explosion effects
- Power-ups (shields, speed boosts)

## Built With

- [Python](https://www.python.org/)
- [Pygame](https://www.pygame.org/)
- [uv](https://docs.astral.sh/uv/)
