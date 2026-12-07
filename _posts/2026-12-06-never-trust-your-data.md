---
title: "Never Trust Your Data"
date: 2026-12-06
---

A dashboard can look perfect and still be wrong. Often the problem isn't the chart.
It's one bad record that nobody checked.

I practiced catching those records by building a small validator in Python for
made-up patient data, as part of freeCodeCamp's Python certification.

## The rules

Each record had to pass a few checks:

- Patient IDs look like `P1001`
- Age is a whole number, 18 or older
- Medications are a list of text values
- No fields are missing, and no extra ones sneak in

## My favorite line

```python
'age': isinstance(age, int) and age >= 18
```

It checks the type before the value. If someone types `"thirty"` as an age,
Python stops at the first check instead of crashing on the comparison.

## Matching the whole thing

```python
re.fullmatch(r'p\d+', patient_id, re.IGNORECASE)
```

`fullmatch` requires the entire ID to fit the pattern, so `p1002x` is rejected.
Ignoring case means `P1002` and `p1002` both pass.

## What I took away

Check your inputs before you analyze them, and report *which* field failed and
*where*. "Something is wrong" doesn't help anyone fix it.

[See the full code](https://github.com/Abu-249607/freecodecamp-python/tree/main/medical-data-validator)
