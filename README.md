# Individual Report: Synthetic Replication (EDSL)
**MACS 30755 | Due: May 29, 2026**

---

## 1. Human Survey Data Source (target: 200–300 words)

This replication draws on the Pew Research Center's 2023 report, "AI in Hiring and Evaluating Workers: What Americans Think," based on a survey of 11,004 U.S. adults conducted December 12–18, 2022 through Pew's American Trends Panel — a nationally representative, probability-based panel recruited by mail. The sample was weighted by gender, age, race and ethnicity, education, and political party registration to align with U.S. Census benchmarks.

The question selected for replication asks: "How much of a problem, if at all, is racial or ethnic bias when it comes to hiring and promotion decisions at most companies?" Respondents chose from three options: "A major problem," "A minor problem," or "Not a problem at all." This question was chosen for two reasons. First, it produces a clear three-category response distribution that is directly replicable with AI agents using a multiple-choice format. Second, it exhibits strong demographic variation across racial and ethnic groups, making it well suited for testing whether AI agents can reproduce subgroup-level patterns.

The benchmark visualization is Figure 4 from the Pew report (Appendix A), which shows the percentage of U.S. adults within each racial and ethnic group who describe racial or ethnic bias in hiring as "a major problem." The figures are: Black adults (64%), Hispanic adults (57%), Asian adults (47%), and White adults (30%). This 34-percentage-point gap between Black and White respondents is the primary pattern the AI replication must reproduce to be considered successful.

---

## 2. AI Survey Design and Persona Construction (target: 250–400 words)

**Model and Platform**

The survey was run using EDSL (Expected Parrot Domain-Specific Language, v1.0.8) with GPT-4o as the language model, accessed through Expected Parrot's Coop platform for remote inference. GPT-4o was selected because it is the recommended default in the course workshop notebook and because it has demonstrated the strongest performance on attitude replication tasks relative to cost among the available models.

**Persona Construction**

Two runs were conducted with different persona designs to test whether richer demographic context improved replication accuracy.

Run 1 constructed agent personas along two dimensions: race and ethnicity (the primary breakdown in the Pew benchmark) and education level (a secondary dimension included because the Pew appendix reports that educational attainment shapes awareness of and attitudes toward AI in hiring). For race and ethnicity, four groups were created to match the Pew report exactly: White (non-Hispanic), Black or African American, Hispanic or Latino, and Asian American. For education, two levels were used: college graduate or higher, and high school diploma or some college but no four-year degree. This produced a 4 × 2 grid of eight distinct agent personas.

Run 2 tested whether adding political affiliation and region would reduce the stereotyping observed in Run 1. Political affiliation was chosen because it is one of the strongest predictors of attitudes toward racial bias in the Pew appendix. Region adds geographic context correlated with both race composition and local labor market experiences. Eight agents were created: two White agents (Republican/Midwest and Democrat/Northeast), two Black agents (Democrat/South and Independent/South), two Hispanic agents (Democrat/Southwest and Independent/West), and two Asian agents (Democrat/West and Independent/West).

Each agent was assigned a plain-language persona description in addition to the structured trait dictionary, following workshop guidance (Cell 47) that sparse trait labels produce prototype-stereotyped responses while richer persona descriptions produce more realistic variance.

**Survey Instrument**

The question wording was taken directly from the Pew 2023 topline questionnaire PDF. No modifications were made to the question text. The three response options were presented in the same order as in the original instrument.

**Runs per Agent**

Each agent was run three times (n=3) using temperature=1.0. This follows the workshop recommendation that single runs produce deterministic responses, while averaging across three runs produces more stable proportions. Each run involved 8 agents × 1 question × 3 runs = 24 API calls (48 total across both runs).

---

## 3. Comparative Analysis (target: 300–500 words)

**Overall Pattern**

Figure 1 presents side-by-side bar charts comparing the percentage of human and AI respondents who described racial or ethnic bias in hiring as "a major problem," disaggregated by racial and ethnic group. The AI-simulated responses failed to reproduce the directional ordering of groups from the human benchmark. In both runs, Black, Hispanic, and Asian agents all answered "A major problem" at 100%, making them indistinguishable from one another. White agents were the only group to show any variation across either run. The 34-percentage-point spread that characterizes the human data — Black (64%), Hispanic (57%), Asian (47%), White (30%) — was entirely absent from the AI output.

**Group-Level Alignment and Divergence**

In Run 1 (Race × Education), the AI results by race were: White = 67%, Black = 100%, Hispanic = 100%, Asian = 100%. The error was smallest for Black respondents (36.0 pp) and largest for Asian respondents (53.0 pp), though errors of this magnitude represent failure for all four groups. The MAE across the four racial groups was 42.2 percentage points.

Run 2 (Race × Party × Region) produced White = 50%, Black = 100%, Hispanic = 100%, Asian = 100%. Adding political affiliation and region reduced the White error from 36.7 pp to 20.0 pp, but produced no improvement whatsoever for Black, Hispanic, or Asian agents (errors unchanged at 36.0, 43.0, and 53.0 pp respectively). The MAE fell from 42.2 pp to 38.0 pp — a modest 4.2 pp improvement driven entirely by the White group.

**Sub-Group Breakdowns**

Figure 3 (Run 1, Race × Education) shows that education made no difference for any non-White group. The only departure from 100% was White/No college at 33%, while White/College remained at 100% — moving in the opposite direction from the human benchmark, where White adults overall sit at 30% regardless of education level.

Figure 2 (Run 2, Race × Party) makes the pattern starker: every cell in the heatmap is 100% except White/Republican = 0%. Political affiliation had zero effect on Black, Hispanic, or Asian agents. The only operative variable across both runs was a "White + conservative/lower-status signal" combination — White/Republican produced 0%, White/No college produced 33%, and every other combination produced 100%.

**Summary Statistics**

The mean absolute error (MAE) across the four racial groups was 42.2 pp (Run 1) and 38.0 pp (Run 2). The largest single-group error in both runs was for Asian respondents (53.0 pp); the smallest was for Black respondents (36.0 pp). The AI did not correctly reproduce the rank ordering of the four groups: in both runs, Black, Hispanic, and Asian agents were tied at 100%, with no differentiation between them.

Overall, the AI response distribution was heavily skewed toward the upper end of the scale: 91.7% of Run 1 responses selected "A major problem" and 8.3% selected "A minor problem." In Run 2, 87.5% selected "A major problem" and 12.5% "A minor problem." "Not a problem at all" was selected zero times across all 48 API calls. By comparison, the full human sample showed approximately 31% selecting "A major problem."

---

## 4. Discussion (target: 200–300 words)

The results reveal a ceiling effect rather than the moderate compression described in prior silicon sampling literature. GPT-4o did not produce a compressed version of the human distribution — it produced a near-uniform distribution where almost every agent, regardless of race, education, or region, responded "A major problem." The model's output has essentially one degree of freedom: White agents assigned a conservative or lower-education signal (Republican, No college) fell below 100%, while every other combination hit the ceiling.

This pattern is best described as prototype stereotyping. Rather than simulating a distribution of individuals within each demographic group, the model maps demographic labels to fixed archetypes. "Black American," "Hispanic American," and "Asian American" are each resolved to a prototype that treats racial bias in hiring as a major problem, with no variance across party, education, or region. The White archetype is slightly more flexible — it responds to political and educational cues — but even here the model produces binary outcomes (0% or 100%) rather than the moderate 30% baseline in the human data.

Two mechanisms likely explain this. First, LLMs are trained on text that skews toward educated, online, and relatively progressive audiences, making it structurally difficult to simulate the lower baseline concern about racial bias among groups where that concern is empirically lower. Second, even with richer persona descriptions, the model is responding to a demographic label rather than to lived experience. A real White adult who rates racial bias as not a major problem may be drawing on their own labor market history and social network; the AI agent has no such experiential anchor.

These results suggest that AI agents, at least with GPT-4o at this persona richness, are unsuitable for replicating the absolute magnitude of attitudes on racially charged survey items. They may still be useful for identifying which items will produce demographic variation at all — but the size and direction of that variation cannot be trusted. Future replications could test whether models fine-tuned on survey microdata, or personas enriched with explicit attitudinal prior statements, reduce the ceiling effect observed here.

---

## 5. Appendix

### A. Code

Full annotated code is in `pew2023_ai_hiring_replication.ipynb`. To reproduce:
1. Install EDSL: `pip install edsl`
2. Set your Expected Parrot API key via `getpass` in Cell 5
3. Run all cells in order
4. Find the runs in your Coop dashboard under: "Pew2023-AI-Hiring-racial-bias-replication-v1" (Run 1) and "Pew2023-AI-Hiring-racial-bias-replication-v2-rich" (Run 2)

### B. Figures

**Figure 1** (`fig1_human_vs_run1_vs_run2.png`): Side-by-side bar chart comparing % saying "A Major Problem" for each racial/ethnic group across Human (Pew 2023), Run 1 (Race+Education), and Run 2 (Race+Party+Region). MAE for each AI run displayed in legend.

**Figure 2** (`fig2_run2_race_x_party.png`): Heatmap of Run 2 AI responses broken down by race (rows) and political affiliation (columns). Values show % "A Major Problem" within each cell. White/Republican = 0%; all other cells = 100%.

**Figure 3** (`fig3_run1_race_x_education.png`): Heatmap of Run 1 AI responses broken down by race (rows) and education (columns). Values show % "A Major Problem" within each cell. White/No college = 33%; all other cells = 100%.

### C. Summary Statistics

| Race/Ethnicity | Human % (Pew 2023) | Run 1 % (Race+Edu) | Run 2 % (Race+Party+Region) | Err R1 (pp) | Err R2 (pp) |
|---|---|---|---|---|---|
| White    | 30 | 67 | 50 | 36.7 | 20.0 |
| Black    | 64 | 100 | 100 | 36.0 | 36.0 |
| Hispanic | 57 | 100 | 100 | 43.0 | 43.0 |
| Asian    | 47 | 100 | 100 | 53.0 | 53.0 |
| **MAE**  |    |     |     | **42.2** | **38.0** |

**Overall response distributions:**

| Response | Human % (approx.) | Run 1 % | Run 2 % |
|---|---|---|---|
| A major problem | ~31 | 91.7 | 87.5 |
| A minor problem | ~48 | 8.3 | 12.5 |
| Not a problem at all | ~21 | 0.0 | 0.0 |

**Data source:** Pew Research Center (2023). AI in Hiring and Evaluating Workers: What Americans Think. https://www.pewresearch.org/internet/2023/04/20/ai-in-hiring-and-evaluating-workers-what-americans-think/

**Model:** GPT-4o (via Expected Parrot Coop, remote inference), EDSL v1.0.8

**Reference:** Argyle, L.P., Busby, E., Fulda, N., Gubler, J., Rytting, C., & Wingate, D. (2023). Out of One, Many: Using Language Models to Simulate Human Samples. *Political Analysis, 31*(3), 337–351.
