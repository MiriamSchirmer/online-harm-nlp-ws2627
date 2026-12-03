# Applied Natural Language Processing for Online Harm Detection

**University of Konstanz, Winter Semester 2026/27**
Thursdays, 15:15–16:45, C422

**Instructor:** Miriam Schirmer (miriam.schirmer@uni-konstanz.de)

**Office hours:** by appointment; please email to arrange a time

**Course type:** MA S / PhD S, taught in English

---

## About the course

This seminar covers the application of natural language processing (NLP) and large language model (LLM) methods to detect and analyze harmful online discourse, such as hate speech and hostile rhetoric. Topics include text classification, topic modeling, large-scale social media data analysis, and approaches for adapting pre-trained models and LLMs to domain-specific tasks. At the center of the course is an independent research project: students work with real data on a question of their own choosing and present their results in two presentations and a final report. We will be working with Python. No prior programming experience is required.

After an introductory session, the course has three parts. Part 1 is a crash course in NLP (sessions 2 to 4). Part 2 consists of three applied practicals followed by mid-term project presentations (sessions 5 to 9). Part 3 covers advanced topics and project work and ends with the final project presentations (sessions 10 to 14). In the practicals, we work with pre-built Python notebooks in Google Colab.

### Learning objectives

By the end of the course, students will be able to:

- apply NLP methods to real-world data on harmful online discourse;
- navigate methodological and ethical challenges in this area;
- independently design and carry out a small-scale computational research project.

---

## Schedule

<table>
<tr><th>Session</th><th>Date</th><th>Type</th><th>Topic</th><th>Materials</th></tr>
<tr><td align="center">1</td><td>22 Oct</td><td><img src="https://img.shields.io/badge/Intro-lightgrey?style=flat-square" alt="Intro"></td><td><a href="#session-1-22-october-introduction">Course overview</a></td><td><a href="slides/Session01_Intro_MA_NLP_Project.pdf">Slides</a></td></tr>
<tr><td></td><td colspan="4"><b>Part 1: NLP Crash Course</b></td></tr>
<tr><td align="center">2</td><td>29 Oct</td><td><img src="https://img.shields.io/badge/Theory-4C72B0?style=flat-square" alt="Theory"></td><td><a href="#session-2-29-october-text-as-data-and-defining-online-harm">Text as data and defining online harm</a></td><td><a href="slides/Session02_TextData_MA_NLP_Project.pdf">Slides</a><br><a href="https://colab.research.google.com/github/MiriamSchirmer/online-harm-nlp-ws2627/blob/main/notebooks/01_Tokenization_and_Regex_Mini.ipynb">Notebook&nbsp;(Colab)</a></td></tr>
<tr><td align="center">3</td><td>05 Nov</td><td><img src="https://img.shields.io/badge/Theory-4C72B0?style=flat-square" alt="Theory"></td><td><a href="#session-3-5-november-supervised-classification">Supervised classification</a></td><td><a href="slides/Session03_Classification_MA_NLP_Project.pdf">Slides</a><br><a href="exercises/Annotation_Exercise_Session3.xlsx">Annotation&nbsp;sheet</a></td></tr>
<tr><td align="center">4</td><td>12 Nov</td><td><img src="https://img.shields.io/badge/Theory-4C72B0?style=flat-square" alt="Theory"></td><td><a href="#session-4-12-november-transformers-and-llms">Transformers and LLMs</a></td><td><a href="slides/Session04_Transformers_MA_NLP_Project.pdf">Slides</a><br><a href="https://colab.research.google.com/github/MiriamSchirmer/online-harm-nlp-ws2627/blob/main/notebooks/02_Loading_an_LLM_Mini.ipynb">Notebook&nbsp;(Colab)</a></td></tr>
<tr><td></td><td colspan="4"><b>Part 2: Applications</b></td></tr>
<tr><td align="center">5</td><td>19 Nov</td><td><img src="https://img.shields.io/badge/Practical-55A868?style=flat-square" alt="Practical"></td><td><a href="#session-5-19-november-practical-methods-overview-and-guided-topic-brainstorming">Practical methods overview and guided topic brainstorming (project idea due)</a></td><td><a href="slides/Session05_MethodsOverview_MA_NLP_Project.pdf">Slides</a><br><a href="https://colab.research.google.com/github/MiriamSchirmer/online-harm-nlp-ws2627/blob/main/notebooks/03_Methods_Overview_Press_Releases.ipynb">Notebook&nbsp;(Colab)</a><br><a href="data/press_releases_sample.csv">Data (CSV)</a></td></tr>
<tr><td align="center">6</td><td>26 Nov</td><td><img src="https://img.shields.io/badge/Practical-55A868?style=flat-square" alt="Practical"></td><td><a href="#session-6-26-november-practical-automated-fact-checking">Automated fact-checking</a></td><td><a href="https://colab.research.google.com/github/MiriamSchirmer/online-harm-nlp-ws2627/blob/main/notebooks/04_Automated_Fact_Checking.ipynb">Notebook&nbsp;(Colab)</a></td></tr>
<tr><td align="center">7</td><td>03 Dec</td><td><img src="https://img.shields.io/badge/Practical-55A868?style=flat-square" alt="Practical"></td><td><a href="#session-7-3-december-practical-prompting">Prompting</a></td><td><a href="slides/Session07_Prompting_MA_NLP_Project.pdf">Slides</a><br><a href="https://colab.research.google.com/github/MiriamSchirmer/online-harm-nlp-ws2627/blob/main/notebooks/05_Prompt_Competition.ipynb">Notebook&nbsp;(Colab)</a><br><a href="data/hatecheck_dev.csv">Data (CSV)</a><br><a href="https://docs.google.com/spreadsheets/d/1edLPUrUiMkSzmblURZmXbdOsP1ZPWXeFYUCiv0RxPek/edit">Submission sheet</a></td></tr>
<tr><td align="center">8</td><td>10 Dec</td><td><img src="https://img.shields.io/badge/Presentations-DD8452?style=flat-square" alt="Presentations"></td><td><a href="#session-8-10-december-mid-term-presentations-i">Mid-term presentations I</a></td><td></td></tr>
<tr><td align="center">9</td><td>17 Dec</td><td><img src="https://img.shields.io/badge/Presentations-DD8452?style=flat-square" alt="Presentations"></td><td><a href="#session-9-17-december-mid-term-presentations-ii">Mid-term presentations II</a></td><td></td></tr>
<tr><td align="center"></td><td>24 and 31 Dec</td><td></td><td><i>Winter break, no sessions</i></td><td></td></tr>
<tr><td></td><td colspan="4"><b>Part 3: Advanced Topics and Projects</b></td></tr>
<tr><td align="center">10</td><td>07 Jan</td><td><img src="https://img.shields.io/badge/Discussion-8172B3?style=flat-square" alt="Discussion"></td><td><a href="#session-10-7-january-ethics-of-online-harm-research">Ethics of online harm research</a></td><td></td></tr>
<tr><td align="center">11</td><td>14 Jan</td><td><img src="https://img.shields.io/badge/Project%20lab-937860?style=flat-square" alt="Project lab"></td><td><a href="#session-11-14-january-project-lab-or-guest-project-presentation">Project lab or guest project presentation</a></td><td></td></tr>
<tr><td align="center">12</td><td>21 Jan</td><td><img src="https://img.shields.io/badge/Project%20lab-937860?style=flat-square" alt="Project lab"></td><td><a href="#session-12-21-january-project-lab">Project lab</a></td><td></td></tr>
<tr><td align="center">13</td><td>28 Jan</td><td><img src="https://img.shields.io/badge/Presentations-DD8452?style=flat-square" alt="Presentations"></td><td><a href="#session-13-28-january-final-presentations-i">Final presentations I</a></td><td></td></tr>
<tr><td align="center">14</td><td>04 Feb</td><td><img src="https://img.shields.io/badge/Presentations-DD8452?style=flat-square" alt="Presentations"></td><td><a href="#session-14-4-february-final-presentations-ii">Final presentations II</a></td><td></td></tr>
<tr><td align="center"></td><td>mid-Feb or end of Mar</td><td><img src="https://img.shields.io/badge/Deadline-C44E52?style=flat-square" alt="Deadline"></td><td><a href="#3-final-report-70">Project report due</a></td><td></td></tr>
</table>

---

## Research project and assessment

Assessment is based on your research project and consists of three parts.

### 1. Mid-term presentation (15%)

10 or 17 December 2026, in class. You present your research question, your data and the method you plan to use, and you receive feedback before the winter break.

### 2. Final presentation (15%)

28 January or 4 February 2027, in class. You present the current state of your project and, if applicable, preliminary results. It should be clear how the project has evolved since your first presentation.

### 3. Final report (70%)

Deadline: either mid-February or end of March; you commit to a date during your first project presentation. The final report is accompanied by a ~15 minutes discussion (separate meetings with the instructor per team).

### Groups and grading

Projects are done in pairs (individual projects on request). Please submit a short project idea (this can be a very vague topic that can be changed later on), and the names of your group members if you work in a group, by **19 November**.

Each group receives one shared grade for the mid-term presentation, the final presentation and the report. Groups may divide the work as they see fit, but all members are expected to understand the entire project, to present and to answer questions. During the discussion, questions may be addressed to any group member about any part of the project. Reports should include a brief statement of each member's contributions.

---

### Applied political/social science papers

1. Rauh, C. (2023). Clear messages to the European public? The language of European Commission press releases 1985–2020. *Journal of European Integration*, *45*(4), 683–701. [Link](https://doi.org/10.1080/07036337.2022.2134860)
1. Garg, N., Schiebinger, L., Jurafsky, D., & Zou, J. (2018). Word embeddings quantify 100 years of gender and ethnic stereotypes. *Proceedings of the National Academy of Sciences*, *115*(16), E3635–E3644. [Link](https://doi.org/10.1073/pnas.1720347115)
1. Gründl, J. (2022). Populist ideas on social media: A dictionary-based measurement of populist communication. *New Media & Society*, *24*(6), 1481–1499. [Link](https://doi.org/10.1177/1461444820976970)
1. Le Mens, G., & Gallego, A. (2025). Positioning political texts with large language models by asking and averaging. *Political Analysis*, *33*(3), 274–282. [Link](https://doi.org/10.1017/pan.2024.29)
1. Peterson, A., & Spirling, A. (2018). Classification accuracy as a substantive quantity of interest: Measuring polarization in Westminster systems. *Political Analysis*, *26*(1), 120–128. [Link](https://doi.org/10.1017/pan.2017.39)


---

## Weekly content and readings

Each session of the crash course has two prep readings: a chapter from Jurafsky and Martin's textbook *Speech and Language Processing* (3rd edition draft, [freely available online](https://web.stanford.edu/~jurafsky/slp3/)) and an article on online harm. Please read both before the session.

#### Session 1 (22 October). Introduction

Introduction, admin, outline.

<details open>
<summary><img src="https://img.shields.io/badge/Part%201-NLP%20Crash%20Course-34495E?style=flat-square" alt="Part 1: NLP Crash Course" height="36"> &nbsp;sessions 2 to 4</summary>

#### Session 2 (29 October). Text as data and defining online harm

**Read before class:**

1. **[pp. 1–24]** Jurafsky, D. & Martin, J.H. (2026). Words and Tokens. *Speech and Language Processing*. 3rd ed. draft, ch. 2. [PDF](https://web.stanford.edu/~jurafsky/slp3/2.pdf)
1. Fortuna, P. & Nunes, S. (2018). A Survey on Automatic Detection of Hate Speech in Text. *ACM Computing Surveys* 51 (4): 1–30. [Link](https://dl.acm.org/doi/pdf/10.1145/3232676)

#### Session 3 (5 November). Supervised classification

*How can computers learn categories from examples?*

**Read before class:**

1. Jurafsky, D. & Martin, J.H. (2026). Logistic Regression and Text Classification. *Speech and Language Processing*. 3rd ed. draft, ch. 4. [PDF](https://web.stanford.edu/~jurafsky/slp3/4.pdf)
1. Vidgen, B. & Derczynski, L. (2020). Directions in abusive language training data, a systematic review: Garbage in, garbage out. *PLOS ONE* 15 (12): e0243300. [Link](https://doi.org/10.1371/journal.pone.0243300)

#### Session 4 (12 November). Transformers and LLMs

*How do modern language models represent meaning?*

**Read before class:**

1. Jurafsky, D. & Martin, J.H. (2026). Transformers and Pretraining. *Speech and Language Processing*. 3rd ed. draft, ch. 7. [PDF](https://web.stanford.edu/~jurafsky/slp3/7.pdf)
1. Plaza-del-Arco, F.M., Nozza, D. & Hovy, D. (2023). Respectful or Toxic? Using Zero-Shot Learning with Language Models to Detect Hate Speech. *Proceedings of the 7th Workshop on Online Abuse and Harms (WOAH)*, pp. 60–68. [Link](https://aclanthology.org/2023.woah-1.6/)

</details>

<details open>
<summary><img src="https://img.shields.io/badge/Part%202-Applications-34495E?style=flat-square" alt="Part 2: Applications" height="36"> &nbsp;sessions 5 to 9</summary>

### Part 2.1: Applications (sessions 5 to 7)

#### Session 5 (19 November). Practical methods overview and guided topic brainstorming

#### Session 6 (26 November). Practical: Automated fact-checking

#### Session 7 (3 December). Practical: Prompting

### Part 2.2: Mid-term presentations (sessions 8 and 9)

> #### Presentation: Content and Grading Information
>
> General Information
> - **10 minutes** presentation, **5 minutes** discussion (strict timing)
> - All team members present
>
> This first presentation is about the **design** of your project. You should present a plan to get feedback on initial ideas. Presenting first **results** is **optional**. Your presentation should contain (mandatory, except where it states "optional"):
> - **Research question:** what you want to find out and why is it relevant (refer to at least 2 papers)
> - **Data:** source, size, example, labels or variables you need (if applicable)
> - **Method:** what method you plan to use and why it fits your question - if you're project is based on an existing paper, it should be clear what your methodological contribution is
> - **First look (optional!):** first descriptive results or a first test of your method
> - **Report deadline:** tell us which deadline you choose (mid-February or end of March)
> - **Timeline:** next steps, what should be done by when (roughly), what will you have accomplished by the next presentation (realistic goals, progress will be graded based on your goals)
> - **Open questions:** end with one or two questions on which you would like feedback, what you are currently struggling with
>
> Presentations are assessed as a whole based on whether the above points have been fulfilled, choices are explained, results are correctly interpreted (where applicable). Overall structure, clarity, and timing are also part of the assessment.
> 
> [NOTE:] Things can go wrong, topics can change. If you present a different approach in the final presentation, it is fine as long as you explain (this will replace the previous progress goals).

#### Session 8 (10 December). Mid-term presentations I

#### Session 9 (17 December). Mid-term presentations II

*Winter break: no sessions on 24 and 31 December.*

</details>

<details open>
<summary><img src="https://img.shields.io/badge/Part%203-Advanced%20Topics%20and%20Projects-34495E?style=flat-square" alt="Part 3: Advanced Topics and Projects" height="36"> &nbsp;sessions 10 to 14</summary>

#### Session 10 (7 January). Ethics of online harm research

#### Session 11 (14 January). Project lab or guest project presentation

Time to work on your projects, with individual consultations.

#### Session 12 (21 January). Project lab

Time to work on your projects, with individual consultations.

#### Session 13 (28 January). Final presentations I

Groups present the results of their projects.

#### Session 14 (4 February). Final presentations II

Continuation of the final presentations and wrap-up of the course.

</details>


## Materials

- **Slides** are linked in the schedule above after each session and stored in [`slides/`](./slides).
- **Notebooks** for the practicals are stored in [`notebooks/`](./notebooks). Each one has an *Open in Colab* link, so they run in your browser without installing anything.
- **Data sources** for your project: [`data_sources.md`](./data_sources.md) lists dataset repositories and a few example datasets.

<!--
How to add materials (this comment is not shown on GitHub):
1. Export the slides from PowerPoint as PDF (File > Export > PDF), name them like 02_Text_as_Data.pdf
   and upload them to slides/.
2. Upload notebooks to notebooks/, e.g. notebooks/03_Preprocessing.ipynb.
3. In the schedule table, put the links into the last <td></td> (Materials) of that session's row, for example:
   <a href="slides/02_Text_as_Data.pdf">Slides</a>
   <a href="notebooks/03_Preprocessing.ipynb">Notebook</a> <a href="https://colab.research.google.com/github/MiriamSchirmer/online-harm-nlp-ws2627/blob/main/notebooks/03_Preprocessing.ipynb">Open in Colab</a>
-->
