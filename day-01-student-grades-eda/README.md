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
1. **Internet:** students with internet at home average 11.7 in G3, vs 10.7 without (299 vs 58 students).
2. **Past failures:** the clearest link of all. Students with 0 past failures average 11.9, while those with 3 average 8.3 (correlation -0.29).
3. **Leakage:** G1 and G2 correlate with G3 at 0.89 and 0.97, so they nearly give away the final grade. A model predicting G3 should leave them out.

## t-test result
The 1.0 point gap is unlikely to be luck (Welch t-test, p = 0.027). Students with internet at home score higher on average, though this doesn't prove internet causes it.

## Caution
These are links, not causes. Students with internet may also have more support at home.
