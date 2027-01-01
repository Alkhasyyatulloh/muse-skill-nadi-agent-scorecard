# Examples — Ai Agent Scorecard Nadi

## Example 1: shipped scores

```sh
nadi run main.nadi
```

```text
accuracy=88
speed=74
safety=96
cost=81
total=339 average=84 grade=strong
strong metrics=[88, 96]
```

## Example 2: tests

```sh
nadi test main.nadi
```

```text
test "total is exact" ... ok
test "grade matches average" ... ok
2 passed, 0 failed
```

## Example 3: your own scores

Edit `let scores = [...]` in `main.nadi`, update the two `test` blocks with
your expected total/grade, then run `nadi test main.nadi` before trusting
the report. A metric under 50 prints `watch: <score>`.
