# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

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

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a Web API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: *Write your description here*

### 1.1 Motivation

AsyncLinguist is a RESTful API for creating and managing structured language learning content.
Existing platforms such as Duolingo offer fixed curricula that cannot be customized for
specific learner groups — for example, a Finnish teacher working with Urdu-speaking students.

AsyncLinguist solves this by exposing a programmable interface where teachers can build
bilingual courses, organize them into units and sentences, and have vocabulary automatically
extracted and translated. Students interact with the same API to take quizzes and track
their accuracy over time.

The API is the authoritative data layer in the system. It stores all resources (Languages,
Courses, Units, Sentences, Words, Submissions), enforces access control, and delegates
computationally heavy translation work to a dedicated auxiliary service (LibreTranslate).
Any future client—a mobile app, a voice assistant, or a third-party integration—can communicate with the
system exclusively through this API without any modification to the server.


### 1.2 System Context

AsyncLinguist operates as one component in a larger ecosystem:

| Component | Role |
|---|---|
| **AsyncLinguist REST API** (this project) | Stores and manages all learning resources; enforces authentication and authorization; scores quiz submissions |
| **Vue 3 Web Client** | Browser-based SPA used by teachers and students; communicates with the API over HTTPS using bearer tokens |
| **LibreTranslate** | Self-hosted translation engine called by the API to auto-translate sentences and generate vocabulary; runs as a separate Docker service |
| **MySQL Database** | Persists all resource state |
| **Nginx Proxy Manager** | Terminates HTTPS and routes requests to the API in production |

The API does not generate HTML. All presentation logic is the client's responsibility.
The API is responsible for: authenticating and authorizing requests, managing resource
state, computing quiz scores, and orchestrating calls to the translation service.

---


### 1.3 The API workflow

The API is not just a data store; it is a Processing Engine. When teacher submits a sentence in a base language (e.g English), the API consults the translation service and returns a structured JSON object containing the target translation and a breakdown of all the constituent words. This allows a "Human-in-the-loop" workflow.<br />

**Machine Suggestion:** The API provides a "best-guess" translation and word-mapping.<br />
**Human Verification:** The teacher proofreads and saves the result to a Course Unit.<br />
**Dynamic Quiz Generation:** The API later uses this verified data to serve various exercise types to the student client, ensuring that the business logic (pedagogical generation) remains centralized and independent of the frontend.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Identify and define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: *Write your text here and draw the diagram*

The Async-Linguist API is centered around the transition from static linguistic data to dynamic pedagogical content. The system manages Organizational Hierarchy, Linguistic Assets and User Identities.

### 2.1 Definition of Concepts


**User** — A registered individual. Holds: `name`, `email`, `password`, role assignment.
Roles (`teacher`, `student`) are managed via Role-Based Access Control and determine
which API operations are permitted.

**Language** — A natural language. Holds: `name` (e.g., "Finnish"), `code` (ISO 639-1,
e.g., "fi"). Serves as both the source (learner's known language) and target (language
being learned) on a Course.

**Course** — A bilingual learning path created by a Teacher. Holds: `title`,
`source_language_id`, `target_language_id`, `created_by_id`. A Course groups Units
and defines the two languages involved.

**Unit** — A thematic chapter within a Course (e.g., "At the Airport", "Shopping").
Holds: `title`, `course_id`. Groups Sentences for a focused topic area.

**Sentence** — The core learning item. A bilingual pair: `text_source` (in the learner's
known language) and `text_target` (in the target language). Holds: `unit_id`, `user_id`.
Connected to multiple Words via a many-to-many relationship.

**Word** — A vocabulary entry extracted from a Sentence. Holds: `term` (surface form,
e.g., "bin"), `lemma` (dictionary form, e.g., "sein"), `translation` (e.g., "am"),
`language_id`. A Word can appear in multiple Sentences; a Sentence contains multiple Words.

**Submission** — A record of a student's quiz answer. Holds: `user_id`, `unit_id`,
`type` (exercise type: mcq, translation, scramble), `question_text`, `provided_answer`,
`correct_answer`, `accuracy` (decimal 0–100). Captures both the dynamic question generated
and the student's response, enabling longitudinal tracking.


### 2.2 Relations Among Concepts
The system follows a hierarchical relationship:

- One Language is used in many Courses (as source or target language).
- One Course belongs to one Teacher (User) and contains many Units.
- One Unit belongs to one Course; it contains many Sentences and receives many Submissions.
- One Sentence belongs to one Unit and is related to many Words (**many-to-many** via the
  `sentence_word` pivot table — no intermediate model class is needed).
- One Word belongs to one Language and appears in many Sentences.
- One Submission belongs to one User and one Unit.

### 2.3 Conceptual Model Diagram


```mermaid
erDiagram
    Language ||--o{ Course : "source/target language"
    User ||--o{ Course : "created_by"
    Course ||--o{ Unit : "has"
    Unit ||--o{ Sentence : "has"
    Unit ||--o{ Submission : "tracks"
    Sentence ||--|{ sentence_word : "breaks down into"
    Word ||--|{ sentence_word : "referenced in"
    User ||--o{ Submission : "submits"
```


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

### 3.1 Human-Usable Client: Vue 3 Web Dashboard

A Single Page Application built with Vue 3 (Composition API), Pinia, and Tailwind CSS.
It serves two user types based on role.

**Teacher use of the API:**
A teacher building a "Finnish for Beginners" course would:
1. Authenticate: `POST /api/login` → receives a Sanctum bearer token stored in the browser.
2. Register a Language: `POST /api/languages` with `{name: "Finnish", code: "fi"}`.
3. Create a Course: `POST /api/languages/1/courses` specifying source and target language IDs.
4. Add Units: `POST /api/courses/1/units` for each thematic chapter.
5. Add Sentences: `POST /api/units/1/sentences` with `text_source` and an array of words.
   The API calls LibreTranslate in the background and populates `text_target` and Word
   resources automatically. The teacher reviews and may `PATCH` any word.
6. Manage existing content: `PATCH` and `DELETE` on individual resources.

**Student use of the API:**
1. Browse courses: `GET /api/languages/{id}/courses`, `GET /api/courses/{id}/units`.
2. Study sentences: `GET /api/units/{id}/sentences`.
3. Submit a quiz answer: `POST /api/submissions` — the API scores accuracy server-side.
4. Review history: `GET /api/submissions`.

| Resource | Methods used | Client role |
|---|---|---|
| `/api/languages` | GET | Both |
| `/api/languages/{id}/courses` | GET, POST | Both / Teacher |
| `/api/courses/{id}/units` | GET, POST | Both / Teacher |
| `/api/units/{id}/sentences` | GET, POST | Both / Teacher |
| `/api/sentences/{id}` | PATCH, DELETE | Teacher |
| `/api/words/{id}` | PATCH, DELETE | Teacher |
| `/api/submissions` | GET, POST | Student |
| `/api/login`, `/api/logout` | POST | Both |



### 3.2 Machine-to-Machine Service: LibreTranslate

When a teacher submits a new sentence, the Laravel API automatically calls the LibreTranslate
service running in a separate Docker container. This is a programmatic, machine-to-machine
interaction: no human is involved.

**Why this is a separate service, not inline code:**
Translation requires loading large language model files (~500MB per language pair) into
memory and performing CPU-intensive inference. Running this inside the main PHP API process
would block HTTP responses and compete with request-handling for server resources. By
isolating it as a Docker service, it restarts independently, scales separately, and its
resource consumption does not degrade API response times.

**Interaction flow:**
1. Client → `POST /api/units/{id}/sentences` with `{text_source, words: [...]}`
2. API → `POST http://libretranslate:5000/translate` with `{q, source, target}`
3. LibreTranslate → returns `{translatedText}`
4. API stores sentence with `text_target` and saves associated Words.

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

### Reference API: LibreTranslate

**Documentation:** https://libretranslate.com/docs

LibreTranslate is an open-source, self-hostable machine translation API. It provides:
translation between language pairs, automatic language detection, and listing of supported
languages. Unlike proprietary services (Google Translate, DeepL), it runs entirely
on-premises with no data leaving the server.

**Classification: CRUD REST (Richardson Maturity Level 2), not Pure REST**

| REST Constraint | LibreTranslate |
|---|---|
| Statelessness | ✅ Every request is self-contained. No session state on the server. |
| Addressable resources | ✅ `GET /languages` returns a stable, addressable collection resource. |
| HTTP methods | ⚠️ Only `GET` and `POST` are used. No `PUT`, `PATCH`, or `DELETE`. |
| Resource-oriented URIs | ⚠️ Primary endpoint is `POST /translate` — a verb/action, not a noun. |
| HATEOAS (Level 3) | ❌ No hypermedia links in responses. |

The API uses HTTP as its transport layer and standard status codes (400 for unsupported
language pairs, 429 for rate limiting) — placing it at Richardson Level 2. It does not
qualify as "Pure REST" because its primary interaction model is an RPC call disguised
as an HTTP request: the `/translate` endpoint triggers an action rather than creating or
modifying a named resource. A Level 3 design would return a Translation resource with
links to the source and target Language resources.

**Example client — LibreTranslater Android app (F-Droid):**
On startup, the app calls `GET /languages` to retrieve available language pairs and
populates the source/target pickers. When the user submits text, the app sends
`POST /translate` with `{q: "Hello", source: "en", target: "de"}`. The response
`{translatedText: "Hallo"}` is displayed. HTTP 400 and 429 errors are caught and
presented to the user as informative messages rather than crashes.

### Classification & Documentation: 

We have selected the [LibreTranslate API](https://docs.libretranslate.com/guides/installation/) as a representative API for comparison. LibreTranslate is an open-source machine translation API.

**Classification: We classify this API as a REST-RPC Hybrid.**

While it uses HTTP as a transport layer, it does not achieve the level of "Pure REST" (Level 3 on the Richardson Maturity Model) because it lacks hypermedia controls (HATEOAS). It is primarily a Resource-oriented RPC because its main functionality is centered around an "action" (translating) rather than the manipulation of long-lived stateful resources.

### Justification with Examples:
We analyze the API against the constraints of the REST architectural style:

**Endpoint Structure (Resource vs. Action):** In a Pure REST API, endpoints should represent nouns (resources). LibreTranslate uses `/translate`. In a strict REST sense, "translate" is a verb/action (RPC style). A pure RESTful approach might have looked like `POST /translations` to create a "Translation Resource," but LibreTranslate treats it as a functional call.

**Uniform Interface (Limited):** The API utilizes a limited set of standard HTTP methods. It primarily uses POST for the translation logic and `GET` for fetching supported languages (`GET /languages`). It does not utilize the full suite of HTTP verbs (like `PUT` or `PATCH`) because the data it handles is ephemeral; there is no "resource" stored on the server to update or delete.

**Statelessness:** The API adheres strictly to the REST constraint of statelessness. Every request—such as a `POST` to `/translate`—must contain all the necessary metadata (API key, source text, target language code). The server does not "remember" previous translations from the same user session.

Resource Addressability: The API identifies some stable resources, such as `/languages` or `/frontend/settings`. These are addressable nouns that return the current state of the system's capabilities, following the CRUD REST pattern for read-only data.

### Example Client: LibreTranslater (Android/F-Droid)

A notable client that uses this API is the LibreTranslater Android App (available on F-Droid).

**Functionality:** The app provides a mobile interface for private, self-hosted translations. It allows users to bypass proprietary services like Google Translate by pointing the app to a custom LibreTranslate instance.

* How it interacts: Upon startup, the app performs a `GET /languages` request to synchronize the available language pairs with the local UI. When a user inputs text, the client sends a `POST /translate` request with a JSON payload. The app then parses the JSON response to display the translated string in the UI. The client monitors HTTP status codes (e.g., `400` for unsupported languages or `429` for rate limiting) to provide user feedback.

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

During this deliverable, we utilized AI tools (Gemini) for initial brainstorming and to refine our concept. Also, Claude (Anthropic) was used to improve writing clarity and formatting of this wiki.
The API design decisions, diagrams, and justifications are the team's own work. 

---


# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Wiki Setup & Git Configuration|Muhammad Faizan Tanveer|3.5 hours| 
|System Architecture, Diagrams, Requirement Analysis|Atif Bashir|4 hours| 
|API Design & ROA Documentation|Arshman Tariq|4 hours| 
|Related Work & Requirements Analysis|Muhammad Bilal|3 hours| 
|||| 