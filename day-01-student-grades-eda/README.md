# Day 1: Does internet at home go with better grades?

**Dataset:** [UCI Student Performance](https://archive.ics.uci.edu/dataset/320), maths course, 395 students.
**Tools:** Python, pandas, seaborn, scipy

## Question
Do students with internet at home get higher final grades (G3)?

## What I did
1. Loaded and checked the data (no missing values).
2. Dropped 38 students with G3 = 0, since they likely left before the final exam.
3. Explored internet, study time, past failures and absences against G3.
4. Checked correlations and found G1 and G2 leak the answer for G3.
5. Ran a t-test comparing G3 for students with and without internet.

## Findings
1. ___ (your internet line)
2. ___ (your failures line)
3. ___ (your G1/G2 leakage line)

## t-test result
___ (your "Result" line from step 5)

## Caution
These are links, not causes. Students with internet may also have more support at home.
