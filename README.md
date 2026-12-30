# Gavrilo Mumovic

I build backends in C#/.NET and Node.js, mostly on AWS. I’ve worked on multiplayer games at Illuvium, checkout and payments at StubHub, and engineering software at Calsep.

## Code you can read here

### [3x3 basketball scoreboard](https://github.com/gajo357/3x3-shotclock)

What happens if the operator gives two points to the wrong team? I wanted an undo button that kept the full match history. The scoreboard records a correction, then replays the game without the reverted event. It also runs offline and can recover a match after a crash.

[Match replay](https://github.com/gajo357/3x3-shotclock/blob/main/src/ThreeByThree.Centar.Scoreboard.Domain/MatchReducer.cs) · [Tests for undo, overtime and clock expiry](https://github.com/gajo357/3x3-shotclock/blob/main/tests/ThreeByThree.Centar.Scoreboard.Domain.Tests/MatchReducerTests.cs)

### [DSharp](https://github.com/gajo357/dsharplang)

I’m building a language for APIs, events and background jobs on .NET. The compiler prototype generates C#. The actor runtime is still in development.

The compiler checks whether a pattern match covers every possible case. For example, a rule that handles positive delivery counts still needs a fallback for zero and negative counts.

[Delivery example](https://github.com/gajo357/dsharplang/blob/main/examples/match.ds) · [How the compiler checks coverage](https://github.com/gajo357/dsharplang/blob/main/src/DSharp.Compiler/MatchCoverage.cs)

## Products I run

- [MVP-DB](https://www.mvp-db.com/) — I wanted a quick way to get a PostgreSQL connection string for a new project. I built a service that provisions a separate schema and credentials in seconds. I use it for two production apps.
- [Dental Lab Guru](https://www.dentallabguru.com/) — I built the backend and work directly with dental labs on case tracking, production and billing. The product has paying customers in seven countries.

[LinkedIn](https://www.linkedin.com/in/gavrilo-mumovic/)
