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

The Async-Linguist API is built to be "headless," meaning it serves both rich user interfaces and automated background processors with equal efficiency. Below are the two primary consumers of the ecosystem.


### 3.1 Human-Centric Client: The web Dashboard
This is a modern Single Page Application (SPA) built with Vue.js 3 (Composition API), Pinia for state management, and Tailwind CSS. It serves as a dual-mode interface designed for user engagement and streamlined content management.

**The Content Architect (Teacher):** Provides a "Smart Editor" where teachers can input English sentences and receive real-time, machine-assisted translations and word mappings for verification.

**The Learner (Student):** A dynamic practice hub that consumes API-generated challenges. Instead of static content, it provides an "Infinite Practice" loop where questions are generated on-the-fly to test true comprehension.


#### API Usage:
**Curriculum Management:** The dashboard uses `POST /api/units` and `POST /api/sentences` to build the pedagogical hierarchy. It leverages the **Laravel Sanctum** authentication layer to ensure that only users with the `teacher` role (managed via Spatie) can access these destructive methods.

**Dynamic Practice Engine:** When a student enters "Practice Mode," the client calls `GET /api/units/{id}/practice`. The API responds with a structured JSON object containing a variety of question types (e.g., scramble, mcq, fill-in-the-blank). The Vue client dynamically mounts components based on the `type` field in the response.

**Performance Tracking:** Upon completion of a challenge, the client sends a `POST /api/submissions`. The API validates the answer on the server side and stores the result, which the Vue dashboard then displays in a "Progress Analytics" view.

### 3.2 Machine-to-Machine Service: The "Bulk Ingestor"
We decided to have a separate Node.js/Python script to act as a machine-to-machine client. Its purpose is to automate the populating of courses without human intervention.

**Design Justification: Evolution from External Script to API-Integrated Service** <br />

Initially, the team planned to use a separate external script (Node.js/Python) to handle bulk data. However, during the development of the Laravel-Vue ecosystem, we made the strategic decision to integrate this functionality directly into the Web API as an asynchronous service. Our thought process was driven by three key factors:

**Unified Business Logic:** By moving the ingestor into the API, we ensure that every sentence—whether added by a teacher through the Vue dashboard or via a bulk file upload, passes through the exact same validation and linguistic processing rules. This prevents "data drift" where a script might save data differently than the web app.

**Security and Centralized Auth:** An external script requires its own set of credentials and separate maintenance. By using an API endpoint (`/api/units/{id}/ingest`), the Bulk Ingestor inherits our existing Laravel Sanctum security and Spatie RBAC (Role-Based Access Control) logic, ensuring that only authorized educators can perform mass imports.

**Infrastructure Efficiency:** Utilizing Laravel Queues allows the system to remain responsive. Instead of a script hogging external network bandwidth with thousands of small HTTP requests, a single file upload triggers a localized background process. This is significantly more resource-efficient and easier to monitor through a single server log.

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