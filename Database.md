# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).
In this section you must implement:

The database table structure.
The data models (ORM)
Data models access methods (if needed)
Populating the database using the models you have created

<b> In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation. <b>

<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</bloquote>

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
* A name and a short description of each database model. Describe in one or two sentences what the model represents. 
- An enumeration of the attributes (columns) of each model. Each attribute must include: 
  - Its type and restrictions (values that can take) 
  - A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" because their meanings are obvious. 
  - Characteristics of this attribute (e.g. if it is unique, if it contains default values) 
* Connection with other models (primary keys and foreign keys) 
* Other keys 

You can use the table skeleton provided below For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: https://dbdesigner.net, https://lucidchart.com, https://dbdiffo.com

</bloquote>
</details>

---

*✏️ The table can have the following structure*

The AsyncLinguist database is implemented in **MySQL 8.0** using **Laravel Eloquent ORM**.
Schema migrations are version-controlled under `laravel-api/database/migrations/`.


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
*✏️ Do not forget to include a diagram presenting the relations*

### Database Diagram
- One user can create many courses (courses.created_by_id).
- One user can create many sentences (sentences.user_id).
- One user can make many submissions (submissions.user_id).
- One language can be used in many courses as a source or target language (courses.source_language_id, courses.target_language_id).
- One language can contain many words (words.language_id).
- One course contains many units (units.course_id).
- One unit contains many sentences (sentences.unit_id).
- One unit contains many submissions (submissions.unit_id).
- One sentence contains many words via the sentence_word pivot table.
- One word can appear in many sentences via the sentence_word pivot table.

<img width="694" height="566" alt="ER Diagram" src="https://github.com/user-attachments/assets/46a7fdc8-9bc6-4530-9e8e-a06d8bd10bc6" />


---

### Database Models (Eloquent ORM)
All models reside in `laravel-api/app/Models/`. Each model maps to its database table
and defines typed fillable fields, casts, and relationships.

#### Relationships and ON DELETE Behavior

| Model | Relationship | ON DELETE |
|---|---|---|
| `Course` | `belongsTo(Language)` × 2 | RESTRICT (language cannot be deleted while used by a course) |
| `Course` | `belongsTo(User)` | RESTRICT |
| `Unit` | `belongsTo(Course)` | CASCADE (deleting a course deletes its units) |
| `Sentence` | `belongsTo(Unit)` | CASCADE (deleting a unit deletes its sentences) |
| `Sentence` | `belongsToMany(Word)` via `sentence_word` | CASCADE on sentence delete cleans pivot rows |
| `Word` | `belongsTo(Language)` | RESTRICT |
| `Word` | `belongsToMany(Sentence)` via `sentence_word` | — (pivot) |
| `Submission` | `belongsTo(User)` | CASCADE |
| `Submission` | `belongsTo(Unit)` | CASCADE |

#### Many-to-Many: Sentence ↔ Word

In the `Sentence` model:
```php
public function words(): BelongsToMany
{
    return $this->belongsToMany(Word::class, 'sentence_word');
}
```

In the `Word` model:
```php
public function sentences(): BelongsToMany
{
    return $this->belongsToMany(Sentence::class, 'sentence_word');
}
```

No model class for `sentence_word` is required. Laravel resolves the pivot automatically.

---

## Database implementation
<details>
<summary>
💻   <b>TODO: SOFTWARE TO DELIVER IN THIS SECTION<b>
</summary>

<bloquote>

**The code repository must contain:**
1. The ORM models and functions
2. A .sql dump (or similar data structure) of a database or the .db file (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.
3. The scripts used to generate your database (if any)
4. A README.md file containing:
   * All dependencies (external libraries) and how to install them
   * Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized
   * Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained.
   * Instructions on how to setup and populate the database.
5. If you are using python a `requirements.txt` with the dependencies

</bloquote>

</details>

---

*✏️ You do not need to write anything in this section, just complete the implementation.*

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