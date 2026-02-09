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
|id|Integer|NOT NULL|Unique identifier for language|Primary Key, Auto increment|—|
|name|VARCHAR(100)|NOT NULL|Name of the language|Unique|—|
|code|VARCHAR(10)|NOT NULL|Short language code (example: en, fi)|Unique|—|
||||||
||||||
||||||

## Course Table
### Description
The Course model represents a learning course. Each course connects a source language and a target language.

|**Name**|**Type**|**Restrictions**|**Description**|**Characteristics**|**Relations**|
|:------:|:------:|:--------------:|:-------------:|:-----------------:|:--------:|
|id|Integer|NOT NULL|Unique identifier for course|Primary Key|—|
|title|VARCHAR(255)|NOT NULL|Course title|—|—|
|source_language_id|Integer|NOT NULL|Source language of course|—|Foreign Key → Language.id|
|target_language_id|Integer|NOT NULL|Target language of course|—|Foreign Key → Language.id|
||||||
||||||
||||||

## Section Table
### Description
The Section model organizes courses into smaller learning parts.
|**Name**|**Type**|**Restrictions**|**Description**|**Characteristics**|**Relations**|
|:------:|:------:|:--------------:|:-------------:|:-----------------:|:--------:|
|id|Integer|NOT NULL|Unique identifier for section|Primary Key|—|
|title|VARCHAR(255)|NOT NULL|Section name|—|—|
|course_id|Integer|NOT NULL|Course that section belongs to|—|Foreign Key → Course.id|
||||||
||||||
||||||

## Chapter Table
### Description
The Chapter model represents a topic inside a section. It groups tasks and learning materials.

|**Name**|**Type**|**Restrictions**|**Description**|**Characteristics**|**Relations**|
|:------:|:------:|:--------------:|:-------------:|:-----------------:|:--------:|
|id|Integer|NOT NULL|Unique identifier for chapter|Primary Key|—|
|title|VARCHAR(255)|NOT NULL|Chapter title|—|—|
|section_id|Integer|NOT NULL|Section that chapter belongs to|—|Foreign Key → Section.id|
||||||
||||||
||||||

## Task Table
### Description
The Task model represents learning activities such as pronunciation exercises or practice tasks.

|**Name**|**Type**|**Restrictions**|**Description**|**Characteristics**|**Relations**|
|:------:|:------:|:--------------:|:-------------:|:-----------------:|:--------:|
|id|Integer|NOT NULL|Unique identifier for task|Primary Key|—|
|title|VARCHAR(255)|NOT NULL|Task title|—|—|
|description|TEXT|Optional|Additional explanation about task|—|—|
|chapter_id|Integer|NOT NULL|Chapter that task belongs to|—|Foreign Key → Chapter.id|
||||||
||||||
||||||

## Sentence Table
### Description
The Sentence model stores learning sentences. Sentences are used to generate vocabulary and exercises.

|**Name**|**Type**|**Restrictions**|**Description**|**Characteristics**|**Relations**|
|:------:|:------:|:--------------:|:-------------:|:-----------------:|:--------:|
|id|Integer|NOT NULL|Unique identifier for sentence|Primary Key|—|
|text|TEXT|NOT NULL|The sentence content|—|—|
|chapter_id|Integer|NOT NULL|Chapter containing sentence|—|Foreign Key → Chapter.id|
|task_id|Integer|NOT NULL|Task containing sentence|—|Foreign Key → Task.id|
||||||
||||||
||||||
## Word Table
### Description
The Word model stores individual vocabulary words extracted from sentences.
|**Name**|**Type**|**Restrictions**|**Description**|**Characteristics**|**Relations**|
|:------:|:------:|:--------------:|:-------------:|:-----------------:|:--------:|
|id|Integer|NOT NULL|Unique identifier for word|Primary Key|—|
|text|VARCHAR(255)|NOT NULL|Word text|—|—|
|pronunciation|TEXT|Optional|Pronunciation information|—|—|
||||||
||||||
||||||

## Meaning Table
### Description
The Word model stores individual vocabulary words extracted from sentences.
|**Name**|**Type**|**Restrictions**|**Description**|**Characteristics**|**Relations**|
|:------:|:------:|:--------------:|:-------------:|:-----------------:|:--------:|
|id|Integer|NOT NULL|Unique identifier for meaning|Primary Key|—|
|meaning_text|TEXT|NOT NULL|Translation or explanation of word|—|—|
|word_id|Integer|NOT NULL|Word this meaning belongs to|—|Foreign Key → Word.id|
||||||
||||||
||||||
## SentenceWord Table
### Description
The SentenceWord model connects sentences and words. It allows one sentence to contain multiple words and one word to appear in multiple sentences.
|**Name**|**Type**|**Restrictions**|**Description**|**Characteristics**|**Relations**|
|:------:|:------:|:--------------:|:-------------:|:-----------------:|:--------:|
|sentence_id|Integer|NOT NULL|Sentence identifier|Composite Primary Key|Foreign Key → Sentence.id|
|word_id|Integer|NOT NULL|Word identifier|Composite Primary Key|Foreign Key → Word.id|
||||||
||||||
||||||

## Attempt Table
### Description
The Attempt model stores pronunciation attempts made for sentences. It includes speech transcription and scoring information.
|**Name**|**Type**|**Restrictions**|**Description**|**Characteristics**|**Relations**|
|:------:|:------:|:--------------:|:-------------:|:-----------------:|:--------:|
|id|Integer|NOT NULL|Unique identifier for attempt|Primary Key|—|
|audio_path|TEXT|NOT NULL|Location of audio file|—|—|
|transcription|TEXT|Optional|Speech converted into text|—|—|
|score|FLOAT|Optional|Pronunciation accuracy score|Default 0|—|
|sentence_id|Integer|NOT NULL|Sentence linked to attempt|—|Foreign Key → Sentence.id|
||||||
||||||
||||||


:pencil2: *Do not forget to include a diagram presenting the relations*
<img width="1047" height="957" alt="er-diagram-aysnc-linguist_1" src="https://github.com/user-attachments/assets/ef97446b-3e9b-4274-9e56-bcb92080fe8e" />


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

---

# Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 