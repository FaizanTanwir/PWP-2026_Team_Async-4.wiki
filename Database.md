# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: *The table can have the following structure*

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
||||||| 
||||||| 
|||||||

## Language Table
### Description
The Language model stores supported languages in the system. It is used to define which languages are used in courses. 

|**Name**|**Type**|**Restrictions**|**Description**|**Characteristics**|**Relations**|
|:------:|:------:|:--------------:|:-------------:|:-----------------:|:--------:|
|id|Integer|NOT NULL|Unique identifier|Primary Key, Auto increment|—|
|name|VARCHAR(100)|NOT NULL|Full language name|Unique|—|
|code|VARCHAR(10)|NOT NULL|ISO short code (example: en, fi)|Unique|—|
||||||
||||||
||||||

## Course Table
### Description
The Course model represents a learning course. Each course connects a source language and a target language.

|**Name**|**Type**|**Restrictions**|**Description**|**Characteristics**|**Relations**|
|:------:|:------:|:--------------:|:-------------:|:-----------------:|:--------:|
|id|Integer|NOT NULL|Unique identifier|Primary Key, Auto-inc|—|
|title|VARCHAR(255)|NOT NULL|Course title|—|—|
|source_language_id|Integer|NOT NULL|Source language of course|Foreign Key|Language.id (RESTRICT)|
|target_language_id|Integer|NOT NULL|Target language of course|Foreign Key|Language.id (RESTRICT)|
||||||
||||||
||||||

## Unit Table
### Description
Organizes learning content into thematic topics (Greetings, Travel, etc.).
We simplified the "Section -> Chapter -> Task" hierarchy into a unified Unit entity to reduce database complexity while maintaining the same pedagogical structure.

|**Name**|**Type**|**Restrictions**|**Description**|**Characteristics**|**Relations**|
|:------:|:------:|:--------------:|:-------------:|:-----------------:|:--------:|
|id|Integer|NOT NULL|Unique identifier|Primary Key, Auto-inc|—|
|title|VARCHAR(255)|NOT NULL|Unit name|—|—|
|course_id|Integer|NOT NULL|Associated course|Foreign Key|Course.id (CASCADE)|
||||||
||||||
||||||

## Sentence Table
### Description
Stores the core study material including target text and its translation.

|**Name**|**Type**|**Restrictions**|**Description**|**Characteristics**|**Relations**|
|:------:|:------:|:--------------:|:-------------:|:-----------------:|:--------:|
|id|Integer|NOT NULL|Unique identifier|Primary Key, Auto-inc|—|
|text_target|TEXT|NOT NULL|Sentence in Finnish|—|—|
|text_source|TEXT|NOT NULL|Sentence in English|—|—|
|unit_id|Integer|NOT NULL|Parent unit|Foreign Key|Unit.id (CASCADE)|
||||||
||||||
||||||
## Word Table
### Description
Stores individual vocabulary tokens and their dictionary forms.
|**Name**|**Type**|**Restrictions**|**Description**|**Characteristics**|**Relations**|
|:------:|:------:|:--------------:|:-------------:|:-----------------:|:--------:|
|id|Integer|NOT NULL|Unique identifier|Primary Key, Auto-inc|—|
|term|VARCHAR(255)|NOT NULL|Word as it appears|—|—|
|lemma|VARCHAR(255)|NULLABLE|Dictionary/Root form|—|—|
|translation|VARCHAR(255)|NULLABLE|Word-level translation|—|—|
||||||
||||||

## SentenceWord Table
### Description
The SentenceWord model connects sentences and words. It allows one sentence to contain multiple words and one word to appear in multiple sentences.
|**Name**|**Type**|**Restrictions**|**Description**|**Characteristics**|**Relations**|
|:------:|:------:|:--------------:|:-------------:|:-----------------:|:--------:|
|sentence_id|Integer|NOT NULL|Linked sentence|Composite PK, FK|Sentence.id (CASCADE)|
|word_id|Integer|NOT NULL|Linked word|Composite PK, FK|Word.id (CASCADE)|
||||||
||||||
||||||

## Attempt Table
### Description
The Attempt model stores pronunciation attempts made for sentences. It includes speech transcription and scoring information.
|**Name**|**Type**|**Restrictions**|**Description**|**Characteristics**|**Relations**|
|:------:|:------:|:--------------:|:-------------:|:-----------------:|:--------:|
|id|Integer|NOT NULL|Unique identifier|Primary Key, Auto-inc|—|
|audio_url|TEXT|NOT NULL|Path to audio file|—|—|
|score|FLOAT|DEFAULT 0|Accuracy score|—|—|
|sentence_id|Integer|NOT NULL|Sentence practiced|FK|Sentence.id (CASCADE)|
|created_at|TIMESTAMP|NOT NULL|Time of attempt|Default: NOW|—|
||||||
||||||
||||||


:pencil2: *Do not forget to include a diagram presenting the relations*

<img width="1067" height="694" alt="er-diagram-aysnc-linguist_1" src="https://github.com/user-attachments/assets/02f8a341-b195-497c-9efb-b2979f73c3db" />



---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 


- AI is used for refining the documentation and keeping it clear enough to follow.
- Debugging Docker networking issues between the API and PostgreSQL
- Creating the setup document (i.e `README.md`) file for the project
- Debugging typescript related issues
---

# Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Designed the relational schema, created the Crow's Foot ERD, and optimized table normalization.|Arshman Tariq|4h| 
|Set up Docker Compose, configured PostgreSQL 15 / pgAdmin services, and managed environment variables.|Muhammad Bilal|5h| 
|Created entities with TypeScript decorators, implemented explicit ON DELETE constraints, and managed composite keys.|Muhammad Faizan Tanveer|5h| 
|Developed the migration strategy, the automated seeding script, the SQL dump, and the technical README.md.|Atif Bashir|4h| 
|||| 