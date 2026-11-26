# 📝 Writing Papers

Everyone has their own way of organizing files and writing papers. Below is my approach that has worked well for me over the years. If you're my student and write papers with me, **I expect you to follow this approach** so that we can be on the same page and work efficiently together.

Note that if we collaborate with others, we can adapt how we write and organize files as needed. Typically, the main group lead will decide how to organize things and the rest of us will follow their lead. For example, if we lead a paper, then we will follow my approach below. But if we collaborate on a paper led by others, then we will follow their approach.

## Writing Style

- Tell a clear story and use concise language. Prefer direct sentences and avoid passive voice when it makes the writing less clear.
- Keep paragraphs focused and reasonably short. Start a new paragraph for a new idea, and keep the sentences in each paragraph connected.
- Use "such as" for examples and "like" for similarity. Spell out numbers below ten in prose.
- The introduction should interest readers and give them a high-level understanding of the paper's main ideas and takeaways.
- Prefer high-level descriptions over technical ones.
  - People will not be interested in reading the rest if they can't understand (or get excited about) the Intro.
  - Start technical sections with something high level, e.g., an overview picture or algorithm. Don't go directly into formulae and theorems.
  - Before (or after) presenting some technical things (e.g., a theorem), explain why it is needed or useful.
- Think of a presentation as an introduction to a paper (i.e., after seeing the slides, people will want to read the paper); and think of the paper as an introduction to the work/code (i.e., after reading the paper, people will want to use your work/code).

## LaTeX Writing

- Use `~\cite{..}` and `~\ref{...}`: this ensures that the reference and figure numbers are not separated by a line break.
- Use `\autoref` for figures, tables, sections, equations, etc. This will automatically add the correct prefix (e.g., "Fig.", "Table", "Section", "Eq.") to the reference. E.g., `In~\autoref{fig:ex}, ...` gives `In Fig. 1, ...`

## Managing Git Repo and File Structure

### Use Git

**Use Git (e.g., GitHub) for version control.** This is essential for managing changes to the paper, especially when collaborating with others.

- Even if we use something like `Overleaf`, link it to a GitHub repo.

### Separate GitHub Repo for Each Project

- Name the repo `paper_projectname`, e.g., `paper_gentree` where `gentree` is the name of the work.
- I do not put the conference name in the repo name because the paper might end up not being in that conference. Instead I use the `filename` and (optionally) a `git tag` ([shown below](#after-submission)) to identify submissions to a conference.

### File Structure

**Keep it simple.** I prefer a very simple file organization: **as few files and directories as possible**. One directory per paper (which is a clone of a GitHub repo), e.g., `paper_gentree`.

1. `paper.tex`: a **single** `TeX` file for the entire paper.
   - Some might prefer using multiple files / directories (e.g., `intro.tex`, `eval.tex`, `sections/related.tex`). But I find it easier to just use a single file because I can easily search and replace for things and I don't have to switch between files, which interrupts my flow.
   - Even when sharing or collaborating with others, where conflicting edits can arise, a single file still works well because Git is pretty good at resolving conflicts. I have been using this approach for the last 10+ years and rarely have unresolved conflicts. Conflicts do happen with this approach, but they also happen with multiple files.
   - I use this approach for all projects, including proposals (`proposal.tex`) and presentations (`slides.tex`).
   - Sometimes I append things to the end of the file to indicate the venue (e.g., `paper-cacm26.tex` for a paper submitted to CACM). But the main idea still remains: an entire paper in a single file.
1. `paper.bib`: a **single** `bib` file for bibliography references.
   - Using a single `bib` file makes it easier to manage and search for references. Others might prefer multiple bib files (e.g., `refs1.bib`, `refs2.bib` for different sections). My collaborators sometimes put in their own bib files.
   - Do not symbolically link to a shared bib file (e.g., `~/myrefs.bib`) because it can cause issues when sharing the paper with others (e.g., for review or collaboration), and if you update the shared bib file, it can break other work that also uses it. Instead, **just copy the bib file to the paper directory and use it there** to keep things self-contained.
   - Bib entry conventions: use `authorYearFirstWordOfTitle` as the bib entry key, e.g., `duong2020verifying` for a paper by Duong in 2020 with the title "Verifying ...". This makes it easier to remember and use the bib entries in the paper. Google Scholar also uses this convention when you export bib entries, so it is easy to copy and paste from Google Scholar to your bib file.
     - If there are multiple papers by the same author in the same year, add a number to the end of the key, e.g., `duong2026verifying`, `duong2026verifying2`, etc.
1. `figures/`: a directory containing all figures for the paper.
   - If there are just a few figures, I might just put them in the same directory as the paper file. But if there are many figures, I prefer to keep them in a separate directory.
   - As with the bib file, do not symbolically link to a shared figures directory (e.g., `~/myfigs/`) because it can cause issues when sharing the paper with others.
1. `arch.(pdf|png)` (optional): a diagram describing the architecture of the framework or tool.

## Writing Order for Research Papers

I often write papers in the following order. For a concrete example, see the [`Dynaplex` paper](https://roars.dev/pubs/ishimwe2021dynaplex.pdf) published at `OOPSLA'21`.

1. **Overview** section (Section 2).
   - Start with this section, which should contain an **illustrative or concrete example**.
   - After reading this illustrative example (and perhaps the **Introduction**), the readers should have a good understanding of the approach.
   - _The goal is to have the readers (or reviewers) make up their mind whether they like or do not like the proposed work after reading this part._
   - A good place to add an **overview figure** highlighting the architecture and main components of the technique or tool.
   - Can also summarize background or important concepts in this section.
   - Typically contains:
     - An architecture or overview figure of the approach (e.g., Fig 1 in the `Dynaplex` paper)
     - A motivating or illustrative example
       - Sec 2.1: Show how `Dynaplex` works at a high level on an input program and what results it produces.
     - Main definitions and background (optional)
       - Sec 2.2: General background on dynamic inference and specific features/properties of `Dynaplex`
1. **Experimental** section (Section 4).
   1. Some implementation details, e.g., how the technique is implemented, what tools or libraries are used, etc.
   1. Research Questions (RQs), e.g., RQ1: How accurate is the technique? RQ2: How efficient is the technique? RQ3: How does it compare to existing approaches?
   1. Benchmark programs: describe benchmarks used to answer the RQs, and why they are good benchmarks for this purpose.
   1. Experiment setup
      - Machine specs
      - How experiments were run (multiple times and report the mean, etc.)
   1. Results and analysis
      - For each RQ, present the results and analyze them. E.g., for RQ1, show the accuracy results and analyze them (e.g., why is it accurate or not accurate? What are the factors that affect accuracy?)
        - Don't just focus on positive results. If there are negative results, report and analyze them as well. E.g., for benchmark X, the technique does not perform well because of reasons Y and Z.
1. **Algorithm/Techniques** (Section 3).
1. **Related Work** (Section 5).
   - Break into multiple subsections if necessary.
   - After each subsection that talks about related work, have a new paragraph and talk about why my work is different from or related to other work.
1. **Conclusion** (Section 6).
   - This should be the _conclusion_, not the _summary_.
   - Future work can also go here.
1. **Introduction** (Section 1).
   - Write this last, because by the time I write the Intro, I would already have all needed info (e.g., so I can summarize the difference with the state of the art, technical contributions, and results).
   - Typically contains several main things:
     - What is the problem? Why is it important (i.e., if we can solve it, then what do we accomplish)?
     - Existing work: basically answering why it is challenging (i.e., why is existing work not sufficient)?
     - The proposed approach of this paper: how does it address the limitations of existing work listed above? What other benefits does it have?
     - Results: briefly summarize the results.

## Sending Me Drafts

When you have a draft ready, share it with me and I'll provide feedback. Several things to keep in mind when sharing drafts with me:

1. Use **GitHub** for sharing drafts. If you use Overleaf then make sure you link it to a GitHub repo that I have write access to. This is because I often make edits offline using an external editor (e.g., `VSCode` or `Emacs`).
1. **Do not** have too many `TODO` or `FIXME` or `CITE` in the draft. I don't need everything to be perfect but when there are just too many of these, it greatly disrupts my reading flow and makes it hard for me to understand the paper.
1. Do not send me very incomplete drafts. If there are incomplete sections, I will likely just skip them and not read them. If you don't have a complete draft, but some sections are complete, then you can share those sections with me and I can provide feedback on those sections.
1. Make sure your draft has _complete_ **Overview** and **Experimental** sections. The **Overview**, which includes an illustration of the technique, is the most important as it helps me (reading as a reviewer) understand the approach and the main ideas of the paper. The **Experimental** section is also important because it shows the results and the analysis. This allows me to suggest improvements to the experiments and results, which can take a lot of time and effort to improve.
   - It is also helpful if you have the **Introduction** section complete as well, and if it is available then I will start with the Introduction because it gives me a good overview of the paper and helps me understand the motivation and contributions.

## After Submission

After submitting a paper, I save a copy of the submitted pdf file and create a tag for the latest commit to keep a history of that submission.

1. Save the submitted pdf file as `VenueYearX.pdf`, where `X` is `submit` for the original submission version, `final` for the final (camera-ready) version, and `rI` for the `i`th revision for additional revisions between the original submission and final (e.g., for journals).
    ```
    git add icse2021submit.pdf
    ```
1. Then create an annotated tag for the commit:
    ```
    git tag -a icse2021submit -m "ICSE 2021 original submission" commit_hashid (optional)
    git push origin icse2021submit
    git show icse2021submit
    ```

## Rebuttal

1. **Thank you note**: Start with a thank you note to the reviewers for their time and feedback. Reviewing is a thankless job and reviewers often put in lots of time and effort to provide feedback. Even if the reviews are harsh and you hate them, **do it anyway**.

After submitting a rebuttal, save a copy of the reviews and rebuttal as a plain `text` file:

```
git add pldi2023-reviews.txt
git commit -am "reviews and rebuttal"
```

## Presentations

1. **Title slide** with paper title, authors (highlight or underline the presenter's name), affiliations, conference or event name, and date.
1. **Number your slides**. This is useful when people want to ask questions (or give feedback) on specific slides (e.g., "on slide 10, you said ...").
1. **Every slide takes approximately 1 minute**. Using this rule of thumb, you can estimate how many slides you need for your presentation.
1. **Avoid technical stuff**.
   - Avoid slides that are too technical (e.g., formulae, code snippets, algorithms, etc.) unless absolutely necessary.
   - _Focus on motivation and high-level ideas_. **The goal of the presentation is to get people interested in your work, talk to you, and read your paper**, which has more technical details.
1. [Optional] Use **LaTeX/Beamer** for slides. It's easier to update and maintain consistency with the paper.

See also [Research Practice](Research-Practice) for authorship and venue selection.
