# Decision Support for AI-Based Screening in Public Sector Recruitment

A web application and accompanying process model developed as part of a bachelor's thesis in informatics at Dalarna University during spring 2026. The study was carried out in collaboration with the Recruitment Unit at the Service Administration of Eskilstuna Municipality.

## Overview

This project presents a decision support tool for evaluating AI-based screening tools before potential procurement or implementation in public sector recruitment.

The tool was developed within the framework of Design Science Research and consists of two interrelated components:

1. **A web application** for structured assessment, weighting, comparison, and documentation of AI-based screening tools.
2. **A process model** with a go/no-go gate that helps the organisation determine whether AI-based screening is appropriate in a specific recruitment situation before any tool is compared.

Together, these components provide a structured way for public sector organisations to evaluate, compare, and document AI-based screening tools before a potential procurement decision.

## What this project is

This project is a decision support prototype. It helps users structure the assessment of AI-based screening tools based on eight criteria:

* Predictive validity
* Reliability
* Bias risk
* Transparency
* Human oversight
* Documentation
* Integration
* Data storage and vendor stability

The purpose is to support reflection, comparison, and documentation when public organisations consider whether AI-based screening tools are suitable for use in the initial selection phase of recruitment.

## What this project is not

This project is **not** an AI system.

It does not:

* assess candidates
* process CVs or cover letters
* use machine learning
* use language models
* rank real applicants
* make recruitment decisions

It is also not a competing recruitment system. The tool is intended to complement existing market solutions by supporting the decision-making phase before procurement or implementation.

## Research background

AI-based screening tools are increasingly used to analyse, rank, and filter candidates in recruitment. However, such tools can involve risks related to bias, lack of transparency, limited human control, and automation bias.

For public sector employers, these risks are especially important because recruitment-related decisions must be fair, transparent, documented, and possible to review afterwards. Public organisations also need to consider legal and organisational requirements before introducing AI-based tools into recruitment processes.

The study addresses a specific gap: public organisations may have access to AI-based screening tools on the market, but they often lack a structured way to evaluate whether such tools are suitable, legally defensible, and practically useful before procurement.

## Functional components

The web application consists of four main parts:

| Component       | Function                                                                                                      |
| --------------- | ------------------------------------------------------------------------------------------------------------- |
| Criteria matrix | Collects the eight assessment areas and connects them to concrete questions directed at vendor documentation. |
| Weighting       | Allows the user to define how important each criterion is in the specific assessment situation.               |
| Comparison      | Compares alternatives using the same criteria structure, weighted scores, and risk explanations.              |
| Decision log    | Compiles the full assessment into a structured record for later review and documentation.                     |

## Process model

The accompanying process model supports the organisation before the web application is used. It helps determine whether AI-based screening is suitable in a specific recruitment context.

The model includes six steps and a go/no-go gate. It focuses on:

* recruitment need
* application volume
* must-have requirements
* preferred requirements
* human oversight
* documentation needs

The process model can also lead to a documented decision not to use AI-based screening.

## Repository contents

```text
webapplication.html
processmodel_base.svg
processmodel_healthcare.svg
processmodel_education.svg
README.md
```

### File descriptions

`webapplication.html`
Main file for the standalone web application. It can be opened directly in a browser.

`processmodel_base.svg`
The general six-step process model.

`processmodel_healthcare.svg`
The process model adapted to healthcare and social care recruitment.

`processmodel_education.svg`
The process model adapted to education recruitment.

`README.md`
Project description and usage instructions.

## How to use the application

No installation is required.

1. Download or clone this repository.
2. Open `webapplication.html` in a modern web browser.
3. Review the criteria matrix.
4. Adjust criterion weights.
5. Compare the alternatives.
6. Review the decision log.

All data shown in the application is mock data. The examples are fictional and are used only to demonstrate how the decision support tool works. No real candidate data is processed.

## Technology

The web application is built as a standalone file using:

* HTML
* CSS
* JavaScript

No frameworks, external libraries, backend services, or build tools are required.

This was a deliberate design choice to make the prototype easy to inspect, run locally, and adapt.

## Thesis

This project is part of a bachelor's thesis in informatics at Dalarna University, spring 2026.

**Title:** Decision Support for AI-Based Screening in Public Sector Recruitment
**Subtitle:** A Study of Eskilstuna Municipality’s Initial Selection Process

**Commissioning organisation:** Eskilstuna Municipality, Service Administration, Recruitment Unit

## Authors

* Kawsar Abdullahi
* Ubah Abdullahi
* Ilhan Ahmed Nur
* Rayan Noor Ahmed

## License

This project was developed for educational purposes as part of a bachelor's thesis.

Reuse is welcome for research and teaching purposes with clear attribution to the source. For commercial use, please contact the author group.
