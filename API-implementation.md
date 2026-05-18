# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. Please, remember that the API should be use a Resource Oriented Architecture</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

The API is implemented in **Laravel 12 (PHP)** and follows a resource-oriented architecture
with nested routes reflecting the data hierarchy. All routes are prefixed `/api/`.

For project structure best practices, see:
[Laravel Application Structure](https://laravel.com/docs/11.x/structure) and
[Laravel Best Practices](https://github.com/alexeymezenin/laravel-best-practices).

### Resource Table

| Resource | URL | Description | Methods |
|---|---|---|---|
| Languages | `GET /api/languages` | All languages | GET |
| Language | `GET /api/languages/{language}` | Single language | GET |
| Languages | `POST /api/languages` | Create language | POST |
| Language | `PATCH /api/languages/{language}` | Update language | PATCH |
| Language | `DELETE /api/languages/{language}` | Delete language | DELETE |
| Courses (by language) | `GET /api/languages/{language}/courses` | Courses for a language | GET |
| Courses (by language) | `POST /api/languages/{language}/courses` | Create course | POST |
| Course | `GET /api/courses/{course}` | Single course | GET |
| Course | `PATCH /api/courses/{course}` | Update course | PATCH |
| Course | `DELETE /api/courses/{course}` | Delete course | DELETE |
| Units (by course) | `GET /api/courses/{course}/units` | Units in a course | GET |
| Units (by course) | `POST /api/courses/{course}/units` | Create unit | POST |
| Unit | `GET /api/units/{unit}` | Single unit | GET |
| Unit | `PATCH /api/units/{unit}` | Update unit | PATCH |
| Unit | `DELETE /api/units/{unit}` | Delete unit | DELETE |
| Sentence (by unit) | `GET /api/units/{unit}/sentences` | Sentences in a unit | GET |
| Sentence (by unit) | `POST /api/units/{unit}/sentences` | Create sentence + words | POST |
| Sentence (by unit) | `POST /api/units/{unit}/sentences/upload` | Upload sentences in bulk (.txt file) | POST |
| Sentence | `PATCH /api/sentences/{sentence}` | Update sentence | PATCH |
| Sentence | `DELETE /api/sentences/{sentence}` | Delete sentence | DELETE |
| Sentence | `POST /api/units/{unit}/sentences/preview` | Get tokenized and translated sentence without saving to database | POST |
| Word | `PATCH /api/words/{word}` | Update word | PATCH |
| Word | `DELETE /api/words/{word}` | Delete word | DELETE |
| Submission | `GET /api/submissions` | All submissions for auth user | GET |
| Submission | `POST /api/submissions` | Submit a quiz answer | POST |
| Submission | `GET /api/submissions/{submission}` | Single submission | GET |
| Submission | `DELETE /api/submissions/{submission}` | Delete submission | DELETE |
| Auth | `POST /api/login` | Obtain token | POST |
| Auth | `POST /api/register` | Register user | POST |
| Auth | `POST /api/logout` | Revoke token | POST |

---


## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application. We mean the entry point, the main endpoint of your API.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated with the help of AI. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests.*

Tests are written with **PHPUnit** and reside in `laravel-api/tests/`.

- `tests/Feature/` — HTTP-level integration tests that exercise full request/response cycles.
- `tests/Unit/` — Isolated tests for service classes and models.

Run tests when in docker environment:
```bash
docker exec linguist_app php artisan test
# With coverage:
docker exec linguist_app php artisan test --coverage
```

Run tests when in local development environment:
```bash
php artisan test
# With coverage:
php artisan test --coverage
```

Key scenarios tested: successful CRUD for all resources, 404 on missing resource,
422 on invalid input, 401 on unauthenticated access, 403 on unauthorized role access,
cascade deletion behavior.


---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in presenting the 4 principles: <strong>Addressability, Uniform interface, Statelessness and Connectedness</strong>. Provide examples (e.g. how does each HTTP method work in your API). 
</bloquote>

</details>

---

:pencil2: *Write your text here*

### 2.1 Addressability

Every resource is uniquely identifiable by its URI. The hierarchy mirrors the data model:

```text
/api/languages                          ← Language collection
/api/languages/1                        ← Specific language
/api/languages/1/courses                ← Courses belonging to language 1
/api/courses/3                          ← Specific course (directly addressable)
/api/courses/3/units                    ← Units within course 3
/api/units/7/sentences                  ← Sentences within unit 7
/api/sentences/12                       ← Specific sentence
/api/words/45                           ← Specific word
/api/submissions                        ← Submissions of authenticated user
```


**Collection resources** (e.g., `/api/languages`) represent the full set of that resource type.
**Instance resources** (e.g., `/api/languages/1`) represent a single addressable entity.
**Nested collection resources** (e.g., `/api/languages/1/courses`) scope a collection to its parent,
reflecting the natural hierarchy: a Course cannot exist without a Language.

### 2.2 Uniform Interface

HTTP methods are used with their standard semantic meaning, applied consistently across all resources:

| Method | Semantics | Example |
|---|---|---|
| `GET` | Safe, idempotent retrieval — does not modify state | `GET /api/courses/3/units` returns all units |
| `POST` | Creates a new resource; not idempotent | `POST /api/units/7/sentences` creates a sentence |
| `PATCH` | Partial update of an existing resource | `PATCH /api/sentences/12` updates only supplied fields |
| `DELETE` | Removes a resource permanently | `DELETE /api/words/45` removes the word |

**Per-resource method behavior:**

`GET /api/languages` — returns `200 OK` with JSON array; no authentication required (public content).

`POST /api/languages` — requires `teacher` role; validates `{name, code}`; returns `201 Created`
with the new resource; returns `422 Unprocessable Entity` on validation failure; returns
`409 Conflict` if code already exists.

`GET /api/units/{unit}/sentences` — requires authentication; returns `200 OK` with sentences
and embedded words; returns `404 Not Found` if unit does not exist.

`POST /api/units/{unit}/sentences` — requires `teacher` role; accepts
`{text_source, text_target, words: [{term, lemma, translation}]}`; triggers LibreTranslate
call if `text_target` is absent; returns `201 Created`.

`PATCH /api/sentences/{sentence}` — requires `teacher` role; accepts any subset of sentence fields;
returns `200 OK` with updated resource; returns `403 Forbidden` if user is not a teacher.

`DELETE /api/sentences/{sentence}` — requires `teacher` role; returns `204 No Content`;
cascades to associated `sentence_word` pivot rows.

`POST /api/submissions` — requires `student` role; accepts
`{unit_id, sentence_id, type, provided_answer}`; server computes `accuracy` and
`correct_answer`; returns `201 Created` with the scored result.

### 2.3 Statelessness

The server maintains no client session state. Every request must be self-contained.
Authentication is achieved via **Laravel Sanctum bearer tokens**: the client sends
`Authorization: Bearer <token>` with every request. The server validates the token
from the `personal_access_tokens` database table on each request — no session cookies,
no server-side session storage.

Example: A student submitting a quiz answer sends:
```text
POST /api/submissions HTTP/1.1
Authorization: Bearer 3|abc123...
Content-Type: application/json
{"unit_id": 7, "sentence_id": 12, "type": "translation", "provided_answer": "Ich habe Hunger"}
```

The server extracts user identity from the token, validates, scores, and stores the submission
entirely from the information in this single request.

### 2.4 Connectedness

Connectedness is implemented in this API through Logical Resource Nesting. This allows the client to navigate the relationship graph of the "Linguist" ecosystem by following a hierarchical path. This ensures that the state of the application is always context-aware.

**Implementation Example:** Our routing structure is designed so that child resources are always accessed through their parents, maintaining a clear "connected" trail:
- `GET /api/languages/{language}/courses`: Connects a Language to its Courses.
- `GET /api/courses/{course}/units`: Connects a Course to its Units.
- `GET /api/units/{unit}/sentences`: Connects a Unit to its Content.

**Justification:** By nesting these routes, the API forces a logical flow. A client cannot "lose" context (e.g., trying to load a sentence that doesn't belong to the active unit) because the URI itself maintains the connection. This structure fulfills the REST requirement of Connectedness by ensuring that resources are not isolated "islands" of data, but are part of a traversable, relational tree.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each. Please, note that you need to **document here** those aspects if you want to be graded. Is not enough to include them in the code. 
</bloquote>

</details>

##### 1- Asynchronous Bulk Content Processing

To handle large-scale course creation, we implemented a **Bulk Upload** feature that accepts `multipart/form-data` (text files). Instead of processing these files synchronously—which would cause the request to time out and degrade server performance—we utilize **Laravel Queues**.

**Key Technical Aspects:**
- Job Dispatching: The API immediately returns a success response to the teacher, while the actual parsing and translation of the file are pushed to a background worker.

- Resource Efficiency: This ensures the main API remains responsive to other users while the system handles intensive I/O operations in the background.

##### 2. Administrative Management System (Filament/Admin Panel)
We implemented a dedicated, secure Admin Panel that operates independently of the main user interface. This provides a centralized dashboard for system administrators to perform high-level management tasks.

**Key Technical Aspects:**
- User Management: Admins can create, update, and manage student and teacher accounts, including role assignments and password resets.

- Extensibility: The panel is built with an extensible architecture, allowing for future resource management (such as course moderation or site-wide statistics) to be added without modifying the core API controllers.

##### 3. Interactive API Documentation (Swagger/Scramble)
To ensure our system meets professional developer standards, we integrated a Dedicated Documentation Page hosted directly on the API server. This serves as a "Single Source of Truth" for anyone looking to integrate with or audit the Linguist API.

**Key Technical Aspects:**
- Auto-Discovery: The documentation is dynamically generated based on our controller type-hints and validation rules, ensuring it is always in sync with the actual code.

- Sandboxing: It allows developers to test endpoints in real-time directly from the browser, significantly reducing the "time-to-first-call" for new contributors or team members.

### URL Converters — Laravel Route Model Binding

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

:pencil2: *Write your text here*

Laravel's **Route Model Binding** serves as the URL converter mechanism. Every `{language}`,
`{course}`, `{unit}`, `{sentence}`, `{word}`, and `{submission}` parameter in a route is
automatically resolved to the corresponding Eloquent model instance before the controller
method is called. If no record exists for the given ID, Laravel returns `404 Not Found`
automatically, without any controller code.

```php
// routes/api.php
Route::get('/courses/{course}/units', [UnitController::class, 'index']);

// UnitController.php — $course is already a Course model, not an integer
public function index(Course $course): JsonResponse
{
    return response()->json($course->units);
}
```

This is equivalent to a URL converter: the string ID from the URL is converted to a typed
object before business logic runs, centralizing the "does this resource exist?" check.

All URL parameters use implicit binding by primary key (`id`). No parameters use raw
integers without binding, ensuring consistent 404 handling throughout the API.

---

### Schema Validation — Inline Request Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

:pencil2: *Write your text here*

Instead of using external classes, we utilize Laravel's built-in `$request->validate()` method directly within our controller methods. This ensures that the JSON schema of the incoming request body is strictly enforced before any business logic is executed.

- **Nested Object Validation:** For the words field, we use the `*` (asterisk) notation to validate that every item in the array contains the required nested fields (term, translation, etc.).

- **Data Integrity:** We enforce string and array types to prevent the API from processing unexpected data types (like integers or booleans) where text is expected.

- **Safety:** By assigning the result to a `$validated` variable, we ensure only the data that passed the schema check is used, protecting against "Mass Assignment" vulnerabilities.

Example — `Sentence and Vocabulary Validation`:
```php
$validated = $request->validate([
    'text_target'         => 'required|string',
    'text_source'         => 'required|string',
    'words'               => 'required|array|min:1',
    'words.*.term'        => 'required|string',
    'words.*.translation' => 'nullable|string',
    'words.*.lemma'       => 'nullable|string',
]);
```


If the incoming JSON does not match this schema, Laravel automatically throws a `ValidationException`. The API then returns a `422 Unprocessable Entity` response, containing a structured JSON object that details exactly which fields failed and why.


---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2: *Write your text here*

A selective caching strategy is implemented using **Laravel's cache layer**:

| Endpoint | Cached? | Duration | Justification |
|---|---|---|---|
| `GET /api/languages` | ✅ Yes | 300 seconds | Languages rarely change; high read frequency; safe to cache. |
| `GET /api/courses` | ❌ No | — | Actively modified by teachers; stale data would be confusing. |
| `GET /api/units` | ❌ No | — | Same as courses — curriculum under active development. |
| `GET /api/units/{id}/sentences` | ❌ No | — | Sentence creation triggers a LibreTranslate call; the teacher expects to see the result immediately. Caching risks showing stale translations. |
| `GET /api/submissions` | ❌ No | — | Write-heavy per-user data. Every quiz attempt is unique; cache hit rate would be near zero. |

Cache for `/api/languages` is invalidated on any successful `POST`, `PATCH`, or `DELETE`
to the Languages resource.

---

### Authentication — Laravel Sanctum

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2: *Write your text here*

Authentication is implemented using **Laravel Sanctum** (token-based, not cookie-based).
Role enforcement uses **Spatie Laravel Permission**.

**Flow:**
1. `POST /api/login` — validates credentials; returns a Sanctum personal access token.
2. Client includes `Authorization: Bearer <token>` on all subsequent requests.
3. Laravel Sanctum middleware (`auth:sanctum`) validates the token on each request.
4. Role middleware (`role:teacher`) restricts write operations to teachers.

**Per-resource authentication requirements:**

| Resource | GET | POST | PATCH | DELETE |
|---|---|---|---|---|
| Languages | Public | Teacher | Teacher | Teacher |
| Courses | Public | Teacher | Teacher | Teacher |
| Units | Public | Teacher | Teacher | Teacher |
| Sentences | Auth required | Teacher | Teacher | Teacher |
| Words | — | — | Teacher | Teacher |
| Submissions | Auth (own data) | Auth (student) | — | Auth (own data) |

Public read access on Languages, Courses, and Units allows prospective students to
browse available content without registering. All write operations require a valid token
with the `teacher` role. Submission access is scoped to the authenticated user's own records.

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

We utilised Gemini as a collaborative programming assistant to debug the issues in the API. Claude (Anthropic) was used to help format and review this wiki. Implementation decisions, code, and architectural choices are the team's own work.

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Core API & Business Logic: Implemented Sentences, Words, and Units controllers. Managed the migration from TypeORM to Eloquent ORM.|Atif Bashir|6+8h| 
|NestJS Setup, TypeORM Config & Caching Logic AND Laravel 12 setup, Docker orchestration (PHP-FPM, MySQL, LibreTranslate), and GET Caching logic using Laravel Cache facade.|Muhammad Faizan Tanveer|6+8h| 
|Testing & Quality Assurance: Developed Feature/Unit tests (PHPUnit) to reach 96%+ coverage. Enforced code quality via Laravel Pint and Scramble documentation.|Muhammad Bilal|5+7h| 
|Security & Documentation: Implemented Authentication (Sanctum), Role-Based Access Control (Spatie), and the Wiki Report.|Arshman Tariq|5+7h| 


