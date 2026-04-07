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
In the current digital landscape, language learning platforms like Duolingo offer rigid, pre-defined curricula that often fails to cater to the specific linguistic needs of minority language speakers (e.g., Urdu speakers learning Finnish). Educators and advanced learners require a programmable way to generate structured, context-rich learning materials from raw, everyday sentences.
Async-Linguist addresses this gap by providing a RESTful API that automates the transition from a simple string of text to a complex pedagogical hierarchy. By integrating automated translation and high-fidelity transcription, the API allows for the dynamic creation of verified vocabulary lists, pronunciation guides, and interactive exercises, effectively "programming" a personalised path to fluency.

### 1.2 System Context
The Async-Linguist is not a standalone application but a distributed system. It serves as the bridge between three distinct layers:
The Database layer: A PostgreSQL database that maintains and stores resources like languages, courses etc.
The Consumer Layer (Human Client): A web-based dashboard where admins build courses and students interact with learning resources.
The Processing Layer (Machine Services): Two specialized auxiliary services running in Docker containers:
LibreTranslate Service: Used for the initial machine translation and tokenization of sentences into discrete words.
Transcription Service (Whisper): Used to convert student voice recordings into text for pronunciation assessment and to generate initial audio resources for vocabulary.

### 1.3 The API as a First-Class Citizen
The system is designed with an API-first approach. While the web app is the primary consumer, the API is designed to be fully addressable by any machine-to-machine client. For instance, an automated script could "feed" the API thousands of sentences via the /sentences endpoint, and the API would coordinate with its auxiliary services to build an entire course library without human intervention. This separation ensures that the business logic (learning paths and user progress) remains independent of the specific translation or transcription technologies used.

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

The API follows a Resource-Oriented Architecture (ROA), where every entity in the language learning hierarchy is an independent, addressable object. This allows clients to navigate the pedagogical structure through unique URIs.

* **Language:** Represents a linguistic system (e.g., Finnish). It stores metadata such as ISO codes and supported phonemes. It serves as the foundational "anchor" for all curriculum data.

* **Course:** A high-level container representing a specific learning path. It maps the relationship between a Source Language and a Target Language, defining the pedagogical direction.

* **Unit:** A thematic grouping of material (e.g., "At the Airport"). It provides context, titles, and difficulty levels, acting as a parent container for specific learning content.

* **Sentence:** The primary unit of study. It contains the raw string of target text and its translated counterpart. Each sentence is a unique resource that can be independently updated or audited.

* **Word:** A discrete linguistic token (lemma). It stores dictionary forms, parts of speech, and phonetic metadata. Words are decoupled from sentences to allow for "Global" dictionary management.

* **Attempt:** A record of user performance. It holds the state of a specific speech interaction, including the file path to the user's audio and the calculated accuracy score returned by the processing microservice.


<img width="1067" height="694" alt="er-diagram-aysnc-linguist_1" src="https://github.com/user-attachments/assets/02f8a341-b195-497c-9efb-b2979f73c3db" />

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

Our project utilizes the[ LibreTranslate API](https://docs.libretranslate.com/guides/installation/) as an auxiliary service. We classify this as partially "Resource-based REST" service.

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