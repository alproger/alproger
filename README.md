# Yakhyokhon Kodirov

**Software Engineer | Independent AI Research | Prospective MSc Student**

Fergana, Uzbekistan · [Portfolio](https://alproger.uz/) · [ORCID](https://orcid.org/0009-0003-5930-8827) · [Email](mailto:developerkadirov@gmail.com)

I am a computer engineering graduate and software engineer at the Presidential School in Fergana. I build Python web applications and investigate how AI and retrieval systems can provide reliable answers in low-resource languages.

## Research focus

- Low-resource NLP and cross-script retrieval for Uzbek.
- Temporal information retrieval and evidence-grounded question answering.
- Reliability, reproducibility and abstention when evidence is insufficient.

### [ScriptTime-UZ](https://github.com/alproger/ScriptTime-UZ) — current independent research

**Research question:** Can a retrieval system identify evidence that was valid at the requested date, even when the query and source use different Uzbek writing systems?

- Implemented lexical baselines (BM25 and character trigrams), script normalization and separate publication/validity constraints.
- Evaluated 24 author-prepared question templates with 72 related orthographic variants.
- In the development challenge, normalized BM25 with temporal filtering reduced date-ineligible top results from 18/72 to 0/72, but still retrieved unsupported passages in 21/21 cases requiring abstention. This motivates further work on evidence sufficiency.
- Early-stage research prototype, not a trained language model or independently validated benchmark.

[Reproduce the experiments](https://github.com/alproger/ScriptTime-UZ#quick-start) · [Experiment design](https://github.com/alproger/ScriptTime-UZ/blob/main/docs/EXPERIMENT_DESIGN_FACTORS.md) · [Data card](https://github.com/alproger/ScriptTime-UZ/blob/main/docs/CHALLENGE_SUITE_DATA_CARD.md)

## Selected engineering projects

| Project | What I built / what to explore |
| --- | --- |
| [ToolBase.uz](https://toolbase.uz/) · [Source](https://github.com/alproger/toolbaseuz) | Browser-based document, image and text utilities. The earlier public frontend includes [Uzbek transliteration rules](https://github.com/alproger/toolbaseuz/blob/main/tools/lotin-krill/js/translit.js) handling apostrophe variants, digraphs and case. |
| [IELTS Writing Checker](https://github.com/alproger/writing_checker_API) | FastAPI / OpenAI-based essay practice feedback, with request validation and [API tests](https://github.com/alproger/writing_checker_API/blob/main/tests/test_app.py). Estimates are not official IELTS scores. |
| [Open Dataset API](https://github.com/alproger/open_dataset_API_Platform) | Searchable country dataset REST API using FastAPI, SQLAlchemy, filtering, pagination, protected writes and [tests](https://github.com/alproger/open_dataset_API_Platform/blob/main/tests/test_api.py). |
| [FerganaPS.uz](https://ferganaps.uz/) | Bilingual school website project for the Presidential School in Fergana, covering admissions, academic information, news and results (currently in public test mode). |
| [WebUstoz.uz](https://webustoz.uz/) | Django and PostgreSQL classroom platform for assigning work and collecting submissions. |
| [GameBase.uz](https://gamebase.uz/) | Multilingual HTML5 game catalog, using Python and Jinja templates to generate localized pages from structured data. |

## Education and experience

- **BSc, Computer Engineering**, Tashkent University of Information Technologies, Fergana Branch (2018–2022).
- **Software Engineer**, Presidential School in Fergana; web applications, school workflows and programming instruction.
- **Technical skills:** Python · Django · FastAPI · SQLAlchemy · PostgreSQL · JavaScript · Docker · Linux · Git

I am interested in graduate research and collaboration on reliable NLP, retrieval and AI systems. [Contact me](mailto:developerkadirov@gmail.com).
