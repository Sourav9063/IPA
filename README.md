# Bengali IPA Transcription: Data and Pipeline

This repository has the data-building code and the datasets for **Bengali text to IPA (International Phonetic Alphabet) transcription**. It covers standard Bengali and several regional dialects of Bangladesh.

It is part of the work behind the paper:

> Fatema, K., Haider, F. D., Turpa, N. F., Azmal, T., **Ahmed, S.**, et al. (2024). *IPA Transcription of Bengali Texts.* arXiv:2403.20084
> [arXiv](https://arxiv.org/abs/2403.20084) • [DOI](https://doi.org/10.48550/arXiv.2403.20084) • [ResearchGate](https://www.researchgate.net/publication/379893623_IPA_Transcription_of_Bengali_Texts)

## What is inside

| Folder | Content |
|---|---|
| `EBanglaLibrary/` | Bengali sentences collected and cleaned from an online Bengali literature library (scraping metadata, sentences with and without punctuation) |
| `IPA/` | Word-level Bengali → IPA lexicon (`unique_words.csv`, **66K+ words**), token-level mapping (`bangla_to_ipa_unique_clean2.csv`, **57K+ tokens**), sentence files transcribed in batches |
| `IPA_PARSER/` | Parser and the **validated training set** (`trainIPAdb_validated_with_words.csv`, **22K sentences**: text, generated IPA, human-validated IPA) |
| `IPA_REPLACE/`, `IPA_REPLACE_50K/` | Word-replacement pipeline that applies the validated lexicon to the large (100K+ sentence) corpus, plus validation batches |
| `IPA_region/` | **Regional dialect IPA data**: Chittagong, Kishoreganj, Narail, Narsingdi, Rangpur, Tangail, Habiganj and Barishal. Word lists (12K+ aligned regional words in `All/all_words_with_ipa.csv`) and sentence sets, final versions in `IPA_region/FINAL/` |
| `CombineCSV/` | Notebook that merges the batch outputs into one dataset |
| `plots/` | Figures used for analysis |
| `*.sql` | PostgreSQL backups of the annotation database |

## Data format

Sentence level (`IPA_PARSER/trainIPAdb_validated_with_words.csv`):

| text | ipa | validated_ipa |
|---|---|---|
| এরপরও তারা বকেয়া পরিশোধ করেনি। | eɾpɔɾo t̪ɐɾɐ bɔkeʲɐ poɾiʃod̪ʱ kɔɾeni। | eɾpɔɾo t̪ɐɾɐ bɔkeʲɐ poɾɪʃod̪ʱ kɔɾenɪ। |

Word level (`IPA/unique_words.csv`):

| word | ipa |
|---|---|
| যদিও | ɟod̪i͡o̯ |
| ব্যাপারে | bæpare |

## Pipeline

1. **Collect**: scrape and clean Bengali sentences (literature and news text).
2. **Lexicon**: extract unique words and generate their IPA.
3. **Validate**: check the IPA by hand and store it in PostgreSQL.
4. **Replace**: apply the validated word-level IPA to every sentence in the corpus.
5. **Regional**: collect dialect words and sentences from 8 districts and transcribe them in IPA.
6. **Combine**: merge the batches into the final train and test files.

## My contribution

Sourav Ahmed: corpus construction and cleaning, IPA validation workflow and database, the batch transcription and replacement pipeline, regional dialect data processing, model training, and benchmark evaluation.

## Citation

```bibtex
@article{fatema2024ipa,
  title   = {IPA Transcription of Bengali Texts},
  author  = {Fatema, Kanij and Haider, Fazle Dawood and Turpa, Nirzona Ferdousi and Azmal, Tanveer and Ahmed, Sourav and others},
  journal = {arXiv preprint arXiv:2403.20084},
  year    = {2024}
}
```

## Contact

Sourav Ahmed • [Portfolio](https://sourav9063.github.io/) • [LinkedIn](https://www.linkedin.com/in/sourav-ahmed/) • [GitHub](https://github.com/Sourav9063)
