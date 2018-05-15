# Model Objects

PaperRaker links information together using a Object Relationship Model. Below, this page details what each entity will store as part of the object.

## Key

- __[!]__ Required
- __[*]__ Default
- __[--]__ One-to-One
- __[-<]__ One-to-Many
- __[><]__ Many-to-Many

## Core Model

[![Core Schema](https://github.com/Jimmyson/PaperRaker/blob/doc-files/images/Core.svg)](https://github.com/Jimmyson/PaperRaker/blob/doc-files/images/Core.svg)

### Paper

A publicated entity that holds the information of a subject matter.

- Title __[!]__
- Subtitle
- Release Date
- Release Type
- Publication Date
- Publication Type __[!]__
- DOI __[-<]__
- ISSN __[-<]__
- ISBN __[-<]__
- URL __[-<]__
- Abstract
- Contributor __[!] [-<]__
- Publisher __[--]__
- Paper Alias __[-<]__
- Page Count
- Peer Review
- Licence
- Tags

### Author

A person whom has an input into the creation of a unit of work.

- Prefix
- First Name __[!]__
- Middle Name
- Last Name __[!]__
- Suffix
- Author Alias __[-<]__
- ORCID __[-<]__

### Institution

A place whom hosts an entity.

- Name __[!]__
- City
- Country __[!]__
- Institution Alias __[-<]__
- Grid __[-<]__
- ISNI __[-<]__
- Funder __[-<]__
- URL __[-<]__

### Contributor

Links an authoring entity to a unit of work, and describes their contributing work to the publishing of the work

- Author __[!] [--]__
- Affiliation __[-<]__
- Role __[!]__

### Affiliation

- Contributor __[!] [--]__
- Institution __[!] [--]__
- Faculty __[--]__
- Primary

## Extra Entities

These objects are not considered to the the primary portion of the PaperRaker platform, but may complement the dataset.

### Work

An individual piece of work that can be published in multiple papers

- Title __[!]__
- Author __[!] [--]__
- Paper __[!] [-<]__

### Publisher

An entity whom prints and releases the work to the public

- Name __[!]__
- City
- Country
- URL __[-<]__

### Conference

- Name __[!]__
- Venue
- Country __[!]__
- Date Start __[!]__
- Date End
- Contributor __[-<]__
- Paper __[-<]__

### Area

- Name __[!]__
- Type __[--]__
- Area Alias __[-<]__

### Place

- Name __[!]__
- Area __[--]__
- Address
- Coordinates
- Type
- Place Alias __[-<]__

### URL

- URI Address __[!]__

## Types

These classify what format the entity is

### Publication Type

Classifies the work type

- Unknown __[*]__
- Article
- Book
- Chapter
- Paper
- Research
- Dataset
- Dissertation/Thesis
- Posted Content
- Proceddings Article
- Standard
- Component
- Reference Entry
- Report
- Monograph
- Other

### Release Set Type

Combined with Publication Type (May be assigned to Paper-Paper relationship)
Classifies the set type of the collection of works

- Unknown __[*]__
- Book
- Book Set
- Book Series
- Book Part
- Book Section
- Journal
- Journal Issue
- Journal Volume
- Standard Series
- Reference Book
- Report Series
- Proceddings
- Other

### Release Type

The medium of which the content is published on

- Unknown __[*]__
- Print
- Online

### Contributor Type

Types of contributions roles to a unit of work

- Author __[*]__
- Editor
- Chair
- Translator

### Institution Type

- Unknown __[*]__
- Education
- Government
- Medical
- Facility
- Other
- Non-Profit
- Archive

## Funding

### Funder
- DOI
- Name
- Institution __[--]__

### Funded Paper
- Funder __[--]__
- Paper __[--]__
- Fund ID