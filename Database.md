# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API Description

## Overview

### 1.1 Motivation
Many language learning applications provide fixed lessons that cannot easily be customized for specific language pairs. For example, a teacher may want to create Finnish learning material for Urdu-speaking students.

This project provides a RESTful API for creating and managing language learning content. Teachers can create courses, organize them into units, and add bilingual sentences and vocabulary words. Students can complete exercises and submit their answers. The system stores these answers and records how accurate they were.

The goal is to provide a flexible system where teachers can build their own learning materials and students can practice using structured content.

### 1.2 System Context
The system consists of three main parts:

- **Database Layer:** Stores all information such as users, languages, courses, units, sentences, words, and student submissions.
- **API Layer:** Provides endpoints for creating, reading, updating, and deleting data.
- **Web Application:** A browser-based interface where teachers manage learning content and students complete exercises.


Example courses include:

- English to Finnish
- German to Finnish


The API is the central component that connects the web application to the database.

### 1.3 The API as a First-Class Citizen
The system follows an API-first approach. All core functionality is available through the REST API.

The API can be used by:

- The web application
- Mobile applications
- Other external systems

For example, a teacher can create a course and add sentences using the web interface, while a student can submit answers to exercises. All communication is handled through the API.

---

# Main Concepts and Relations

The AsyncLinguist database is implemented in **MySQL 8.0** using **Laravel Eloquent ORM**.
Schema migrations are version-controlled under `laravel-api/database/migrations/`.

## Main Concepts


#### `users`
| Column | Type | Constraints |
|---|---|---|
| id | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| name | VARCHAR(255) | NOT NULL |
| email | VARCHAR(255) | NOT NULL, UNIQUE |
| email_verified_at | DATETIME | NULLABLE |
| password | VARCHAR(255) | NOT NULL |
| remember_token | VARCHAR(100) | NULLABLE |
| created_at | DATETIME | NOT NULL |
| updated_at | DATETIME | NOT NULL |

#### `languages`
| Column | Type | Constraints |
|---|---|---|
| id | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| name | VARCHAR(255) | NOT NULL |
| code | CHAR(10) | NOT NULL, UNIQUE |
| created_at | DATETIME | NOT NULL |
| updated_at | DATETIME | NOT NULL |

#### `courses`
| Column | Type | Constraints |
|---|---|---|
| id | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| title | VARCHAR(255) | NOT NULL |
| source_language_id | BIGINT UNSIGNED | FK → languages.id, NOT NULL |
| target_language_id | BIGINT UNSIGNED | FK → languages.id, NOT NULL |
| created_by_id | BIGINT UNSIGNED | FK → users.id, NOT NULL |
| created_at | DATETIME | NOT NULL |
| updated_at | DATETIME | NOT NULL |

#### `units`
| Column | Type | Constraints |
|---|---|---|
| id | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| title | VARCHAR(255) | NOT NULL |
| course_id | BIGINT UNSIGNED | FK → courses.id, NOT NULL |
| created_at | DATETIME | NOT NULL |
| updated_at | DATETIME | NOT NULL |

#### `sentences`
| Column | Type | Constraints |
|---|---|---|
| id | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| text_target | NVARCHAR(1000) | NOT NULL |
| text_source | NVARCHAR(1000) | NOT NULL |
| unit_id | BIGINT UNSIGNED | FK → units.id, NOT NULL |
| user_id | BIGINT UNSIGNED | FK → users.id, NOT NULL |
| created_at | DATETIME | NOT NULL |
| updated_at | DATETIME | NOT NULL |

#### `words`
| Column | Type | Constraints |
|---|---|---|
| id | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| term | VARCHAR(255) | NOT NULL |
| lemma | VARCHAR(255) | NULLABLE |
| translation | VARCHAR(255) | NULLABLE |
| language_id | BIGINT UNSIGNED | FK → languages.id, NOT NULL |
| created_at | DATETIME | NOT NULL |
| updated_at | DATETIME | NOT NULL |

#### `sentence_word` (Pivot — Many-to-Many)
| Column | Type | Constraints |
|---|---|---|
| sentence_id | BIGINT UNSIGNED | FK → sentences.id, NOT NULL |
| word_id | BIGINT UNSIGNED | FK → words.id, NOT NULL |

**Design note:** The many-to-many relationship between Sentences and Words is implemented
as a standard Laravel pivot table. No separate Eloquent model class is needed — Laravel's
`belongsToMany()` handles this entirely through the pivot table. This is the correct
normalized approach: a `SentenceWord` model class would be unnecessary indirection.

#### `submissions`
| Column | Type | Constraints |
|---|---|---|
| id | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| user_id | BIGINT UNSIGNED | FK → users.id, NOT NULL |
| unit_id | BIGINT UNSIGNED | FK → units.id, NOT NULL |
| type | VARCHAR(50) | NOT NULL (mcq, translation, scramble) |
| question_text | NVARCHAR(1000) | NOT NULL |
| provided_answer | NVARCHAR(1000) | NOT NULL |
| correct_answer | NVARCHAR(1000) | NOT NULL |
| accuracy | DECIMAL(5,2) | NOT NULL |
| created_at | DATETIME | NOT NULL |
| updated_at | DATETIME | NOT NULL |

---

## Relationships Between Concepts

- One user can create many courses.
- One user can create many sentences.
- One user can make many submissions.
- One language can be used in many courses.
- One language can contain many words.
- One course contains many units.
- One unit contains many sentences.
- One unit contains many submissions.
- One sentence contains many words.
- One word can appear in many sentences.



<img width="694" height="566" alt="ER Diagram" src="https://github.com/user-attachments/assets/46a7fdc8-9bc6-4530-9e8e-a06d8bd10bc6" />


---

## API consumers
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>


<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2: *Write your text here*

The Async-Linguist is designed for two primary categories of consumers: human educators/students and automated background processes.
### 3.1 Human-Usable Client: The Web Dashboard
Imagine you are a teacher wanting to create a specialized "Finnish for Professionals" course. Your journey follows a clear path:

1. **Define Your World:** You begin by registering your target Language and creating a Course. This sets the stage for where all your content will live.

2. **Organize the Curriculum:** You break your course into Units (like "Office Vocabulary" or "Meetings"). The API allows you to name, update, or reorganize these chapters at any time.

3. **Add content:** You add Sentences to your units. The moment you "push" a sentence to the API, it goes to work behind the scenes, automatically translating the text and breaking it down into individual Words for your students to study.

4. **Refine the Details:** If the automatic translation isn't quite right, you use the API to "patch" the specific word or sentence, ensuring your students receive 100% accurate material.

Once the content is ready, the student starts an interactive practice:

1. **Discover Material:** The student views a list of available Courses and picks one.

2. **Interactive Study:** They select a Unit and receive a curated list of Sentences to practice.

3. **The Voice Check:** The student records themselves speaking the Finnish sentence. They "send" this audio to the API's Attempt service.

4. **Instant Feedback:** Within seconds, the API processes the audio and returns a detailed score. The student can see exactly how close their pronunciation was to the target, allowing them to try again and track their progress over time.

#### API Usage:
| Endpoint    | Method | Purpose |
| -------- | ------- | ------- |
| `/languages`  |`GET`, `POST`| List all languages or register a new one into the system. |
| `/languages/:id`  |`PATCH`, `DELETE`| Update language metadata or remove a language from the registry. |
| `/courses`  |`GET`, `POST`| View all available learning paths or create a new Course. |
| `/courses/:id`  |`PATCH`, `DELETE`| Modify course descriptions or remove a course entirely. |
| `/units`  |`GET`, `POST`| Manage thematic units globally. |
| `/units/:id`  |`PATCH`, `DELETE`| Modify unit remove entirely. |
| `/languages/:id/courses`|`GET`| Retrieve all learning paths (Courses) for a specific language. |
| `/courses/:id/units`    |`GET`| Fetch thematic chapters (e.g., "Dining Out") within a course. |
| `/units/:id/sentences`    |`GET`| Retrieve the specific practice phrases for a learning module. |
| `/attempts`    |`POST`| Uploads a student's recorded audio blob for real-time scoring. |
| `/attempts/:id`    |`GET`| Retrieves the accuracy breakdown and transcription for a specific attempt. |
| `/sentences`    |`GET`, `POST`| Create new practice phrases or get all sentences |
| `/sentences/:id`    |`PATCH`, `DELETE`| Update or Delete a sentence |
| `/words/:id`    | `GET`, `PATCH`, `DELETE`| Retrieve, delete or refine specific vocabulary metadata. |

### 3.2 Machine-to-Machine Service: The Auto-Ingestor & Processor
A separate Node.js/Python script acts as a machine-to-machine client. Its purpose is to automate the populating of courses without human intervention.

#### API Usage:
* **Automated Tokenization:** The script sends a raw paragraph via POST to /api/sentences.
* **Background Processing:** The API receives the sentence and initiates a call to the LibreTranslate auxiliary service.
* **Resource Creation:** Once the translation is received, the API automatically generates Word and Meaning resources

| Endpoint    | Method | Purpose |
| -------- | ------- | ------- |
| `api/languages`  |`GET`| Lists all the languages available on the platform. |
| `api/courses`  |`GET`| View all available learning paths |
| `api/courses/:id/units`  |`GET`| Get all units of a specific course |
| `/api/units/:id/sentences`  |`POST`| Converts a given text into sentences and words and stores in system for a specific unit. |
| `/api/courses/:id/words`    |`GET`| Retrieve all the words within a specific course. |
| `/api/units/:id/words`    |`POST`| Retrieve all the words within a specific unit. |
| `/api/courses/:id/sentences`    |`GET`| Retrieve all the sentences within a specific course. |
| `/api/units/:id/sentences`    |`GET`| Retrieve all the sentences within a specific course. |
---

## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Provide a link to the API documentation. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection with examples from the API. 

Finally, provide at least one example client that uses this API explaining a bit what it is doing and how it is using the API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



:pencil2: *Write your text here*

### Classification & Documentation: 
We analyzed two different approaches to translation services to better understand the spectrum of RESTful design: LibreTranslate (as an auxiliary utility) and Google Cloud Translation v3 (as a high-maturity industry standard).

#### Case Study 1: Google Cloud Translation (Pure REST)
**Documentation:** [Google Cloud Translation API v3](https://docs.cloud.google.com/translate/docs/reference/rest)

**Classification:** Pure REST.

**Justification:** Resource-Oriented as it avoids "action" URLs. Instead of `/translate`, it uses paths like `projects/{id}/locations/{id}/glossaries`. A "Glossary" is a noun, not a verb.

1. **Full Method Suite:** It utilizes the full semantic range of HTTP. It uses POST to create a glossary, GET to view it, PATCH to update specific metadata, and DELETE to remove it.

2. **Standardized Status Codes:** It relies on HTTP codes (e.g., 429 Too Many Requests, 404 Not Found) to communicate state.

#### Case Study 2: LibreTranslate
**Documentation:** [LibreTranslate API](https://docs.libretranslate.com/guides/installation/)

**Classification:** Partially REST

**Justification:**

1. **Endpoint-Centric:** t follows some REST patterns, it is more "task-oriented." For example, the primary interaction is `POST` `/translate`. This is an Endpoint, as "Translate" is an action/verb.

2. **Limited Methods:** It primarily uses `GET` and `POST`. It lacks the granular resource management (like `PATCH` or `DELETE`) because it treats translation as a transient calculation rather than a persistent resource.

### Example Client: 

A notable client that uses this API is the LibreTranslater Android App (available on F-Droid).

* How it interacts: The app acts as a human-usable interface. When a user types a sentence, the app sends a POST request to a LibreTranslate instance.
* What it offers: It provides users with a private and offline translation tool.

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

During this deliverable, we utilized AI tools (Gemini) for initial brainstorming and to refine our concept. We used these tools to validate our project's resource hierarchy. We used AI to improve the linguistic quality of our final report, making sure the writing style remains formal and professional.

---


# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Wiki Setup & Git Configuration|Muhammad Faizan Tanveer|3.5 hours| 
|System Architecture, Diagrams, Requirement Analysis|Atif Bashir|4 hours| 
|API Design & ROA Documentation|Arshman Tariq|4 hours| 
|Related Work & Requirements Analysis|Muhammad Bilal|3 hours| 
|||| 