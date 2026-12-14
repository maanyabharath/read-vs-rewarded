# \# Who Gets Read, Who Gets Rewarded?

# \### Women Authors on the \*New York Times\* Fiction Bestseller List and in Major US Literary Prizes, 1980–2020

# 

# \*\*Maanya Cola Bharath\*\* · DATA 512: Human-Centered Data Science · University of Washington · December 2026

# 

# \---

# 

# \## Abstract

# Books by women often sell in large numbers, yet popular fiction by women is frequently described as "commercial" rather than "literary." This study tests whether commercial and critical recognition treat women differently. I linked 41 years of \*New York Times\* hardcover fiction bestseller lists (1980–2020; 21,290 weekly top-10 slots, 843 authors) to winners of three major US fiction prizes (the Pulitzer Prize, the National Book Award, and the PEN/Faulkner Award; 129 wins). Authors were linked by Wikidata ID and verified by hand, and gender was taken from documented sources rather than inferred from names.

# 

# Women's share of top-10 slots rose from 26% to 44% (+5.9 percentage points per decade, p < .001). Their share of prize wins rose from 27% to 47%, a trend that is not statistically significant given about 30 wins per decade. Among authors with comparable commercial success, women and men won prizes at similar rates (odds ratio 0.80, 95% CI 0.42–1.51), and commercial success did not predict winning. Genre explains the pattern better than gender: all 11 prizewinners among the 150 most successful authors wrote literary fiction, and within literary fiction women and men won at similar rates. The clearest gender gap is commercial: women are 45% of bestselling authors but 37% of the most successful quarter. The results suggest that the boundary between "popular" and "serious" fiction is drawn largely by genre, and that genre labels deserve scrutiny as decisions with consequences for authors.

# 

# \## Research questions

# 1\. \*\*RQ1:\*\* How has women's share of NYT hardcover fiction top-10 slots changed from 1980 to 2020?

# 2\. \*\*RQ2:\*\* How has women's share of prize wins (Pulitzer, National Book Award, PEN/Faulkner, fiction) changed?

# 3\. \*\*RQ3:\*\* Among authors with comparable commercial success, are women less likely than men to have won a prize?

# 4\. \*\*RQ4:\*\* Among the most successful authors, how much of the pattern is explained by genre?

# 

# \## Key findings

# | RQ | Finding |

# |---|---|

# | RQ1 | Women's share of top-10 slots rose from 26% (1980s) to 44% (2010s): +5.9 pp per decade, 95% CI 4.3–7.5, p < .001 |

# | RQ2 | Women's share of prize wins rose from 27% (10/37) to 47% (15/32): odds ratio 1.30 per decade, p = .09 |

# | RQ3 | At equal commercial success, there is no significant gender gap in winning (OR 0.80, 95% CI 0.42–1.51). Sales do not predict prizes (p = .67) |

# | RQ3 | Women are 45% of bestselling authors but 37% of the most successful quarter |

# | RQ4 | All 11 prizewinners among the top 150 authors wrote literary fiction. Within literary fiction, women won 4/9 and men 7/12 (p = .67) |

# 

# \---

# 

# \## Data sources

# 

# | Dataset | Provider | Files used | License |

# |---|---|---|---|

# | \*\*New York Times Hardcover Fiction Bestsellers (1931–2020)\*\*: weekly lists and unique titles | Pruett, J. (2022). \[Post45 Data Collective](https://data.post45.org/posts/nyt\_hardcover\_fiction\_bestsellers/). DOI: \[10.18737/CNJV1733p4520220211](https://doi.org/10.18737/CNJV1733p4520220211) | `nyt\_hardcover\_fiction\_bestsellers-lists.csv`, `nyt\_hardcover\_fiction\_bestsellers-titles.csv` | \[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

# | \*\*The Index of Major Literary Prizes in the US\*\*: winners and judges | Grossman, C., Spahr, J., \& Young, S. (2022). \[Post45 Data Collective](https://data.post45.org/posts/the-index-of-major-literary-prizes-in-the-us/). DOI: \[10.18737/CNJV1733p4520221212](https://doi.org/10.18737/CNJV1733p4520221212) | `major\_literary\_prizes-winners\_judges.csv` | \[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

# | \*\*Wikidata\*\*: author gender (P21) and genre (P136) | \[Wikidata](https://www.wikidata.org), accessed through the \[Wikidata API](https://www.wikidata.org/w/api.php) | Cached in `data/clean/wikidata\_\*.csv` | \[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |

# 

# \*\*How the raw data was obtained:\*\* both Post45 datasets were downloaded on December 3, 2026 from their dataset pages using \*\*"Download Full Data (including hidden columns)"\*\*. The hidden columns include the `author\_wikidata` IDs used to link the two datasets. Post45 also publishes the data on \[GitHub](https://github.com/ecds/post45-datasets).

# 

# \*\*Relevant documentation and terms:\*\*

# \- Post45 Data Collective: https://data.post45.org

# \- Creative Commons Attribution 4.0 license deed: https://creativecommons.org/licenses/by/4.0/

# \- Creative Commons CC0 1.0 deed: https://creativecommons.org/publicdomain/zero/1.0/

# \- Wikidata licensing: https://www.wikidata.org/wiki/Wikidata:Licensing

# \- Wikidata data access and API documentation: https://www.wikidata.org/wiki/Wikidata:Data\_access · https://www.mediawiki.org/wiki/API:Main\_page

# \- Wikimedia Terms of Use: https://foundation.wikimedia.org/wiki/Policy:Terms\_of\_Use

# \- Wikimedia User-Agent policy (followed for API requests): https://meta.wikimedia.org/wiki/User-Agent\_policy

# 

# \*\*Attribution:\*\* this repository redistributes the Post45 data under CC BY 4.0, with credit to the original authors above. No changes were made to the files in `data/raw/`. All derived files are in `data/clean/` and `results/`.

# 

# \---

# 

# \## How to reproduce

# 

# \*\*Requirements:\*\* Python 3 (tested with Anaconda) and these packages:

# ```bash

# pip install pandas numpy matplotlib scipy statsmodels requests jupyter

# ```

# 

# \*\*Steps:\*\*

# 1\. Clone this repository.

# 2\. Start Jupyter from the repository root: `jupyter notebook`

# 3\. Run \*\*`notebooks/01\_data\_cleaning.ipynb`\*\* (Kernel → Restart \& Run All).

# &#x20;  - Input: `data/raw/`

# &#x20;  - Output: `data/clean/`

# 4\. Run \*\*`notebooks/02\_report.ipynb`\*\* (Kernel → Restart \& Run All).

# &#x20;  - Input: `data/clean/`

# &#x20;  - Output: `results/` and `figures/`

# 

# \*\*Wikidata caching:\*\* gender and genre lookups query the Wikidata API. Results are cached in `data/clean/wikidata\_by\_qid.csv`, `wikidata\_by\_name.csv`, and `wikidata\_genres\_top150.csv`, so re-running the notebooks reproduces the reported results without network access. Delete these files to re-query; Wikidata may have changed since December 2026.

# 

# PDF versions of both notebooks, with all outputs, are included in case the code cannot be run.

# 

# \---

# 

# \## Repository contents

# 

# ```

# read-vs-rewarded/

# ├── README.md

# ├── LICENSE                          MIT license (code)

# ├── notebooks/

# │   ├── 01\_data\_cleaning.ipynb       Helper: cleaning, linking, gender coding

# │   ├── 01\_data\_cleaning.pdf

# │   ├── 02\_report.ipynb              Main report: full write-up + analysis

# │   └── 02\_report.pdf

# ├── data/

# │   ├── raw/                         Original Post45 downloads (unchanged)

# │   └── clean/                       Outputs of the cleaning notebook

# ├── results/                         Analysis tables

# └── figures/                         Figures 1–5

# ```

# 

# \*\*`data/clean/`: produced by `01\_data\_cleaning.ipynb`\*\*

# | File | Contents |

# |---|---|

# | `authors.csv` | \*\*Main analysis table:\*\* one row per bestselling author (843), with success measures, prize outcome, and gender |

# | `bestseller\_author\_slots.csv` | One row per author per weekly top-10 slot (co-authored books split) |

# | `bestsellers\_top10\_1980\_2020.csv` | One row per weekly top-10 slot |

# | `prize\_winners\_1980\_2020.csv` | Winners of the three prizes, 1980–2020, with links to bestselling authors |

# | `match\_review.csv` | All 43 author ↔ prizewinner matches, with bestselling and winning titles (hand-verified) |

# | `author\_gender.csv` | Final gender and its source for each author |

# | `manual\_gender.csv` | Hand-coded genders, with sources |

# | `spot\_check\_name\_search.csv` | 30-author accuracy check of the Wikidata name search (30/30 correct) |

# | `wikidata\_by\_qid.csv`, `wikidata\_by\_name.csv`, `wikidata\_genres\_top150.csv` | Cached Wikidata results |

# 

# \*\*`results/`: produced by `02\_report.ipynb`\*\*

# | File | Contents |

# |---|---|

# | `slot\_gender.csv`, `author\_analysis.csv` | Analysis tables |

# | `rq1\_annual.csv` | Women's share of top-10 slots by year (RQ1) |

# | `rq2\_decade.csv`, `bestseller\_vs\_prize.csv` | Prize share by decade, with Wilson CIs, and the side-by-side comparison (RQ2) |

# | `rq3\_rates.csv`, `rq3\_logit.csv`, `women\_share\_by\_success\_quartile.csv` | Win rates by success quartile, logistic regression results, and women's share by quartile (RQ3) |

# | `genre\_coded\_top150.csv`, `rq4\_genre\_by\_gender.csv`, `rq4\_genre\_mix.csv` | Genre coding and genre × gender × prize tables (RQ4) |

# 

# \*\*`figures/`\*\*

# | File | Figure |

# |---|---|

# | `fig1\_bestseller\_share.png` | Women's share of top-10 slots, 1980–2020 |

# | `fig2\_bestseller\_vs\_prize.png` | Bestseller vs. prize share by decade, with 95% CIs |

# | `fig3\_win\_rate\_by\_quartile.png` | Prize win rate by gender and commercial success |

# | `fig4\_women\_by\_success\_quartile.png` | Women's share of authors by commercial success |

# | `fig5\_genre\_by\_gender.png` | Women's share of top-150 authors by genre, with prizewinners |

# 

# \---

# 

# \## Ethical considerations

# \- \*\*Gender data:\*\* gender was taken from documented sources (the prize dataset's hand coding, Wikidata, and pronouns in author biographies), never inferred from names. A non-binary category was included; none of these authors were recorded as non-binary in the sources for 1980–2020. Gender labels describe broad patterns and are not definitive statements about any individual's identity.

# \- \*\*Pen names\*\* are credited to the real author for consistent counting. This overrides an identity some authors chose deliberately (e.g. Robert Galbraith / J.K. Rowling).

# \- \*\*Data provenance:\*\* the NYT list's methods are not public, and the list reflects chain-bookstore buyers rather than all readers. Findings describe this list and these three prizes only.

# \- \*\*Genre\*\* was coded by a single researcher, from bestselling titles and Wikidata genre labels.

# \- All data concerns published authors and public prize records.

# 

# \## License

# \- \*\*Code\*\* (notebooks): \[MIT License](LICENSE).

# \- \*\*Data:\*\* the Post45 datasets and files derived from them are under \[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), with attribution to the original authors. Wikidata-derived content is under \[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

# 

# \## Acknowledgements

# Thanks to the Post45 Data Collective and the dataset authors (Jordan Pruett; Claire Grossman, Juliana Spahr, and Stephanie Young), the Wikidata community, and the DATA 512 instructor Dr. Sayamindu Dasgupta and TAs Andrew Neang and Vishnupriya Napa Ravikumar for their guidance and feedback.

