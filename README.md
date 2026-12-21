# Logical Words in Child Language

This analysis estimates when children begin producing **sentential and discourse negation** in English, Mandarin, French and Japanese. It fits population growth curves to monthly CHILDES data. The onset estimate is the fitted Gompertz lag in months. An individual child’s first recorded use may occur at a different age.

The main comparison contains **13 series** across four languages, with seven sentential and six discourse estimates.

| Language | Sentential | Discourse |
|---|---|---|
| English | *no*, *not* (including *n’t*) | *no* |
| Mandarin | 不 *bù*, 没 *méi* | 不 *bù*, 没 *méi* |
| French | *non*, *pas* | *non* |
| Japanese | *nai* | *nai*, *iya* |

Japanese sentential *iya* could not be estimated reliably. The model failed to converge with sparse data, so the main tables and figures exclude that series. The language-level results and the Phase 2 audit retain the fit for review.

Spanish and German are maintained separately. The commands below run only the four languages in the table.

## Setup

Start in the repository root. For a new checkout, run

```sh
git clone https://github.com/ybai1110/Logical-Words-in-Child-Language.git
cd Logical-Words-in-Child-Language
```

The analysis used R 4.5.2, `brms` 2.23.0 and `rstan` 2.32.7. Model fitting requires a working C++ toolchain for Stan. Install the R packages in an R session.

```r
install.packages(c(
  "childesr", "tidyverse", "arrow", "bit64", "stringi", "knitr",
  "brms", "rstan", "posterior", "ggeffects", "ggrepel", "gridExtra",
  "ragg", "systemfonts"
))
```

R supplies `grid`, `tools` and `utils`. The commands below use `knitr` to execute the notebooks and write the analysis outputs. Rendering full PDF documents additionally requires `rmarkdown`, Pandoc and a TeX installation with XeLaTeX. The Mandarin model notebook specifies `xeCJK` and PingFang SC.

The extractors request [CHILDES](https://talkbank.org/childes/) release `2026.1` with `childesr` and reuse matching local caches. Allow network access for the first download. English, French and Japanese start from tokens. Mandarin starts from utterances and tokenizes them in R. Keep [the Japanese lexicon](japanese/japanese_neg_lexicon.csv) in `japanese/`. Each modeling notebook defines its own rate, fitting and diagnostic functions.

## Execution order

Run each notebook in a fresh R session with its own directory as the working directory. Each language needs its extraction output before modeling. Run the combined summary after all four modeling notebooks finish.

| Step | Working directory | Notebook |
|---:|---|---|
| 1 | `english/` | [English_functionword_extraction.Rmd](english/English_functionword_extraction.Rmd) |
| 2 | `english/` | [English_Negation_PlotsAndCurves.Rmd](english/English_Negation_PlotsAndCurves.Rmd) |
| 3 | `mandarin/` | [Mandarin_functionword_extraction.Rmd](mandarin/Mandarin_functionword_extraction.Rmd) |
| 4 | `mandarin/` | [Mandarin_Negation_PlotsAndCurves.Rmd](mandarin/Mandarin_Negation_PlotsAndCurves.Rmd) |
| 5 | `french/` | [French_functionword_extraction.Rmd](french/French_functionword_extraction.Rmd) |
| 6 | `french/` | [French_Negation_PlotsAndCurves.Rmd](french/French_Negation_PlotsAndCurves.Rmd) |
| 7 | `japanese/` | [Japanese_functionword_extraction.Rmd](japanese/Japanese_functionword_extraction.Rmd) |
| 8 | `japanese/` | [Japanese_Negation_PlotsAndCurves.Rmd](japanese/Japanese_Negation_PlotsAndCurves.Rmd) |
| 9 | `summary/` | [Combined_Negation_Curves_and_Onsets.Rmd](summary/Combined_Negation_Curves_and_Onsets.Rmd) |

### Extract and model each language

The table lists the notebooks to knit directly in RStudio. To run steps 1–8 from a terminal, start in the repository root. Each invocation starts a fresh R session. The modeling notebooks can sample models when a fit is missing, its inputs have changed or a diagnostic retry is needed. To use existing results without any sampling, skip to step 9.

```sh
(
  set -e
  for language in english mandarin french japanese; do
    (
      cd "$language"
      for step in functionword_extraction Negation_PlotsAndCurves; do
        Rscript --vanilla -e '
          prefix <- tools::toTitleCase(basename(getwd()))
          notebook <- paste0(prefix, "_", commandArgs(trailingOnly = TRUE)[1], ".Rmd")
          knitr::opts_chunk$set(error = FALSE, dev = "ragg_png",
                                fig.path = file.path(tempdir(), "fig-"))
          knitr::knit(notebook, output = tempfile(fileext = ".md"))
        ' "$step"
      done
    )
  done
)
```

### Combine the saved estimates

For step 9, knit [Combined_Negation_Curves_and_Onsets.Rmd](summary/Combined_Negation_Curves_and_Onsets.Rmd) in `summary/` or run the following from the repository root. It reads each language's saved onset table and two scope curve tables. The main summary needs no historical audit files and never fits models.

```sh
(
  cd summary || exit 1
  Rscript --vanilla -e '
    knitr::opts_chunk$set(fig.path = file.path(tempdir(), "fig-"))
    knitr::knit("Combined_Negation_Curves_and_Onsets.Rmd", output = tempfile(fileext = ".md"))
  '
)
```

The summary checks that the 13 onset and curve keys match in both directions. It also recounts Table 1 when all four processed token files and age-exclusion summaries are available. The notebook includes an optional historical audit for installations with the original snapshot, sampling logs and cached fits.

## Counting and modeling rules

- Retain finite ages from birth to under 72 months and round down to whole months. Only target-child speech contributes to the fitted series. The sample counts include observed speech at ages 0–10.
- Set target counts and denominator contributions to zero for the **0–10 month baseline**. From **11–71 months**, include every month with observed child speech. Fill missing target counts with zero and leave months without child speech unobserved.
- For every word and scope, compute `1000 * cumsum(target_count) / cumsum(total_child_tokens)`, using zero while the denominator is zero. All series in a language share the same cumulative denominator at each age. A separate overall model uses the monthly percentage.
- Fit Bayesian Gompertz curves with four chains, 10,000 iterations per chain, 5,000 warmup iterations, seed 16 and `adapt_delta = 0.95`. Each fit yields 20,000 post-warmup draws. The lag prior is uniform from 10 to 72 months.
- Retry any fit with a divergence or maximum R-hat above 1.01 using `adapt_delta = 0.99` and `max_treedepth = 12`. The main four-language comparison requires zero divergences and maximum R-hat at most 1.01 for each included fit.
- Report the posterior mean lag and central 95% credible interval. Estimates near 10 months warrant caution because the lag prior starts there.

## Output files

Within each language directory, `<language>_data/raw_data/` holds source caches and age-exclusion summaries. The extractor writes `<language>_data/processed_data/<language>_tokens_processed.feather`. The modeling notebook saves the fitted child series and onset tables alongside that file and stores Stan fits in `<language>_model/modeling/`.

| Output in `summary/` | Contents |
|---|---|
| `combined_negation_scope_age_of_production.csv` and `.RDS` | The 13 included onset estimates, posterior standard deviations and interval endpoints |
| `combined_negation_scope_curves.RDS` | Observed and fitted values by month for the same 13 series |
| `combined_onset_plot`, `combined_sentential_curve_plot`, `combined_discourse_curve_plot` | Main figures in PNG and RDS formats |
| `table_1_sample_counts.csv` | Contributing corpora, speaking children, tokens and age exclusions when extraction outputs are present |
| `phase2_model_diagnostics.csv` | Optional audit of the 25 canonical fits |
| `phase2_original_vs_new_comparison.csv` and `phase2_original_vs_new.png` | Optional 14-row audit table and a figure of the 13 included series |

## Spanish

This is the Spanish section of the Logical Words in Child Language project, which examines morphemes corresponding to logical concepts, including negation, conjunction, disjunction, and affirmation in Spanish.

For Spanish, the analysis tracks the developmental emergence of high-frequency target function words in spontaneous child speech, with attention to their syntax, semantics, and use in discourse.

### Function Words Analyzed
| Category | Spanish Forms | Description of Function | Representative Research |
|---|---|---|---|
| Negation | no, nunca, nadie, nada, ningún | Negates propositions, actions, or existential reference. | Richard Zanuttini (1997); Dale April Koike |
| Conjunction | y, pero, sino | Coordinates clauses or phrases; additive or adversative relations. | Bosque & Demonte (1999); Luis López (2009) |
| Disjunction | o, u | Expresses logical alternatives or choices. | Paul Portner (2009) |
| Affirmation | sí | Marks affirmation or positive response. | Bosque & Demonte (1999) |

### Example Sentences
| Category | Spanish | Translation |
|---|---|---|
| Negation | *No quiero leche.* | “I do not want milk.” |
| Conjunction | *María y Juan juegan.* | “María and Juan are playing.” |
| Disjunction | *¿Quieres té o café?* | “Do you want tea or coffee?” |
| Affirmation | *Sí, quiero más.* | “Yes, I want more.” |

Ambiguous items should be handled carefully during preprocessing. In particular, **sí** means “yes” and functions as an affirmative polarity marker, while **si** means “if” and functions as a conditional marker. Because CHILDES transcripts may omit accents inconsistently, Spanish preprocessing may require normalization or manual checking to distinguish these forms.

### Data source
All data come from **[CHILDES](https://talkbank.org/childes/)** (Child Language Data Exchange System), the child-language component of the [TalkBank](https://talkbank.org/) system, maintained by Brian MacWhinney at Carnegie Mellon and supported by NICHD grant HD082736.

The Spanish pipeline pulls tokens from Spanish CHILDES corpora via the [`childesr`](https://github.com/langcog/childesr) R package, which queries the [CHILDES database backend](https://sla.talkbank.org/TBB/childes).

### Getting Started

#### Prerequisites

* **R** (≥ 4.2)
* A working **C++ toolchain and Stan** (required by `brms`); see the [brms installation guide](https://paul-buerkner.github.io/brms/)
* Required R packages:
  ```r
  install.packages(c("childesr", "tidyverse", "arrow", "brms",
                     "ggeffects", "ggrepel", "gridExtra"))
  ```

#### Installation
1. Clone the main repo
   ```sh
   git clone https://github.com/ybai1110/Logical-Words-in-Child-Language.git
   ```
2. Navigate to the Spanish section
   ```sh
   cd Logical-Words-in-Child-Language/spanish
   ```
3. Open the project in RStudio, or your preferred R environment, with the working directory set to the `spanish/` folder
4. The pipeline will create `spanish_data/` and `spanish_model/` subdirectories on first run

#### Usage
Knit the two R Markdown files in order:

1. **`logicword_extraction_spanish.Rmd`** pulls tokens from Spanish CHILDES corpora via `childesr`, applies age and speaker filtering, tags target function words, and saves a processed token file. The CHILDES download runs on first knit only; subsequent knits load the cached feather file.
2. **`SpanishPlotsAndCurves.Rmd`** computes cumulative relative frequencies per age and speaker, then fits a growth curve model for each word's cumulative frequency in child speech.
