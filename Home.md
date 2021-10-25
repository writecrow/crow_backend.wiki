## Welcome to the Corpus Developer Do It Yourself (DIY) Toolkit!

### Who is this for?
This guide is designed to be a starting point or model for researchers planning to develop their own web-based corpus. It documents the software design, and deployment process for, Crow, the corpus & repository of writing, which is located at https://crow.corporaproject.org. 

The software discussed here is not a plug-and-play end product. Making it work with your corpus data requires significant reconfiguration, and assumes access to substantial knowledge of both web development in general and Drupal and Angular development in specific.

### First step
Read the [executive summary](https://github.com/writecrow/crow_backend/files/7412826/crow-interface.pdf) (PDF) to determine if this approach fits your corpus goals.

## Contents

### The "backend": Data storage & retrieval via the  application programming interface (API)
[![Drupal 9 site](https://img.shields.io/badge/drupal-9-blue.svg)](https://drupal.org) [![PHP](https://img.shields.io/badge/PHP-%5E7.1.3-green.svg)](https://php.net) [![MySQL](https://img.shields.io/badge/MySQL-%5E7-orange.svg)](https://mysql.com)

The dataset that makes up the Corpus and Repository of Writing (Crow) is a large-scale learner corpus of English writing samples from university foundational writing courses, as well as pedagogical materials used in those courses. It is designed to contain tens of thousands of individual texts, searchable by word, phrase, or metadata.

* [Overview: the website backend](https://github.com/writecrow/crow_backend#corpusrepository-backend)
* [Importing corpus texts](https://github.com/writecrow/crow_backend/wiki/Importing-corpus-texts)
* [Importing repository materials](https://github.com/writecrow/crow_backend/wiki/Importing-repository-materials)
* [Deploying to a server](https://github.com/writecrow/crow_backend/wiki/Deploying-to-the-server)
* [Updating software dependencies](https://github.com/writecrow/crow_backend/wiki/Updating-Drupal-core-&-contrib)
* [Performance considerations: What to expect for page load times](https://github.com/writecrow/crow_backend/wiki/Page-load-times-and-performance)
* [Email integration](https://github.com/writecrow/crow_backend/wiki/Email-configuration)

### The "frontend": Design and usability considerations for a corpus interface
[![Angular](https://img.shields.io/badge/Angular-%5E10-red.svg)](https://angular.io/)

The user interface for the Crow corpus Interface Design is designed to caterer to multiple audiences -- corpus researchers, writing teachers, and students. Registration is required, with different tiers of access.

* [Overview: the website frontend](https://github.com/writecrow/crow_frontend#corpus--repository-frontend)
* [Quickstart](https://github.com/writecrow/crow_frontend#quickstart)
* [The architecture of this web-based corpus](https://github.com/writecrow/crow_frontend#architecture)
* [Building your own corpus](https://github.com/writecrow/crow_frontend#building-your-own-corpus)
* [How to make changes to the code](https://github.com/writecrow/crow_frontend#usage)
* [How to construct requests via the API](https://github.com/writecrow/crow_frontend#the-api)

## Context & case studies
* [Case study: Adapting the software for a multilingual corpus, MACAWS](https://github.com/writecrow/crow_backend/wiki/Case-Study:-Macaws)



