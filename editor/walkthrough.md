## Bound a percentile from histogram counts

Returns [lower bound, upper bound, rank, classification]. Classification is -1 when the whole interval is below threshold, 1 when entirely at or above, and 0 when the bins cannot decide. The upper-bound comparison is deliberately conservative. Invalid arguments and nonfinite results return an empty vector.

1. Open an empty file named `nightingale-demo.blyx`.
2. Type `blyx-nightingale-demo` and select **Nightingale — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
10
30
4
0
```

[Work through the example in the browser](https://www.blyx-lang.space/play?example=package-nightingale)
