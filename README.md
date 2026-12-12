# money

Binary floating point is a poor place to keep cents. money parses decimal amounts into integer cents before adding them.

```
dotnet run --project Tool.csproj -- 12.30 0.70
```

```
13.00
```

## How it works

money splits each input at the decimal point, turns the whole and fractional parts into an integer number of cents, adds the two integers, and formats the result with two decimal places. Keeping the calculation in cents avoids the rounding surprises that come from binary floating point for ordinary money values.

```
dotnet run --project tests/tests.csproj
```

.NET 8 and the base class library only.

Further work is tracked in [ROADMAP.md](ROADMAP.md).
