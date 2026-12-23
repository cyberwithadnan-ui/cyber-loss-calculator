# Cyber Loss Calculator

Estimate how often a cyber event could happen and what it could cost. It simulates 100,000 years and shows the likely yearly loss in dollars, with a chart, and compares it with the cost of a control.

**Try it:** https://cyberwithadnan.com/cyber-loss-calculator/

## Use it
There is nothing to install. Download `index.html` and open it in a browser.

1. Pick an example event, then replace the sample numbers with your own.
2. Add a control if you want to compare its cost with the loss it avoids.
3. Select **Calculate**, then **Copy summary**.

## How it works
1. The yearly event rate and the cost of each event are drawn from PERT distributions, using your low, most likely and high estimates.
2. The number of events in each simulated year is drawn from a Poisson distribution.
3. The costs are added up for each year, then the average and the worst 1 in 10 and 1 in 100 years are reported.

The random numbers are seeded, so the same inputs always give the same answer. This is a simplified version of the FAIR approach and is not endorsed by the FAIR Institute.

It uses math, not AI. What you enter stays in your browser.

## Change it
Edit the sample events in the `S` list, and the simulation in the `simulate` function.

## Limits
- **All sample numbers are made up.** Don't quote them as real costs.
- The result is only as good as your estimates.
- It treats events as independent and models one type of event at a time.
- It is not financial or insurance advice.
- It is for education and is not professional advice.

## License
MIT. Made by [CyberwithAdnan](https://cyberwithadnan.com).
