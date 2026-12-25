# Riftbound: Duel, game rules

[![Tests](https://github.com/Momadopo/riftbound-duel-core/actions/workflows/tests.yml/badge.svg)](https://github.com/Momadopo/riftbound-duel-core/actions/workflows/tests.yml)

The rules of [Riftbound: Duel](https://github.com/Momadopo/riftbound-duel), a 3D elemental fighting game. This
part is plain C# and does not use Unity, so it can be tested in seconds.

| File | What it does |
| --- | --- |
| `DuelMatch.cs`, `DuelRules.cs` | Rounds, scores, teams and basic numbers |
| `Fighter.cs`, `FighterMotion.cs` | A fighter's state and movement |
| `Combat.cs`, `StrikeBook.cs`, `FightingStyles.cs` | Hits, combos and each fighter's moves |
| `Elements.cs` | Earth, electricity, water, fire and air powers |
| `ArenaLayout.cs`, `ArenaRoute.cs` | Walls, cover and paths around them |
| `ComputerDuel.cs` | The computer opponent |
| `DuelSnapshot.cs`, `GuestInputBuffer.cs`, `GuestPredictor.cs` | Match state and prediction for network play |
| `LanAddress.cs` | Finding and checking local network addresses |

## Run the tests

You need the [.NET 8 SDK](https://dotnet.microsoft.com/download).

```bash
dotnet run --project Tests~
```

There are 30 checks, including fair damage between fighters, combos, movement, the computer opponent, and
network play with delay and lost data.
