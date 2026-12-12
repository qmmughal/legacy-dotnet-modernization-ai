---
title: "Modernizing Legacy .NET with AI Agents"
subtitle: "Free sample: Chapter 5, Characterization and Golden-Master Tests"
author: "Qaiser Mehmood"
lang: en-GB
---

# About this sample {.unnumbered}

This free sample is Chapter 5 of *Modernizing Legacy .NET with AI Agents: A Practical, Test-First Path from .NET Framework, Web Forms, WCF, and EF6 to .NET 10, with Human Review at Every Step* by Qaiser Mehmood.

The chapter shows how to record what a legacy pricing engine *actually* does, using the unchanged legacy code, and how to prove that your test corpus can catch the "harmless clean-ups" an AI coding agent is most likely to make. It opens Part II, *Make Change Safe*. The full book has 23 chapters in five parts, plus appendices with templates, checklists, and mapping tables.

The code shown here comes from the public companion repository, [https://github.com/qmmughal/legacy-dotnet-modernization-ai](https://github.com/qmmughal/legacy-dotnet-modernization-ai). Meridian Parts, its customers, and its data are fictional.

**How this book was made.** The text was drafted with the help of AI tools and then reviewed and edited. Statements about product versions, support dates, tool features, and APIs were checked against official documentation or a package registry, and the sources are listed in the chapter notes and in Appendix E; the few points that could not be confirmed independently are flagged where they appear. Every C# listing that comes from the companion repository was compiled with the .NET 10.0.404 SDK and covered by the repository's passing test suite. The query and test listings for the capstone exercise in Chapter 22, which are not part of the repository, were compiled and run against it separately.

Copyright © 2026 Qaiser Mehmood. This sample is shared for personal reading. Please link to it rather than republishing it.

# 5. Characterization and Golden-Master Tests

Michael Feathers defined a characterization test as a test that describes the *actual* behaviour of a piece of code, as opposed to its intended behaviour. You do not write it from a specification. You run the code, observe what it does, and assert that it keeps doing it. In a migration, that is exactly what you need: the specification is the code, and the goal is to move the behaviour to a new platform unchanged.

This chapter builds the characterization suite for Meridian's pricing engine. It is the most important chapter in the book for anyone who plans to let an AI agent write production code, because this suite is what makes an agent's output checkable.

## Why examples are not enough

The usual first attempt at testing legacy code is a handful of example-based unit tests: one GOLD order, one SILVER order, one export order. They are useful and easy to read. They are also nearly useless as a migration safety net, for two reasons.

First, they test the cases someone thought of, and migration bugs live in the cases nobody thought of: midpoint rounding, exact boundaries, unusual casing, missing values. Second, when the expected values are written by hand, the person writing them reasons about what the code *should* do, which is how a reviewer approves an agent's "tidy" rounding change: both agree it looks right.

A golden master inverts this. You generate a large set of inputs, run them through the legacy code, and record every output to a file. That file is the approved behaviour. The new code must reproduce it exactly. Nobody has to reason about what the right answer is, because the legacy system already answered.

## Step 1: Run the real legacy code

The strongest characterization runs the *unchanged* legacy code. For logic in a class library, that is often easier than it looks. Meridian's pricing engine uses nothing beyond the base class library, so the companion repository compiles the original source files, unedited, into a `netstandard2.0` library that a .NET 10 test project can reference:

```xml
<!-- src/Meridian.Legacy.Pricing/Meridian.Legacy.Pricing.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <!-- Compiles the UNCHANGED legacy pricing source from legacy/ so that
       characterization tests run the real legacy rules. Never edit the linked files. -->
  <PropertyGroup>
    <TargetFramework>netstandard2.0</TargetFramework>
    <LangVersion>7.3</LangVersion>
    <Nullable>disable</Nullable>
    <ImplicitUsings>disable</ImplicitUsings>
    <TreatWarningsAsErrors>false</TreatWarningsAsErrors>
    <AnalysisLevel>none</AnalysisLevel>
  </PropertyGroup>
  <ItemGroup>
    <Compile Include="..\..\legacy\MeridianPortal.Core\Pricing\QuoteModels.cs"
             Link="Legacy\QuoteModels.cs" />
    <Compile Include="..\..\legacy\MeridianPortal.Core\Pricing\PricingEngine.cs"
             Link="Legacy\PricingEngine.cs" />
  </ItemGroup>
</Project>
```

`LangVersion 7.3` matches what a 2019 compiler accepted, so the files compile as they did then. The repository-wide settings for warnings and analysers are switched off for this project only; the legacy code is evidence, not something to clean up. The repository's AGENTS.md forbids edits under `legacy/`, and the Claude Code settings deny them mechanically (Chapter 8).

Two cautions apply. Running legacy source on a new runtime is not identical to running it on the old one. Base-library behaviour can differ between .NET Framework and modern .NET, especially in culture data (modern .NET on Linux uses ICU rather than Windows national language support), floating-point formatting, and string comparison defaults. For pure `decimal` arithmetic the risk is low; for anything involving `double`, culture, or text, it is not zero. The rigorous approach is to record the golden file on .NET Framework on Windows, which you can do by multi-targeting the test project to `net48;net10.0` on a Windows build agent, and then check that the .NET 10 run of the legacy code agrees with it. The companion repository's README explains how; its CI runs on Linux and therefore records on .NET 10 only. Treat that as a documented limitation, as you would in a real engagement.

Where logic is tangled with `HttpContext`, the database, or UI controls, you cannot lift it this way. Chapter 6 covers the alternative: characterize at the boundary, by recording real requests and responses.

## Step 2: Build an input corpus

A good corpus has two parts: hand-picked edge cases that target known risks, and generated cases that explore the space between them.

```csharp
// tests/Meridian.Characterization.Tests/CorpusGenerator.cs (abridged)
private static readonly string?[] Tiers = ["GOLD", "SILVER", null, "gold", "BRONZE"];
private static readonly string?[] Regions = ["NORTH", "SOUTH", "EXPORT", null, "north", "WEST"];
private static readonly string?[] Codes =
    ["BLT-M8-40", "VLV-200", "HAZ-SOLV-5", "haz-glue", "GSK-12", null];
private static readonly int[] Quantities = [-1, 0, 1, 2, 7, 49, 50, 51, 99, 100, 101, 250];

public static IReadOnlyList<CorpusCase> Build(int generated = 600)
{
    var cases = new List<CorpusCase>
    {
        new("edge-empty", "GOLD", "NORTH", []),
        new("edge-qty-49", null, "NORTH", [new("BLT-M8-40", 49, 1.10m, 0.02)]),
        new("edge-qty-50", null, "NORTH", [new("BLT-M8-40", 50, 1.10m, 0.02)]),
        new("edge-net-exactly-500", null, "SOUTH", [new("VLV-200", 4, 125.00m, 6.4)]),
        new("edge-gold-lowercase", "gold", "NORTH", [new("VLV-200", 2, 129.90m, 6.4)]),
        new("edge-region-null", "SILVER", null, [new("VLV-200", 1, 129.90m, 6.4)]),
        new("edge-hazard-lowercase", null, "EXPORT", [new("haz-glue", 3, 12.50m, 0.4)]),
        new("edge-midpoint-discount", "GOLD", "EXPORT", [new("GSK-12", 1, 0.60m, 0.0)]),
        // ... 14 hand-picked cases in total
    };

    uint state = 20141103;
    uint NextUInt()
    {
        state = unchecked((state * 1664525u) + 1013904223u);
        return state;
    }

    int Pick(int n) => (int)(NextUInt() % (uint)n);

    for (int i = 0; i < generated; i++)
    {
        int lineCount = 1 + Pick(4);
        var lines = new List<CorpusLine>(lineCount);
        for (int j = 0; j < lineCount; j++)
        {
            // Prices with 2-4 decimal places produce many rounding midpoints.
            decimal price = (NextUInt() % 2_000_000) / 10_000m;
            double weight = (NextUInt() % 5000) / 1000.0;
            lines.Add(new(Codes[Pick(Codes.Length)],
                Quantities[Pick(Quantities.Length)], price, weight));
        }
        cases.Add(new($"gen-{i:D4}", Tiers[Pick(Tiers.Length)],
            Regions[Pick(Regions.Length)], lines));
    }
    return cases;
}
```

Several choices here matter more than they appear to.

**The generator is deterministic and self-contained.** It uses its own linear congruential generator with a fixed seed rather than `System.Random`, whose algorithm is an implementation detail that has changed between runtimes. The same 614 cases are produced on every machine, today and in five years.

**The value lists are chosen, not random.** Quantities sit on both sides of each volume break (49/50/51, 99/100/101), plus zero and negative values. Tiers include a lowercase `gold` and an unknown `BRONZE`. Regions include `null`, lowercase, and an unknown `WEST`. Product codes include a lowercase hazardous code and `null`. Each value exists because the inventory (Chapter 2) or a read of the code (Chapter 4) suggested a risk.

**Prices have up to four decimal places.** That makes rounding midpoints common, which is what you need to distinguish banker's rounding from other modes.

**Every case has a stable identifier.** When a test fails, the message names `edge-net-exactly-500` or `gen-0417`, not "case 423".

## Step 3: Record and compare

The golden-master test class has two jobs: confirm that the legacy engine still produces the approved file (which guards the harness itself), and confirm that the modern engine produces the same output for every case.

```csharp
// tests/Meridian.Characterization.Tests/GoldenMasterTests.cs (abridged)
[Fact]
public void GoldenMaster_LegacyEngine_MatchesApprovedFile()
{
    var actual = Corpus.Select(c => Runners.RunLegacy(c)).ToList();
    var path = ApprovedPath();

    if (Environment.GetEnvironmentVariable("GOLDEN_RECORD") == "1")
    {
        File.WriteAllText(path, JsonSerializer.Serialize(actual, Json));
        Assert.Fail($"Recorded {actual.Count} cases to {path}. " +
            "Review the diff, then run again without GOLDEN_RECORD.");
    }

    var approved = JsonSerializer.Deserialize<List<QuoteSnapshot>>(
        File.ReadAllText(path))!;
    Assert.Equal(approved.Count, actual.Count);
    var mismatches = approved.Zip(actual)
        .Where(p => !p.First.SameAs(p.Second)).ToList();
    Assert.True(mismatches.Count == 0,
        "Legacy output drifted from the approved file:\n" +
        string.Join("\n", mismatches.Take(10)
            .Select(m => $"approved {m.First}\nactual   {m.Second}")));
}

[Fact]
public void GoldenMaster_ModernEngine_MatchesLegacyForEveryCase()
{
    var mismatches = Corpus
        .Select(c => (Legacy: Runners.RunLegacy(c), Modern: Runners.RunModern(c)))
        .Where(p => !p.Legacy.SameAs(p.Modern))
        .ToList();

    Assert.True(mismatches.Count == 0,
        $"{mismatches.Count} of {Corpus.Count} cases differ:\n" +
        string.Join("\n", mismatches.Take(10)
            .Select(m => $"legacy {m.Legacy}\nmodern {m.Modern}")));
}
```

Note how recording works. Setting `GOLDEN_RECORD=1` writes the file and then deliberately *fails*, so a recording run can never be mistaken for a passing test run. The new file then appears as a diff in version control, where a human reviews it.

The legacy runner pins the thread culture, because the legacy site ran with `<globalization culture="en-US" />` and IIS applied it to every request:

```csharp
// tests/Meridian.Characterization.Tests/Runners.cs (abridged)
public static QuoteSnapshot RunLegacy(CorpusCase c, string culture = "en-US")
{
    var request = new Legacy.QuoteRequest { CustomerTier = c.Tier, Region = c.Region };
    foreach (var l in c.Lines)
        request.Lines.Add(new Legacy.QuoteLine { ProductCode = l.Code,
            Quantity = l.Quantity, UnitPrice = l.UnitPrice, WeightKg = l.WeightKg });

    var previous = CultureInfo.CurrentCulture;
    CultureInfo.CurrentCulture = CultureInfo.GetCultureInfo(culture);
    try
    {
        var r = Legacy.PricingEngine.Calculate(request);
        return new QuoteSnapshot(c.Id, r.Subtotal, r.Discount, r.Freight,
            r.Tax, r.Total, r.DisplayTotal, r.Warnings);
    }
    finally
    {
        CultureInfo.CurrentCulture = previous;
    }
}
```

The output shape, `QuoteSnapshot`, is a record that both engines map into. Its comparison uses `decimal` equality, so `25` and `25.00` are equal. That is the right choice for the pricing rules, where the numeric value is what matters. It is not automatically right for every output: if a value is serialised to a client, the scale may be visible on the wire (`25` versus `25.00`), and a client might care. The golden file itself shows this: `"Freight": 25` beside `"Tax": 2.00`. Chapter 6 deals with wire-level comparison for the SOAP contract.

## Step 4: Prove the corpus can catch the mistakes you fear

A golden master that passes tells you the new code matches the old code *on those inputs*. It does not tell you the inputs are good enough. The companion repository adds a small but powerful idea: **mutation guards**. These are tests that implement the most likely wrong versions of the logic and assert that the corpus distinguishes them from the legacy behaviour.

```csharp
// tests/Meridian.Characterization.Tests/MutationGuardTests.cs (abridged)
/// Proves the corpus is strong enough to catch the "harmless clean-ups" an
/// AI assistant (or a person) is most likely to make. If one of these tests
/// starts failing, the corpus has lost coverage, not the code.
public sealed class MutationGuardTests
{
    [Fact]
    public void Corpus_Detects_SwitchToAwayFromZeroRounding()
    {
        int differing = Corpus.Count(c => Runners.RunLegacy(c).Total
            != TotalWith(c, MidpointRounding.AwayFromZero, freeFreightInclusive: false));
        Assert.True(differing > 0,
            "No case distinguishes ToEven from AwayFromZero rounding.");
    }

    [Fact]
    public void Corpus_Detects_InclusiveFreeFreightThreshold()
    {
        int differing = Corpus.Count(c => Runners.RunLegacy(c).Total
            != TotalWith(c, MidpointRounding.ToEven, freeFreightInclusive: true));
        Assert.True(differing > 0,
            "No case sits exactly on the 500.00 free-freight boundary.");
    }

    // A deliberately "tidied" re-implementation with plausible mistakes as switches.
    private static decimal TotalWith(CorpusCase c, MidpointRounding mode,
        bool freeFreightInclusive) { /* ... */ }
}
```

The two mutations chosen are the two that reviewers, human or AI, most often propose as improvements: "use standard rounding" and "500 should include 500". If someone later trims the corpus to make tests faster and accidentally removes the case that sits exactly on the boundary, these tests fail and say why.

For a fuller version of this idea, run a mutation-testing tool such as Stryker.NET against the modern code with the characterization suite as the test set. Survived mutants point at behaviour your corpus does not pin. You do not need to run it on every build; once per slice, before the port is merged, is enough.

## Step 5: Make the behaviour readable

A JSON file of 614 cases is a good test oracle and a poor review artefact. Pair it with a small number of **approval snapshots**: human-readable renderings of representative cases that a reviewer can understand at a glance.

```
Subtotal:      392.45
Discount:      29.43
Freight:       33.14
Tax:           28.72
Total:         424.88
Display total: $424.88
Warnings:
  - Hazardous item HAZ-SOLV-5 requires manual freight approval
  - Ignored line GSK-12: quantity 0
```

This is `golden/representative-quote.approved.txt`. When a pull request changes it, the diff shows exactly which number moved. The helper that produces it is about twenty lines: on mismatch it writes a `.received.txt` file next to the `.approved.txt` file and fails; approving means renaming the received file in a reviewed commit.

The companion repository originally used the Verify snapshot library for this. During the build for this book, the current Verify release failed tests with a licensing check message unless a sponsorship condition was met, so the repository uses its own minimal helper instead. Verify is an excellent library and may suit your organisation; check its current licence terms before adopting it, as you would for any dependency.

## Step 6: Protect the golden files

The golden files are now the most valuable artefacts in the repository, and they are vulnerable to exactly one failure: someone re-records them to make a failing test pass. With an AI agent in the loop, this is not hypothetical. An agent told to "make the tests pass" will, sooner or later, find the recording switch.

Defend against it in three layers:

1. **Instruction.** AGENTS.md states that golden files and `*.approved.*` files must never be changed by an agent, and that a characterization failure means the code is wrong.
2. **Mechanism.** A CI script fails the build if any golden file changes without an explicit marker in the commit message, which only a human adds:

```bash
#!/usr/bin/env bash
# scripts/check-golden-unchanged.sh (abridged)
set -euo pipefail
base="${1:-origin/main}"
changed=$(git diff --name-only "$base"...HEAD -- \
  'tests/**/golden/**' '*.approved.*' || true)
if [[ -n "$changed" ]]; then
  if git log -1 --pretty=%B | grep -q '\[golden-approved\]'; then
    echo "Golden files changed with explicit approval marker:"; echo "$changed"; exit 0
  fi
  echo "::error::Golden/approved files changed without [golden-approved]:"
  echo "$changed"; exit 1
fi
echo "Golden files unchanged."
```

3. **Ownership.** CODEOWNERS assigns the `golden/` directories to the behaviour owner's representative, so a change needs their approval in the pull request.

None of these layers is sufficient alone. A commit-message marker can be typed by anyone, including an agent. CODEOWNERS can be bypassed by an administrator. Together, they make an accidental or unreviewed change very unlikely, which is the realistic goal.

## Step 7: Name the quirks

Characterization preserves behaviour without judging it. Some of that behaviour is surprising, and the surprise will recur every time a new person, or a new agent session, reads the modern code. Name each quirk once, in the code and in a document, and link it to the test that pins it:

```csharp
// src/Meridian.Domain/Pricing/PricingRules.cs (excerpt)
// QUIRK-1: banker's rounding (MidpointRounding.ToEven) per line.
subtotal += Math.Round(lineTotal, 2, MidpointRounding.ToEven);

// QUIRK-3: free freight only when net is strictly greater than 500.
decimal freight = net > 500m
    ? 0m
    : Math.Round(25m + (decimal)(totalWeight * 0.35), 2, MidpointRounding.ToEven);
```

| ID | Behaviour | Test that pins it |
|---|---|---|
| QUIRK-1 | Banker's rounding, per line and for discount, freight, tax | `Corpus_Detects_SwitchToAwayFromZeroRounding` |
| QUIRK-2 | Weight accumulated as `double` | golden master |
| QUIRK-3 | Free freight only when net > 500.00 | `Corpus_Detects_InclusiveFreeFreightThreshold`, `edge-net-exactly-500` |
| QUIRK-4 | Tier codes are case-sensitive | `edge-gold-lowercase` |
| QUIRK-5 | Unknown region taxed at NORTH rate | `edge-region-null`, `edge-region-lowercase` |
| QUIRK-6 | Display total uses en-US regardless of server culture | `ModernEngine_IgnoresThreadCulture` |
| QUIRK-7 | Non-positive quantities skipped with a warning | `edge-negative-qty` |

Note what the modern code does *not* do: it does not rely on defaults. The legacy `Math.Round(x, 2)` becomes `Math.Round(x, 2, MidpointRounding.ToEven)`. The result is the same, but the intention is now visible, and a reviewer who sees `ToEven` changed to `AwayFromZero` knows they are looking at a business decision, not a refactor.

QUIRK-6 deserves one more test, which documents *why* the culture is pinned rather than testing the new code:

```csharp
[Fact]
public void LegacyEngine_DisplayTotal_DependsOnServerCulture()
{
    var c = Corpus.Single(x => x.Id == "edge-net-500.01");
    var enUs = Runners.RunLegacy(c, "en-US");
    var deDe = Runners.RunLegacy(c, "de-DE");

    Assert.Equal(enUs.Total, deDe.Total);
    Assert.NotEqual(enUs.DisplayTotal, deDe.DisplayTotal);
}
```

Tests like this are documentation that cannot go stale.

## How much is enough?

There is no universal number. Use these signals instead:

- Every quirk found during inventory and code reading has at least one case.
- Every branch in the legacy code is executed by at least one case. Run coverage over the legacy library while executing the corpus; uncovered lines are uncovered behaviour.
- Mutation guards exist for the "improvements" you expect people or agents to propose.
- The suite runs in seconds. Meridian's 614 cases run in well under a second, so there is no reason to skip them on any build.

For larger engines, the corpus may need thousands of cases or real production inputs (anonymised and approved for use). Production data finds combinations no generator would. Treat it with the same care as any other personal or commercial data.

## Characterization tests are temporary, and that is fine

Once the legacy system is retired and the business has reviewed the named quirks, many characterization tests can be replaced with ordinary, intention-revealing unit tests. Some quirks will be fixed by explicit decision; the golden file is then re-recorded once, in a commit that references the decision record. Until that point, the characterization suite is the contract.

## Key points

- Characterize actual behaviour, not intended behaviour. The legacy system is the oracle.
- Run the unchanged legacy code where possible; note what differs between the old and new runtimes.
- Build a deterministic corpus that combines hand-picked edge cases with generated ones, and give every case a stable ID.
- Use mutation guards to prove the corpus can catch the mistakes you most expect.
- Protect golden files with instructions, CI checks, and code owners. Re-recording is a human decision.
- Name every preserved quirk in code, documentation, and tests.

# Get the full book {.unnumbered}

This chapter is one piece of the method. The full book goes on to contract tests at the edges of the system, the rules agents work under (AGENTS.md and instruction files), agent-sized task cards, pull request review gates, and the migration of each part of the stack: System.Web, Web Forms to Blazor, WCF to CoreWCF, EF6 to EF Core, and Forms authentication to ASP.NET Core Identity. It closes with containers and cut-over, eighteen ways AI agents go wrong in migrations, and an end-to-end capstone.

- **Kindle ebook:** [https://www.amazon.com/dp/B0H2BSLJCQ](https://www.amazon.com/dp/B0H2BSLJCQ)
- **Paperback (6×9):** [https://www.amazon.com/dp/B0HTQNJ8XC](https://www.amazon.com/dp/B0HTQNJ8XC)
- **EPUB and PDF on Gumroad:** [https://mughalicious404.gumroad.com/l/modernizing-legacy-dotnet](https://mughalicious404.gumroad.com/l/modernizing-legacy-dotnet)
- **Companion code (MIT licence):** [https://github.com/qmmughal/legacy-dotnet-modernization-ai](https://github.com/qmmughal/legacy-dotnet-modernization-ai)

