# Relationships

Outside of the immediate Database Cardiality, entities can have optional relationships that can provide additional detail between the entities.

Below is documentation planned for the relationships between the entities.

[![Relationships Schema](https://github.com/Jimmyson/PaperRaker/blob/doc-files/images/Relationship.svg)](https://github.com/Jimmyson/PaperRaker/blob/doc-files/images/Relationship.svg)

## Relationship Table

|           |Work   |Author     |Instituton |Publisher  |Area   |Place  |Paper  |URL    |
|-          |:-:    |:-:        |:-:        |:-:        |:-:    |:-:    |:-:    |:-:    |
|Work       |[Yes](#work-work)|
|Author     |[Yes](#author-work)|[Yes](#author-author)|[Yes](#author-institution)
|Institution|[Yes](#institution-work)||[Yes](#institution-institution)|||
|Publisher  ||||[Yes](#publisher-publisher)|
|Area       |||||[Yes](#area-area)|
|Place      |
|Paper      |||||||[Yes](#paper-paper)|
|URL        |       |[Yes](#url-author)|[Yes](#url-insitiution)|[Yes](#url-publisher)|[Yes](#url-area)|[Yes](#url-place)|||

## Relationship Types

### Work

#### Work - Work

- Derived from
- Rework

### Author

#### Author - Author

- Personal Relationship
  - Sibling
  - Mentor/Mentee
  - Partner

#### Author - Work

- Role A
- Role B
- Role C

#### Author - Institution

- Member
- Honarary
- Head of Institution

### Institution

#### Insitution - Work

- Funded
- Owner

#### Institution - Institution

- Structure
  - School of
  - Faculty of
  - Campus of
  - Division of

### Publisher

#### Publisher - Publisher

- Subsiduary
- Division

### Area

#### Area - Area

- Part of

### Paper

#### Paper - Paper

- Part of Set
- Reprint
- Redaction

### URL

#### URL - Area

- Wikidata
- Wikipedia
- Geonames

#### URL - Place

- Homepage

#### URL - Author

- Homepage
- Blog
- ORCID

#### URL - Institution

- Homepage
- Grid

#### URL - Publisher

- Homepage

#### URL - Paper

- DOI
- Release
- Publisher Record