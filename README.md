# A/B Testing Simulator

An interactive playground for designing and running A/B tests. Explore power analysis, sequential testing, sample ratio mismatch detection, and multiple comparison corrections — all in your browser.

![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)
![Statistics](https://img.shields.io/badge/Statistics-Hypothesis%20Testing-6366f1)
![License](https://img.shields.io/badge/License-MIT-green)

## Demo

**[Live Interactive Demo →](https://vgaikwad2910.github.io/portfolio-website/projects/ab-testing-simulator/)**

## Why I Built This

After running hundreds of experiments across Wayfair and Intuit, I kept seeing teams fall into the same traps: peeking at results too early, ignoring practical significance, and missing sample ratio mismatches. This tool makes those concepts tangible and interactive.

## Features

### 1. Power Analysis Calculator
- Set baseline rate, minimum detectable effect, alpha, and power
- Get required sample size and estimated test duration
- Visual power curve plotted on canvas

### 2. A/B Test Simulator
- Configure true conversion rates and sample size
- Single-run mode: see z-test, p-value, and confidence intervals
- **1,000-run mode**: visualize p-value distribution and empirical false positive rate

### 3. Sequential Testing Demo
- Animated chart showing cumulative test statistics over time
- O'Brien-Fleming spending function boundaries
- Side-by-side comparison: fixed-horizon vs. sequential approach
- Demonstrates how peeking inflates Type I error

### 4. Sample Ratio Mismatch (SRM) Detector
- Input expected split ratio and observed counts
- Chi-squared test with pass/fail indicator
- The silent killer most teams never check for

### 5. Multiple Comparisons
- Simulate testing 20 metrics simultaneously
- See how many appear "significant" by pure chance
- Apply Bonferroni and Benjamini-Hochberg corrections
- Interactive visualization of raw vs. corrected thresholds

## Technical Details

All statistics are computed in **pure JavaScript** — no external libraries:

- Normal CDF/inverse via rational approximation
- Z-test with pooled standard error
- Chi-squared CDF for SRM
- O'Brien-Fleming boundary computation
- Benjamini-Hochberg step-up procedure

## Project Structure

```
├── index.html          # Self-contained app (inline CSS + JS)
├── README.md
└── screenshots/
    └── ...
```

## Run Locally

Just open `index.html` in any modern browser. No build step, no dependencies.

```bash
git clone https://github.com/vgaikwad2910/ab-testing-simulator.git
cd ab-testing-simulator
open index.html
```

## What I Learned

- Sequential testing can reduce experiment runtime by 30-50% without inflating error rates
- SRM is far more common than people think — always check before reading results
- The Benjamini-Hochberg procedure is dramatically more powerful than Bonferroni for large metric suites

## License

MIT
