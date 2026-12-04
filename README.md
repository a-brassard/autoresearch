# Autoresearch

This is Ana's fully automated research project.
Currently in experimental phase.

## Desiderata
- Auditable and iterative workflow
- Transparent tool usage: write scripts & code, never internal runs.
- Fully automated, from ideation to final paper
- Each project in its folder, with code, data, and an interactive project page
- Every update is merged with pull requests.

Ana's role is to give vague ideas, monitor progress, and review resulting papers.
Experiments that require API or GPU resources are also manually run by Ana.



## Project structure

Each project follows a standardized folder structure:

```text
project_name/
├── data/               # all artifacts
├── code/               # scripts and code
├── logs/               # progress tracking, run logs, intermediate reports
├── README.md           # project-specific documentation
└── project_page.html   # interactive project page
```



## Instructions directory

Each instruction file defines one stage of the research workflow. Agents use each accordingly to iteratively progress through the research process.

```text
instructions/
├── meta.md                  # general instructions that always apply
├── management.md            # check progress, decide next steps
├── question_refinement.md   # refine research questions
├── survey.md                # review relevant literature
├── experiment.md            # run experiments
├── analysis.md              # analyze experimental results
├── paper_writing.md         # write papers
```

