# Automatic Bibliometric Study

## Author
Dr. Giovanna Dal Rì, Medical Doctor and Biomedical Engineer

## Motivation
The scripts were implemented for an automatic bibliometric study submitted to a scientific journal.

## Description
The extraction code automatically retrieves article data for specific fields and time periods. The extracted data include the authors' country of affiliation, authorship position, journal, year of publication, and the authors' gender.

The statistics code analyses the results to quantify the gender gap that persists in neurosurgery.

## Pipeline
Extraction:
1. Retrieval of PMIDs associated with specific queries and periods via the NCBI API
2. Filtering by Journal Impact Factor (IF)
3. Filtering by article type (comments, editorials, letters, news, errata, retracted publications)
4. Retrieval of basic metadata:
      - Names and surnames of authors
      - Authorships
      - Journal of publication
      - Year of publication
5. Inference of the authors' gender through the gender_guesser library
6. Retrieval of the authors' country of affiliation via the OpenAlex API (using PMIDs)

Statistics:
1. Number and percentage of women as first and last authors
2. Chi-squared goodness-of-fit tests against a 50/50 distribution
3. Yearly trends of women as first and last authors throughout the study period
4. Percentage of women as first and last authors for each country of affiliation
5. Yearly trends of women as first and last authors for each country of affiliation
6. Percentage of women as first and last authors for each journal of publication

### Extraction
The code retrieves all the articles related to a specific query and time period via PubMed (NCBI).
Specific data, such as PMIDs, authors' names and surnames, authorship positions, journal, and year of publication, were then retrieved directly from PubMed via the NCBI API.
The authors' gender was inferred from their first names using the gender_guesser library.
The country of affiliation of the authors was obtained via the OpenAlex API, using the PMIDs of the articles.

Only papers published in journals with IF ≥ 2 were kept, so as to focus on high-impact journals. Moreover, non-peer-reviewed articles, such as comments or letters to the editor, were removed.

Authors affiliated with institutions in China and Taiwan were excluded because romanized Chinese given names are frequently gender-neutral, making name-based gender inference unreliable.

The PRISMA guidelines were followed throughout.

### Statistics
The number and percentage of women among all, first, and last authors were computed. Chi-squared goodness-of-fit tests were then conducted to compare the observed distribution of women and men authors with an expected 50/50 distribution. A p-value < 0.05 was considered statistically significant. Gendered authorship combinations were analysed to determine the distribution of women and men in junior and senior roles.

The percentages of women authors were computed across the study period. In addition, a chi-squared test was performed for each year, comparing the observed proportions of women and men in first and last authorship against an expected 50/50 distribution. 

Yearly trends of women as first and last authors throughout the study period were studied, producing a time plot. The difference in growth between first and last authors was also analysed to produce a Gender Representation Gap (GRG) curve.

The percentage of women as first and last authors was also analysed for each country of affiliation, to identify the countries with the highest percentage of women first and last authors and those with the largest gender gap.
Yearly trends of women as first and last authors were also computed for each country, to analyse the growth of women authors in each country, particularly in the best- and worst-performing ones.

Finally, the percentage of women as first and last authors was studied for each journal of publication.
   
To ensure reliable estimates, a minimum number of articles was required for each journal and country, so that low-output journals and countries would not distort the statistics.

## Results
Results will be made available upon publication of the manuscript.

<!--
The following histogram shows the gendered authorship combinations:

<div align="center">
<img width="475" height="301" alt="Figure2" src="https://github.com/user-attachments/assets/0cd17e0e-5fb9-4d91-94f6-2748879ab1d0" />
</div>

The yearly trend for two of the countries is shown in the following plot:

<div align="center">
<img width="525" height="540" alt="Figure6" src="https://github.com/user-attachments/assets/f6771829-da47-4e08-9c2b-910227dab66a" />
</div>

The percentages of women first and last authors per journal of publication are shown in the following barplot:

<div align="center">
<img width="525" height="575" alt="Figure7" src="https://github.com/user-attachments/assets/31c60871-49ef-4ea4-baa1-8ba8835a4609" />
</div>

For complete results, please refer to the manuscript.
-->

## Limitations
A notable limitation is gender inference based on names, which may introduce classification errors. Moreover, only binary gender categories were considered, as non-binary identities cannot be determined solely from names, introducing a potential bias in gender classification.

Removing China and Taiwan from the study represents another notable limitation, but it was necessary to decrease the risk of misgendering, which would otherwise have been high.

The thresholds applied to countries and journals may limit the visibility of some of them. However, they were implemented to improve the quality of the analysis and to reduce bias due to low output.

Although PubMed remains the most comprehensive biomedical database, reliance on a single source may introduce structural biases in the composition of the dataset. 

## Tech Stack
* Language: Python 3.10+
* Libraries: see requirements.txt
* OpenAlex API Key
* NCBI API Key

## Materials
* `JCRWantedJournals.xlsx`, which lists all the journals with IF ≥ 2, contains proprietary data and cannot be published on GitHub

## License
This project is licensed under the **Apache License 2.0** - see the [LICENSE](LICENSE) file for details.

Under this license, you are free to use, modify, and distribute the code for academic or commercial purposes, provided that original authorship is attributed and modified files retain notices of changes.

## Citation
If you use this code, the extraction pipeline, or the statistical analysis in your research, please cite it as follows:

> Dal Rì, 2026. *Automatic Bibliometric Study* (Version 1.0.0) [Computer software]. GitHub. https://github.com/DrGiovannaDalRi/Automatic-Bibliometric-Study

**BibTeX:**
```bibtex
@software{DalRi2026Bibliometric,
  author = {Dal Rì, Giovanna},
  title = {Automatic Bibliometric Study},
  year = {2026},
  version = {v1.0.0},
  url = {https://github.com/DrGiovannaDalRi/Automatic-Bibliometric-Study}
}
```
