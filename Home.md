# BibTeX generator

A simple, opinionated Typescript API for BibTeX Databases.

## TL;DR

```Typescript
const database = new BibTeXDatabase();
const article = new BibTeXEntry(BibTeXType.Article, {
    key: 'key0',
    author: 'My Author',
    title: 'My title',
    year: '2025',
    journal: 'Journal of Studies',
});
database.add(article);
console.log(database.toString());
```

**Output:**

```^^TeX
@article{key0,
  author = {My Author},
  journal = {Journal of Studies},
  title = {My title},
  year = {2025}
}

```

## What it does

The API helps you use the obligatory and optional fields for each bibliographic type.

### What is a BibTeX database?

It is a plain-text file (extension `.bib`) that contains entries like:

```^^TeX
@article{smith,
  author = {Smith, Kim},
  journal = {Journal of Studies},
  title = {The solitude of F-Sharp},
  year = {2025}
}
```

### What is an entry?

An entry is a bibliographic item.

The aim of an entry is to form a basis for a valid citation independent of citation style.

### Assumptions

- Output is UTF-8 (**NOT** ASCII)
- String processing (escaping, formatting) is done before adding data
- All output is a string
    - dates can be `2025`, `ca. 1910`
    - `number`, `volume` may be roman numerals
    - Month is an item from the provided month enum `jan`, `feb`, etc

## Supported types

- article
- book
- booklet
- inbook
- incollection
- inproceedings
- manual
- mastersthesis
- misc
- phdthesis
- proceedings
- techreport
- unpublished

Since `conference` is the same as `inproceedings`, this has been omitted.

### Fields

| **Type**           | **Obligatory Fields**                                          | **Optional Fields**                                                                                                              |
|--------------------|----------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| **@article**       | `author`, `journal`, `title`, `year`                           | `annote`, `doi`, `issn`, `month`, `note`, `number`, `pages`, `url`, `volume`                                                     |
| **@book**          | `author`, `publisher`, `title`, `year`                         | `address`, `annote`, `doi`, `edition`, `month`, `note`, `series`, `url`, `volume`                                                |
| **@booklet**       | `author`, `howpublished`, `title`, `year`                      | `address`, `annote`, `doi`, `editor`, `month`, `note`, `number`, `organization`, `series`, `url`, `volume`                       |
| **@inbook**        | `author`, `booktitle`, `chapter`, `publisher`, `title`, `year` | `address`, `annote`, `doi`, `edition`, `editor`, `month`, `note`, `number`, `pages`, `series`, `url`, `volume`                   |
| **@incollection**  | `author`, `booktitle`, `publisher`, `title`, `year`            | `address`, `annote`, `chapter`, `doi`, `editor`, `month`, `note`, `number`, `pages`, `series`, `url`, `volume`                   |
| **@inproceedings** | `author`, `booktitle`, `title`, `year`                         | `address`, `annote`, `doi`, `editor`, `month`, `note`, `number`, `organization`, `pages`, `publisher`, `series`, `url`, `volume` |
| **@manual**        | `title`, `year`                                                | `address`, `annote`, `author`, `doi`, `edition`, `month`, `note`, `organization`, `url`                                          |
| **@mastersthesis** | `author`, `school`, `title`, `year`                            | `address`, `annote`, `doi`, `month`, `note`, `type`, `url`                                                                       |
| **@misc**          |                                                                | `author`, `annote`,  `howpublished`, `note`, `title`, `url`, `year`                                                              |
| **@phdthesis**     | `author`, `school`, `title`, `year`                            | `address`, `annote`, `doi`, `month`, `note`, `type`, `url`                                                                       |
| **@proceedings**   | `title`, `year`                                                | `address`, `annote`, `doi`, `editor`, `month`, `note`, `number`, `publisher`, `series`, `url`, `volume`                          |
| **@techreport**    | `author`, `institution`, `title`, `year`                       | `address`, `annote`, `doi`, `month`, `note`, `number`, `type`, `url`                                                             |
| **@unpublished**   | `author`, `note`, `title`                                      | `annote`, `month`, `url`, `year`                                                                                                 |

**Note:** we include the non-standard `url` as an optional field on every type, this may be ignored by tools or styles;
some types may require that a URL for an entry is expressed in e.g. `note` or `howpublisbed`.

## How to use it

- Create a database
- Add entries to the database
    - Choose a type
    - Add the obligatory fields
    - Add the optional fields

**Example:**

```^^typescript
    const database = new BibTeXDatabase();
    const entry = new BibTeXEntry(BibTeXType.Article, {
      key: 'smith2025',
      author: 'Smith, Kim',
      title: 'The source of the C-Root',
      year: '2025',
      journal: 'Journal of studies',
      volume: '10',
      number: '2',
      issn: '1234-123X',
      month: 'jan',
      url: 'https://example.org/journal/1234-123X/2025/10/2/smith',
      note: 'Not a real thing, just an example',
      doi: '10.NNNN/1234123X.10.2.smith.2025',
      pages: '11-55',
    });
    database.add(entry);
    console.log(database.toString())
```

**Output:**

```
@article{smith2025,
  author = {Smith, Kim},
  doi = {10.NNNN/1234123X.10.2.smith.2025},
  issn = {1234-123X},
  journal = {Journal of studies},
  month = {jan},
  note = {Not a real thing, just an example},
  number = {2},
  pages = {11-55},
  title = {The source of the C-Root},
  url = {https://example.org/journal/1234-123X/2025/10/2/smith},
  volume = {10},
  year = {2025}
}

```

**Note:** fields are ordered alphabetically.

### How to represent

#### Bachelors theses, Licenciate theses, etc

Typically, just add information in a "type" field.

```
@mastersthesis{smith2025,
  author = {Smith, Kim},
  title = {My bachelors thesis is strangely a @mastersthesis},
  year = {2025},
  school = {"School of studies"},
  type = {Bachelors thesis}
}
```
