# AI_AUDIT — Team AI Verification Log

CS 4379H Cryptography, Fall 2026

**Team name / number:** Group 2

**Paper:** Securing Healthcare with Deep Learning: A CNN-Based Model for medical IoT Threat Detection 

**AI assistant(s) used (name and version, e.g., "ChatGPT (GPT-5), Claude (Sonnet 5)"):** Claude (Opus 5), ChatGPT  (GPT-6)

## How to use this log

AI use in this project is required, not banned. Every AI output your team relies on (a claim you repeat, a citation you include, code you commit, an idea you adopt) must appear here as one row, whether or not it turned out to be correct. You do not need to log throwaway drafts or outputs you discarded without using.

One log per team, kept in the root of your GitHub repository and updated as you work, not reconstructed at the end. Commit history should show it growing over the semester. The completeness and honesty of this log is graded under Project Code; catching an AI error earns credit, hiding one costs it.

## Categories

| Code | Category |
|------|----------|
| FC | Fabricated citation (paper, author, or venue that does not exist or does not say what was claimed) |
| NA | Nonexistent API or function (library, method, flag, or parameter that does not exist) |
| MR | Misstated result (real source, but the number, finding, or claim is wrong) |
| CW | Code runs but is wrong (executes without error, output is incorrect) |
| OC | Overclaim (true in a narrow case, stated as general) |
| OK | Verified correct (the output survived verification) |

## Log

*Role is one of: Reviewer, Archaeologist, Student Researcher, Reproducibility Checker, Quanta Correspondent. Add rows as needed.*

| # | Date | Role | What the AI claimed or produced (short quote or summary) | Category | Verified? (yes / no / partially) | How you checked it (source, test, experiment) | Team member |
|---|------|------|-----------------------------------------------------------|----------|----------------------------------|-----------------------------------------------|-------------|
| 1 | 9/28/2026 | Reviewer | A markdown version of the AI Audit document. | OK | yes | Opened the .md file in VS Code and viewed it. | John Mattes |
| 2 | 9/28/2026 | Student Researcher | Ideas for further investigation on the chosen topic | OK | Yes | Compared the idea with the paper's multiclass classification problem and verified that class weights can be used during training to achieve desired results | Kai Jones |
| 3 | 9/28/2026 | Student Researcher | An idea to improve the CNN model via further feature engineering and per-class metrics rather than aggregate metrics. | OK | Yes | Towards the end of their paper, the authors also mention that future studies based off of their work could be improved by further feature engineering for the CNN model to better realize more niche attack variants. | John Mattes |
| 4 | 10/30/2026 | Student Researcher | An idea to hide attack types that the model performed well with from the training set to see if the model can still identify them as attacks versus as benign. | OK | Yes | We verified which classes the model recommended to hide which were the ones that the model had great success in labeling correctly when testing. | John Mattes |
| 5 | 11/6/2026 | Reproducibility Checker | Used ChatGPT to help create directory, import, and run original CNN implementation. Helped conceptualize layout for CLI and attack withholding process. | OK | Yes | CNN ran and was able to reproduce results from the original project. | Hunter Bowen |
| 6 | 11/24/2026 | Reproducability Checker | Generates a PNG file displaying the resulting confusion matrices using matplotlib. | OK | Yes | Compare outputs between PNG image and the terminal | Kyle Haake |
| 7 | 11/28/2026 | Archaeologist | Found a paper that directly cites the Mohammadi et al (2024) paper. | OK | Yes | Checked the newer paper to ensure it actually cites the Mohammadi et al (2024) paper. Everything is correct except for the author names which was odd. | John Mattes |
| 8 | 11/28/2026 | Archaeologist | Identified a significant source the Mohammadi et al (2024) paper uses | OK | Yes | Visited the site to ensure the content was relavent. | Kai Jones |
| 9 | 11/13/2026 | Reproducability Checker | Produced explanations of the structure and functions of the matplotlib tool | OK  | Yes | Checked the matplotlib documentation on their site | Kai Jones |
| 10 | 11/20/2026 | Reproducibility Checker | Produced code/structure of function create_csv_output| OK| Yes| I tested the program and saw the creation of metrics in metrics.csv | Axel Suarez|

## End-of-semester summary (fill in before the final demo)

- Total AI outputs logged: 10 &nbsp;&nbsp; Verified correct: 10 &nbsp;&nbsp; Failed verification: 0

- The two most consequential AI failures (present these in Task 6, lessons learned):

  - Failure 1:

  - Failure 2:

- Which verification habit saved your team the most time?
  checking to see if the output of said program/function was accurate to our objective.
