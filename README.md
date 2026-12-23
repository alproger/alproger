# Yakhyokhon Kodirov

**Software engineer · Fergana, Uzbekistan**  
[Portfolio](https://alproger.uz/) · [ORCID](https://orcid.org/0009-0003-5930-8827) · [Email](mailto:developerkadirov@gmail.com) · [Telegram](https://t.me/kodirovdev)

I build Python web applications and teach programming at the Presidential School in Fergana. My independent research focuses on how search systems handle Uzbek text across writing systems and retrieve the right version of a document for a given date.

## [ScriptTime-UZ](https://github.com/alproger/ScriptTime-UZ) · Information retrieval

A document can be published before it takes effect. If someone asks which rule applied on a particular day, can a search system find the right version even when the query and document use different scripts?

I compare BM25 and character trigrams across Uzbek Latin and Cyrillic text, with separate checks for publication and validity dates. In the [development experiments](https://github.com/alproger/ScriptTime-UZ/blob/main/results/ADVERSARIAL_DEVELOPMENT_REPORT_2026-10-29.md), date filtering prevented wrong-date top results, but the system still returned passages when the collection lacked sufficient evidence. My next question is when a retriever should abstain.

The prototype uses 24 author-written question templates with 72 related variants in its challenge set. Independent review is pending.

[Run the experiment](https://github.com/alproger/ScriptTime-UZ#quick-start) · [Experiment design](https://github.com/alproger/ScriptTime-UZ/blob/main/docs/EXPERIMENT_DESIGN_FACTORS.md) · [Data card](https://github.com/alproger/ScriptTime-UZ/blob/main/docs/CHALLENGE_SUITE_DATA_CARD.md)

## Web products

- **[ToolBase.uz](https://toolbase.uz/)** — Document, image and text tools. The [public frontend](https://github.com/alproger/toolbaseuz) includes an [Uzbek transliterator](https://github.com/alproger/toolbaseuz/blob/main/tools/lotin-krill/js/translit.js) that handles apostrophe variants, digraphs and case.
- **[WebUstoz.uz](https://webustoz.uz/)** — A Django and PostgreSQL classroom platform for assigning work and collecting submissions.
- **[GameBase.uz](https://gamebase.uz/)** — A multilingual HTML5 game catalog. I use Python and Jinja templates to generate localized pages from structured game data.

## Public Python projects

| Project | What to explore |
| --- | --- |
| [IELTS Writing Checker](https://github.com/alproger/writing_checker_API) | A FastAPI application that gives practice feedback on Task 2 essays. [Request validation](https://github.com/alproger/writing_checker_API/blob/main/app/main.py) · [Tests](https://github.com/alproger/writing_checker_API/blob/main/tests/test_app.py) |
| [Open Dataset API](https://github.com/alproger/open_dataset_API_Platform) | A searchable country dataset with filtering, pagination and protected writes. [API examples](https://github.com/alproger/open_dataset_API_Platform/blob/main/docs/API_EXAMPLES.md) · [Tests](https://github.com/alproger/open_dataset_API_Platform/blob/main/tests/test_api.py) |

## Background

I hold a bachelor’s degree in Computer Engineering from the Fergana Branch of Tashkent University of Information Technologies. My engineering work spans Python, Django, FastAPI, SQLAlchemy, PostgreSQL, JavaScript, Docker and Linux.

I welcome [research collaboration](mailto:developerkadirov@gmail.com) on low-resource NLP, temporal retrieval and reliable evaluation.
