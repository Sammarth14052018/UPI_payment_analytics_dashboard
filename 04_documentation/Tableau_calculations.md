# Tableau calculation notes

The expressions below come from the saved workbook. Field captions replace internal Tableau IDs. Trailing spaces in captions have been trimmed. In Tableau, insert the existing fields from the Data pane.

The Pareto threshold is a parameter. Its saved value is 60%. Compute the cumulative calculations down the list of banks sorted by estimated technical declines, largest first. Compute monthly changes in chronological order.

## Pareto Threshold

```tableau
0.60
```

## Approval Rate

```tableau
FLOAT(REPLACE([Approval Rate Raw], "%", "")) / 100
```

## Business Decline Rate

```tableau
FLOAT(REPLACE([Business decline Raw],"%",""))/100
```

## Technical Decline Rate

```tableau
FLOAT(REPLACE([Technical decline Raw],"%",""))/100
```

## Debit Reversal Success Rate

```tableau
FLOAT(REPLACE([Debit Reversal Success Raw],"%",""))/100
```

## Report Month

```tableau
DATE(
    LEFT(
        SPLIT([Path], "Remitter_", 2),
        7
    ) + "-01"
)
```

## Total Rate

```tableau
[Approval Rate]+[Business Decline Rate]+[Technical Decline Rate]
```

## Data Quality Status

```tableau
IF ISNULL([Approval Rate])
OR ISNULL([Business Decline Rate])
OR ISNULL([Technical Decline Rate])
THEN "Missing Data"

ELSEIF [Approval Rate] < 0
OR [Approval Rate] > 1
OR [Business Decline Rate] < 0
OR [Business Decline Rate] > 1
OR [Technical Decline Rate] < 0
OR [Technical Decline Rate] > 1
THEN "Invalid Rate"

ELSEIF ABS(ROUND([Total Rate], 4) - 1) > 0.000101
THEN "Inconsistent"

ELSE "Valid"

END
```

## Bank Month Record Count

```tableau
{ FIXED [Bank Name], [Report Month] :
    SUM(1)
}
```

## Duplicate Status

```tableau
IF [Bank Month Record Count] > 1
THEN "Duplicate"
ELSE "Unique"
END
```

## Total Transactions(Mn)

```tableau
SUM([Transaction Volume (Mn)])
```

## Successful Transactions(Mn)

```tableau
[Transaction Volume (Mn)] * [Approval Rate]
```

## Technical Declined Transactions(Mn)

```tableau
[Transaction Volume (Mn)]*[Technical Decline Rate]
```

## Business Declined Transactions(Mn)

```tableau
[Transaction Volume (Mn)] * [Business Decline Rate]
```

## Failed Transactions(Mn)

```tableau
[Business Declined Transactions(Mn)]
+
[Technical Declined Transactions(Mn)]
```

## Technical Failure Contribution

```tableau
IF SUM([Failed Transactions(Mn)]) > 0 THEN
    SUM([Technical Declined Transactions(Mn)])
    /
    SUM([Failed Transactions(Mn)])
END
```

## Weighted Approval Rate

```tableau
SUM([Successful Transactions(Mn)])
/
SUM([Transaction Volume (Mn)])
```

## Weighted Business Decline Rate

```tableau
SUM([Business Declined Transactions(Mn)])
/
SUM([Transaction Volume (Mn)])
```

## Weighted Technical Decline Rate

```tableau
SUM([Technical Declined Transactions(Mn)])
/
SUM([Transaction Volume (Mn)])
```

## Overall Failure Rate

```tableau
SUM([Failed Transactions(Mn)])
/
SUM([Transaction Volume (Mn)])
```

## MoM Transaction Growth

```tableau
(
    SUM([Transaction Volume (Mn)])
    - LOOKUP(SUM([Transaction Volume (Mn)]), -1)
)
/
LOOKUP(SUM([Transaction Volume (Mn)]), -1)
```

## MoM Failed Transaction Growth

```tableau
(
    SUM([Failed Transactions(Mn)])
    - LOOKUP(SUM([Failed Transactions(Mn)]), -1)
)
/
LOOKUP(SUM([Failed Transactions(Mn)]), -1)
```

## MoM Technical Failure Growth

```tableau
(
    SUM([Technical Declined Transactions(Mn)])
    - LOOKUP(SUM([Technical Declined Transactions(Mn)]), -1)
)
/
LOOKUP(SUM([Technical Declined Transactions(Mn)]), -1)
```

## MoM Business Failure Growth

```tableau
(
    SUM([Business Declined Transactions(Mn)])
    - LOOKUP(SUM([Business Declined Transactions(Mn)]), -1)
)
/
LOOKUP(SUM([Business Declined Transactions(Mn)]), -1)
```

## MoM Approval Rate Change (pp)

```tableau
(
    [Weighted Approval Rate]
    - LOOKUP([Weighted Approval Rate], -1)
) * 100
```

## Technical Failure Share

```tableau
SUM([Technical Declined Transactions(Mn)])
/
WINDOW_SUM(SUM([Technical Declined Transactions(Mn)]))
```

## Cumulative Technical Failure %

```tableau
RUNNING_SUM(
    SUM([Technical Declined Transactions(Mn)])
)
/
WINDOW_SUM(
    SUM([Technical Declined Transactions(Mn)])
)
```

## Pareto Classification

```tableau
IF
    [Cumulative Technical Failure %]
    - [Technical Failure Share]
    < [Parameters].[Pareto Threshold]
THEN "Priority Banks"
ELSE "Remaining Banks"
END
```

## Median Transaction Volume

```tableau
{ FIXED : MEDIAN([Transaction Volume (Mn)]) }
```

## Overall Technical Decline Benchmark

```tableau
{ FIXED :
    SUM([Technical Declined Transactions(Mn)])
    /
    SUM([Transaction Volume (Mn)])
}
```

## Bank Performance Quadrant

```tableau
IF SUM([Transaction Volume (Mn)])
    >= MIN([Median Transaction Volume])

THEN
    IF [Weighted Technical Decline Rate]
        > MIN([Overall Technical Decline Benchmark])
    THEN "Critical Priority"
    ELSE "Strong Performer"
    END

ELSE
    IF [Weighted Technical Decline Rate]
        > MIN([Overall Technical Decline Benchmark])
    THEN "Reliability Concern"
    ELSE "Lower Priority"
    END
END
```
