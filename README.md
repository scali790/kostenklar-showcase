# Kostenklar

**Clearer rental utility statements for Switzerland.**

![Fictional amounts · not a customer statement or legal assessment](assets/workflow-mockup.svg)

*Illustrative mockup with fictional data. It shows the workflow, not a screenshot of the product.*

[Visit Kostenklar](https://www.kostenklar.ch/) · [See how it works](https://www.kostenklar.ch/wie-es-funktioniert)

## The problem

A year-end statement can be hard to reconcile if it does not show what was charged, how shared costs were allocated, or which payments were already made. Landlords need a straightforward way to put the statement together; tenants need to see how the balance was reached.

## What I built

I designed and built Kostenklar around two workflows: landlords prepare statements, and tenants review a statement they received. The product connects cost items, allocation keys and advance payments so readers can follow the numbers behind the final balance.

## Worked example

*Fictional figures to illustrate the workflow; not a sample from a customer or a claim about which costs may be charged.*

**Before:** A statement says “Balance due: CHF 240” without explaining the calculation.

**After:**

| Item | Amount |
| --- | ---: |
| Heating share | CHF 960 |
| Hot water share | CHF 240 |
| Total allocated costs | CHF 1,200 |
| Advance payments already made | − CHF 960 |
| Remaining balance | **CHF 240** |

The statement can now be checked line by line. A tenant can ask about a specific allocation or payment rather than disputing an unexplained total.

## Design decision

Make the calculation visible. A balance alone does not show whether the underlying cost, allocation key or payment is the part that needs checking.

## About this repository

This is a standalone public showcase. It contains no production code, private configuration, or real rental documents. The production repository remains private.

**Builder:** [Raphael Scalise](https://github.com/scali790)
