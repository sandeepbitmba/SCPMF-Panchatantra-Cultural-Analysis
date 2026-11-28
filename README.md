# SCPMF: Sanskrit Cultural Perception Mapping Framework

## Project overview

This repository contains the research outputs associated with the study:

**Beyond Translation Accuracy: A Sanskrit Cultural Perception Mapping Framework for Evaluating English Translations of the *Pañcatantra***

The project examines how cultural content is retained, modified, or omitted in English translations of the *Pañcatantra*. It compares four recorded conditions—NMT, LLM-only, Hybrid NMT–LLM, and SCPMF—using six cultural dimensions.

The repository is intended to provide transparent access to the supplied annotation records, summary tables, and research figures.

## Corpus profile

The corpus-characteristics file in the research archive reports:

| Characteristic | Value |
|---|---:|
| Source work | *Pañcatantra* |
| PDF pages represented | 215 |
| Total passages | 2,398 |
| Approximate total words | 53,007 |
| Total characters | 407,071 |
| Mean passage length | 169.75 words |
| Median passage length | 122 words |
| Standard deviation of passage length | 147.74 words |

The comparative annotation records cover **20 passage IDs**. The corpus inventory therefore represents the wider prepared corpus, while the supplied comparative annotations represent a smaller evaluated sample.

## Cultural dimensions

The framework uses the following six dimensions:

| Code | Dimension | Description |
|---|---|---|
| PHI | Philosophical | Concepts concerning existence, self, knowledge, and liberation |
| ETH | Ethical | Moral principles, conduct, duty, and normative behaviour |
| SOC | Social | Family, relationships, roles, hierarchy, and social organisation |
| REL | Religious | Ritual, worship, devotion, and religious practices |
| LEX | Linguistic-cultural | Idioms, metaphors, compounds, and culturally specific expressions |
| HIS | Historical-contextual | Institutions, practices, and material or historical context |

## Recorded experimental conditions

The model-configuration table describes the four conditions as follows:

- **NMT:** `ai4bharat/indictrans2-indic-en-1B`, used for direct Sanskrit-to-English translation.
- **LLM-only:** `Qwen/Qwen2.5-7B-Instruct`, used for direct prompt-based translation.
- **Hybrid NMT–LLM:** IndicTrans2 output refined by Qwen.
- **SCPMF:** An evidence-constrained hybrid pipeline described in the archive as hybrid output plus documented cultural assessment.

**Interpretation note:** SCPMF is recorded as an evidence-constrained assessment condition based on the hybrid output; it should not be interpreted as an independently generated translation architecture unless separate generation records establish that distinction.

## Repository contents

The supplied research-results archive contains the following files:

```text
SCPMF-Panchatantra-Cultural-Analysis/
├── README.md
├── annotations/
│   ├── expert_dimension_scores.csv
│   ├── expert_transformation_annotations.csv
│   └── machine_cultural_suggestions.csv
├── figures/
│   ├── Figure_1_Corpus_Distribution.png
│   ├── Figure_2_Passage_Length.png
│   ├── Figure_3_Cultural_Preservation_Heatmap.png
│   ├── Figure_4_CPPI_Comparison.png
│   ├── Figure_5_Cultural_Transformations.png
│   └── Figure_6_CPS_Dispersion.png
└── tables/
    ├── Table_1_Corpus_Characteristics.csv
    ├── Table_2_Cultural_Taxonomy.csv
    ├── Table_3_Model_Configuration.csv
    ├── Table_4_Comparative_Performance.csv
    ├── Table_5_Cultural_Transformation_Analysis.csv
    └── Table_6_Expert_Validation.csv
```

### Annotation files

- `expert_dimension_scores.csv` contains 480 dimension-level records, with component scores for CR, SF, CX, RP, and DC.
- `expert_transformation_annotations.csv` contains 177 concept-level transformation records.
- `machine_cultural_suggestions.csv` contains machine-generated cultural suggestions. These suggestions should be treated as model outputs, not as expert-validated ground truth.

### Tables

The six CSV tables provide corpus characteristics, the cultural taxonomy, model configuration, comparative performance, transformation-category counts, and the supplied expert-validation status.

### Figures

The six PNG figures visualise corpus distribution, passage length, cultural preservation across dimensions, CPPI comparison, transformation labels, and CPS dispersion.

## Summary of comparative results

The arithmetic means of the six dimension scores in `Table_4_Comparative_Performance.csv` give the following overall CPPI values:

| Recorded condition | CPPI |
|---|---:|
| SCPMF | 71.90 |
| LLM-only | 71.83 |
| NMT | 71.56 |
| Hybrid NMT–LLM | 71.48 |

These values are descriptive summaries of the supplied dimension scores. The small differences should not be interpreted as statistically significant because the supplied archive does not report a completed inferential comparison or effect-size analysis.

## Cultural transformation categories

The transformation analysis uses seven labels:

- Preservation
- Reduction
- Omission
- Substitution
- Distortion
- Addition
- Ambiguous

The counts in `Table_5_Cultural_Transformation_Analysis.csv` are raw annotation counts. They are not exposure-adjusted rates and should be interpreted accordingly.

## Annotation and validation limitations

The two supplied annotation files identify one annotator ID: `EXP_01`. The dimension-score and transformation-annotation records each cover 20 unique passage IDs. The archive does not document independent annotation by multiple annotators.

The supplied `Table_6_Expert_Validation.csv` leaves the following items unreported and marks them as pending expert validation:

- Number of expert annotators beyond the recorded annotator
- Number of passages independently annotated
- Krippendorff's alpha for transformation categories
- Intraclass Correlation Coefficient (ICC) for continuous preservation scores
- Confidence-interval method
- Statistical comparison method
- Effect size

Accordingly, the current annotations should be described as a single-annotator assessment. Inter-rater reliability, independent expert consensus, and statistical significance should not be claimed from the supplied files.

## Reproducibility

The results archive supplied for this README contains CSV annotation files, summary tables, and PNG figures. It does **not** contain the executed analysis notebook, source corpus PDF, or a dependency lockfile. Add these materials separately if they are available and can be redistributed.

For a reproducible release, the repository should ideally include:

1. The executed Jupyter/Colab notebook used to generate the reported tables and figures.
2. A `requirements.txt` file listing the Python package versions.
3. A description of the corpus source, preparation steps, and passage-selection procedure.
4. The exact prompts, model settings, and generation configuration used in the experiments.
5. A clear distinction between the full corpus inventory and the 20-passage comparative annotation sample.

## Data availability and source-text rights

This repository shares the derived research outputs included in the supplied results archive. The original *Pañcatantra* source PDF is not included in that archive. Before uploading the source text or any third-party material, verify its copyright and redistribution terms. Do not assume that the source PDF can be redistributed solely because the underlying literary work is old.

## Citation

If you use this repository, please cite the associated research paper when its publication details become available:

> Bhattacharjee, S. (Year). *Beyond Translation Accuracy: A Sanskrit Cultural Perception Mapping Framework for Evaluating English Translations of the Pañcatantra*. Publication details to be added.

## Contact

For questions about the research materials, please use the contact details listed in the associated research paper or the repository owner's GitHub profile.

## License

A repository license has not been specified in the supplied archive. Add a license only after confirming that you have the right to license all materials included in the repository. Third-party source texts and model outputs may be subject to separate terms.
