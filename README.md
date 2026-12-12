# money

Binary floating point is a poor place to keep cents. money parses decimal amounts into integer cents before adding them.

```
dotnet run --project Tool.csproj -- 12.30 0.70
```

```
13.00
```

The command accepts two non-exponential amounts and prints their exact sum with two decimal places.

```
dotnet run --project tests/tests.csproj
```

.NET 8 and the base class library only.

What is not built yet is in [ROADMAP.md](ROADMAP.md): Currency codes, thousands separators, and accounting-format negatives.
