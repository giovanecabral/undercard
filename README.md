# Undercard

**An MMA career simulation.** You build the fighter, run the camp, call the corner and live the life around the cage. The fights are watched, not played, and they are presented like a television broadcast.

> **Status:** in development (pre-alpha). No release date yet.
> **Platforms planned:** PC (Steam) first, then iOS and Android.
> **Languages:** Portuguese (Brazil), English and Spanish.

[Leia em português](README.pt-BR.md)

## What it is

An undercard is the set of preliminary fights that open an event. The career is that climb: from the first fights of a regional show to the main event of the world league, for as long as the fighter's body lasts.

Most fighting games ask for execution. Undercard asks for judgment. There is no button to punch. Once the bell rings, the fighter fights with what the camp gave him and what the corner asked for.

## What is in the development build today

**Fight night**
- Fights resolved round by round by a simulation engine and staged as a broadcast: scoreboard, highlights, slow-motion replay of the finish, official announcement.
- The corner: before round one and in every interval you pick one of six plans against a 20-second clock, with the coach's read of the round.
- Decisions read from three judges' scorecards: unanimous, split or majority.
- No health bars. Damage shows on the fighter's body and on a small body silhouette.

**Career**
- Eight weight classes and a seven-step ladder, from regional shows to the world title.
- No fixed length. A career ends when the body, the bank account or the league says so, or when you choose.
- Legacy: hall of fame, and a retired fighter can return as the next fighter's coach in the same world.

**Life outside the cage**
- One week is one turn: six slots for training, rest and people.
- Nine kinds of training session, diet and weight cut, injuries with treatment choices.
- Money with a job: homes, transport, gym equipment, a staff of eight roles, sponsors.
- A social network, and family, friends, partner, rivals and staff with traits and memory.
- 234 life events with choices and consequences, most of them tied to the state of the career.

**A world that runs by itself**
- 560 generated fighters and 29 legends, all fictional. No real athlete or organization appears in the game.
- Rankings, rookies, retirements and title changes happen whether or not you are involved.

## Planned, not in the build yet

- Complete ground game animation (position changes and submissions are covered by a camera cut today).
- A ring announcer.
- An asynchronous online mode.
- Steam Early Access with a public roadmap. See [ROADMAP.md](ROADMAP.md).

## Technology

- Unity 6, Universal Render Pipeline.
- All game rules live in a plain C# library with no engine dependency. Unity draws the result and reads input; it never decides one.
- The simulation is deterministic: a seed plus the player's decisions always reproduce the same fight and the same career, which makes every fight replayable and testable.
- Automated test suites run outside the engine, including an exact-parity check against the reference engine the fight simulation was ported from.

## About this repository

This is the public home of the project: news, roadmap and feedback. The game's source code is private.

- Found something or have an idea? [Open an issue](../../issues/new/choose).
- Third-party material used by the game is listed in [CREDITS.md](CREDITS.md).

## License

© 2026 Giovane Cabral. All rights reserved. Undercard is a commercial game in development and is not open source.
