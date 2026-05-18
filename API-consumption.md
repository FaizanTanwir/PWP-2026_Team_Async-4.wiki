# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP,  JSP or any other block script language).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, must create an auxiliary service that interacts with your API (and possibly the client). More information in Exercise 4.

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 25 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
:pencil2: *Write here your application description*

---
The AsyncLinguist web client is a **Single Page Application (SPA)** built with
**Vue 3** (Composition API), **Pinia** (state management), **Vue Router**,
and **Tailwind CSS + DaisyUI**. It runs entirely in the browser and communicates
with the AsyncLinguist REST API using **Axios** with bearer token authentication.

**Why this client?** The API is headless by design — it stores data and enforces
business rules, but renders no HTML. The Vue SPA provides a role-aware interface
that makes the API's capabilities accessible to non-technical teachers and students,
while the dynamic quiz generation adds interaction complexity beyond simple API mirroring.

**API resources and methods accessed:**

| API Endpoint | Methods | Used by |
|---|---|---|
| `POST /api/login` | POST | Both |
| `POST /api/register` | POST | Both |
| `POST /api/logout` | POST | Both |
| `GET /api/languages` | GET | Both |
| `POST /api/languages` | POST | Teacher |
| `PATCH /api/languages/{id}` | PATCH | Teacher |
| `DELETE /api/languages/{id}` | DELETE | Teacher |
| `GET /api/languages/{id}/courses` | GET | Both |
| `POST /api/languages/{id}/courses` | POST | Teacher |
| `PATCH /api/courses/{id}` | PATCH | Teacher |
| `DELETE /api/courses/{id}` | DELETE | Teacher |
| `GET /api/courses/{id}/units` | GET | Both |
| `POST /api/courses/{id}/units` | POST | Teacher |
| `PATCH /api/units/{id}` | PATCH | Teacher |
| `DELETE /api/units/{id}` | DELETE | Teacher |
| `GET /api/units/{id}/sentences` | GET | Both |
| `POST /api/units/{id}/sentences` | POST | Teacher |
| `PATCH /api/sentences/{id}` | PATCH | Teacher |
| `DELETE /api/sentences/{id}` | DELETE | Teacher |
| `PATCH /api/words/{id}` | PATCH | Teacher |
| `DELETE /api/words/{id}` | DELETE | Teacher |
| `POST /api/submissions` | POST | Student |
| `GET /api/submissions` | GET | Student |

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---


:pencil2: *Draw your diagram here including a discussion of use cases*

---
AsyncLinguist Web Client — Use Cases
```text
[Teacher]
├── Register / Login
├── Manage Languages (Create, View, Edit, Delete)
├── Manage Courses (Create under language, Edit, Delete)
├── Manage Units (Create under course, Edit, Delete)
├── Manage Sentences (Create with auto-translation, Edit, Delete)
└── Manage Words (Edit translation/lemma, Delete)
[Student]
├── Register / Login
├── Browse available Languages and Courses
├── Browse Units in a Course
├── Take Quiz (receive sentences, submit answers)
└── View Submission History and Accuracy Scores
[Both]
└── Logout
```

**API resources per use case:**

| Use Case | API Resource(s) | Methods |
|---|---|---|
| Create Course | `/api/languages/{id}/courses` | POST |
| Take Quiz | `/api/units/{id}/sentences`, `/api/submissions` | GET, POST |
| View History | `/api/submissions` | GET |
| Manage Words | `/api/words/{id}` | PATCH, DELETE |

## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://zapier.com/blog/best-wireframe-tools/">https://zapier.com/blog/best-wireframe-tools/</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---
The client layouts were wireframed on FIGMA:

**AuthLayout** (unauthenticated) — centered card on a minimal background:
<img  width="80%" alt="image" src="https://github.com/user-attachments/assets/daf0da06-818a-44f6-91ed-7e411b61de80" />

**DashboardLayout** (authenticated) — sidebar + main content area:

**Admin Layout** 

<img width="80%"  alt="image" src="https://github.com/user-attachments/assets/2a78ea18-246d-4cc6-b267-053b708afef9" />

**Teacher Layout** 
<br><br>
<img width="80%" alt="image" src="https://github.com/user-attachments/assets/fe7649ad-26aa-478f-8e83-8771d99419a1" />
<img width="80%" alt="image" src="https://github.com/user-attachments/assets/b11592f9-e5bb-40ae-8765-2f56d96b1575" />
<img width="80%" alt="image" src="https://github.com/user-attachments/assets/e13b52ec-31bf-4eea-ba3f-6b39f73aa253" />
<img width="80%" alt="image" src="https://github.com/user-attachments/assets/489bddb9-d931-4813-8745-3cd1814623f5" />

**Student Layout**
<br><br>
<img width="80%" alt="image" src="https://github.com/user-attachments/assets/8c552feb-8e2e-4729-9050-83cb32c46601" />
<img width="80%" alt="image" src="https://github.com/user-attachments/assets/2ce9233b-0948-465a-ab35-b4e58075a017" />
<img width="80%" alt="image" src="https://github.com/user-attachments/assets/d29e711f-6964-4dc3-8572-0109f1ba3869" />
<img width="80%" alt="image" src="https://github.com/user-attachments/assets/ddb54832-cbe0-4a73-9f97-1d3cbccb1339" />



---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (show the possible screens that you can access from one specific screen, that is a hierarchy of screens)

</bloquote>

</details>

---
**General Screenflow:**
```text
/login ──────────────────────────────────────────────► /register
│
▼ (on success)
/dashboard
│
├──► /courses ──► /courses/:id/units ──► /units/:id/sentences
│         │               │                      │
│    [Teacher:        [Teacher:             [Teacher:
│     CRUD]            CRUD]                 CRUD words]
│                        │
│                        ▼
│               /quiz/:unitId ──► (submit answers) ──► /submissions
│
└──► /about
```

**Admin Screenflow:**
<br><br>
<img width="111" height="301" alt="Admin Diagram" src="https://github.com/user-attachments/assets/825b871b-9ecf-42f8-b810-29b317248668" />
<br><br>
**Student/Teacher Screenflow:**
<br><br>
<img width="521" height="782" alt="Screen Workflow" src="https://github.com/user-attachments/assets/6666b8b8-b757-4c41-bcb8-a286913ae6b0" />


## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

:pencil2: *Implement your client and include a few screenshots of the final version of the client to show that meets the requirements*

---
### Client Features and Complexity

Beyond direct API mapping, the client adds/allows:

**Asynchronous Bulk File Upload**: Teachers can upload sentences in bulk, i.e. a plain .txt file containing newline-delimited sentences (one per line), to bypass manual data entry. Upon upload, the client immediately receives a non-blocking 202 Accepted response with a toast notification, allowing the teacher to continue using the application without waiting. On the backend, the payload is pushed to a dedicated Laravel queue job (ProcessBulkUploadJob) handled sequentially by an asynchronous queue worker (artisan queue:work). This architecture eliminates client-side wait times, prevents server timeouts, and insulates the system from resource spikes during heavy file I/O operations.

**Pinia Quiz Store** (`stores/quiz.js`): Manages quiz session state entirely client-side —
tracks current question index, accumulates submission results, and computes running average
accuracy, and determines completion — without additional API calls between questions.

**Role-Based UI**: Teacher-only create/edit/delete controls are conditionally rendered
using the `getRole` computed property from the auth store. Students see a clean read-only
view; teachers see action buttons and forms. This logic is entirely client-side.

**Axios Interceptor** (`utils/api.js`): Automatically attaches `Authorization: Bearer`
headers to every request. A response interceptor handles `401 Unauthorized` responses
by triggering logout and redirecting to login — preventing the user from being stuck
in a broken authenticated state.

**Persistent Sessions**: Auth token and user object are stored in `localStorage`,
surviving page refreshes. The app restores session state on load, so users do not
need to log in again after closing the tab.

**Toast Notifications**: `vue-toastification` provides non-intrusive feedback for
all API operations (success on create/delete, error on failure with the API's error message).

**DaisyUI Theming**: Supports `corporate` (light) and `business` (dark) themes.
The theme is set via `data-theme` on the `<html>` element, making it trivially switchable.

### Error Handling

| Scenario | Client behavior |
|---|---|
| 401 Unauthorized | Axios interceptor logs out user and redirects to `/login` |
| 403 Forbidden | Toast notification: "You don't have permission to do this." |
| 404 Not Found | Toast notification with API error message |
| 422 Validation Error | Form displays per-field error messages from `errors` response body |
| Network error | Toast notification: "Connection failed. Check your network." |
| Empty states | Views display "No items yet" prompts rather than blank screens |

### Setup and Running the Client

```bash
cd frontend

# Install dependencies
npm install

# Configure API URL
cp .env.sample .env
# Edit .env: VITE_API_BASE_URL=http://localhost:8000/api

# Run development server
npm run dev
# Client available at http://localhost:5173

# Build for production
npm run build
```

**Dependencies:** Vue 3, Vite, Pinia, Vue Router, Axios, Tailwind CSS v4, DaisyUI v5,
Lucide Vue Next (icons), Day.js (date formatting), Vue Toastification.

### Client Visuals
The actual frontend deployed, as per the wireframes, can also be seen here:

**Admin Layout:**

<img src="https://github.com/user-attachments/assets/814b5ba3-3f0a-4ac5-a951-5e1fc0890b38" alt="4_login" width="80%" />

<img src="https://github.com/user-attachments/assets/2abea33f-a717-439f-a8ff-8b868a37f47d" alt="1_dashboard" width="80%" />

<img src="https://github.com/user-attachments/assets/b1be25d9-b8e5-4377-a7f5-d11957df60ca" alt="2_users" width="80%" />

<img src="https://github.com/user-attachments/assets/d39ee8ee-5b31-4514-90ab-d9c24562b183" alt="3_userrole" width="80%" />

<img src="https://github.com/user-attachments/assets/74cb2d7c-24cd-4008-bfab-cc41681b2131" alt="5_documentation" width="80%" />

**Teacher Layout:**
<br><br>
<img  width="80%" alt="image" src="https://github.com/user-attachments/assets/195d6c11-570f-4c80-bc50-bbe1c60ab051" />
<img  width="80%" alt="image" src="https://github.com/user-attachments/assets/e7d2befc-4729-430c-aa26-92e2505d2706" />
<img  width="80%" alt="image" src="https://github.com/user-attachments/assets/3d480923-14ec-465c-b21a-80aa645f0417" />
<img  width="80%" alt="image" src="https://github.com/user-attachments/assets/5db94a36-5423-470b-a71e-07b574c5ce6b" />
<img  width="80%" alt="image" src="https://github.com/user-attachments/assets/646c7581-bc74-495b-bcc6-195ef82835b5" />
<img  width="80%" alt="image" src="https://github.com/user-attachments/assets/6577ad58-74a5-42bb-aa81-4c7fb17fe119" />
<img  width="80%" alt="image" src="https://github.com/user-attachments/assets/6c1a6178-d5e0-4a73-9b66-b5a6a59410e7" />
<img  width="80%" alt="image" src="https://github.com/user-attachments/assets/a22012ee-a8a7-47d7-8ee9-ea2b665ec4fc" />

**Student Layout:**
<br><br>
<img width="80%"  alt="image" src="https://github.com/user-attachments/assets/c45224fa-402a-4aee-a1f3-8a4db2b0adea" />
<img width="80%"  alt="image" src="https://github.com/user-attachments/assets/5edaa9c5-0e0d-434c-9669-577e9c859949" />
<img width="80%"  alt="image" src="https://github.com/user-attachments/assets/44a4783e-0d3a-4e3d-aaf6-9e3f140f9e7a" />


# Auxiliary Service

## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 


</bloquote>

</details>

---

:pencil2: *Write your description here*

---
LibreTranslate is our auxiliary service, which runs as a Docker container within the same Docker
network (`linguist_network`) as the Laravel API. The Laravel `TranslationService` class encapsulates all
communication with it, so no controller has direct knowledge of LibreTranslate.

### Idea and Justification

**What it does:** LibreTranslate is a self-hosted, open-source machine translation
service. In AsyncLinguist, it automatically translates the `text_source` of a sentence
to `text_target` and assists in populating vocabulary words when a teacher creates
new content.

**Why a separate service (not inline in the API)?**

Performing translation inside the Laravel HTTP request cycle would be problematic for three reasons:

1. **Resource contention:** Translation requires loading neural network model files (400–700 MB
   per language pair) into memory and performing CPU-bound matrix operations. Running this
   inside the PHP process that serves API requests would starve concurrent requests of CPU
   and memory, directly degrading API response times.

2. **Language model lifecycle:** Translation models need to be loaded once and kept warm.
   A PHP web request has no persistent state between requests — each request would need to
   reload models from disk, making translation 10-20× slower. A dedicated long-running service
   keeps models in memory indefinitely.

3. **Independent scaling and failure isolation:** If LibreTranslate becomes slow or crashes,
   the API continues to function — sentence creation simply falls back to accepting a
   manually provided `text_target`. If translation were inline, a LibreTranslate failure
   would cause all sentence creation requests to fail.

**Pre-loaded language pairs** (configured in `docker-compose.yml`):
`LT_LOAD_ONLY=en,fi,ur,de` — English, Finnish, Urdu, German.

**Integration point:** When `POST /api/units/{unit}/sentences` is received:
1. The controller delegates to `TranslationService::translate(text, sourceLang, targetLang)`.
2. The service dispatches a queued Job (`TranslateSentenceJob`) to avoid blocking the HTTP response.
3. The job calls `POST http://libretranslate:5000/translate` with the sentence text.
4. On success, the job updates the sentence record's `text_target` and creates linked Word resources.
5. The teacher's client receives the created sentence immediately; the translation populates
   asynchronously within seconds.


### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

:pencil2: *Put your diagram here*

---
All communication between Laravel and LibreTranslate uses HTTP over the internal
Docker bridge network (`linguist_network`). LibreTranslate is not exposed on any
external port in production.

```mermaid
sequenceDiagram
    autonumber
    actor User as Vue 3 Client (Browser)
    participant API as Laravel API (Port 8000)
    participant DB as MySQL DB (Port 3306)
    participant Queue as Queue Worker
    participant LT as LibreTranslate (Port 5000)

    User->>API: POST /api/units/{id}/sentences (Bearer Token)
    API->>DB: Save initial sentence metadata
    API->>Queue: Dispatch translation Job
    API-->>User: 202 Accepted (Response to client)
    
    Note over Queue,LT: Asynchronous Processing
    Queue->>LT: POST /translate (Internal HTTP)
    LT-->>Queue: Return {translatedText: "..."}
    Queue->>DB: Update DB with translations + lemmas
```


## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---
### LibreTranslate API Design

LibreTranslate exposes a REST-style HTTP API. Below are the endpoints used by AsyncLinguist:

**`POST /translate`** — Translate text between language pairs.

Request:
```json
{
  "q": "I am very hungry",
  "source": "en",
  "target": "fi",
  "format": "text"
}
```

Response `200 OK`:
```json
{
  "translatedText": "Minulla on erittäin nälkä"
}
```

Response `400 Bad Request` (unsupported language pair):
```json
{
  "error": "Language not supported"
}
```

**`GET /languages`** — List supported language pairs.

Response `200 OK`:
```json
[
  { "code": "en", "name": "English" },
  { "code": "fi", "name": "Finnish" },
  { "code": "de", "name": "German" },
  { "code": "ur", "name": "Urdu" }
]
```

**Classification:** LibreTranslate is a **CRUD REST / RPC Hybrid** at Richardson Level 2.
`POST /translate` is verb-oriented (RPC-style). `GET /languages` is a proper resource endpoint.
There are no `PATCH`/`DELETE` operations because translations are stateless computations,
not persistent resources. No HATEOAS links are present.

We use LibreTranslate purely as a computation service — we send text and receive a translation. We do not need to
update or delete translations (we store and manage the results ourselves in the Laravel
database). The stateless RPC-style interface is appropriate for this auxiliary role.

### Laravel TranslationService (Code Structure)

The auxiliary service integration is encapsulated in `app/Services/TranslationService.php`:

```php
/**
 * TranslationService
 *
 * Encapsulates HTTP communication with the LibreTranslate auxiliary service.
 * Called from queued jobs to avoid blocking HTTP request handling.
 *
 * @param string $text - Source text to translate
 * @param string $sourceLang - ISO 639-1 code of source language (e.g., "en")
 * @param string $targetLang - ISO 639-1 code of target language (e.g., "fi")
 * @return string - Translated text
 * @throws \Illuminate\Http\Client\RequestException - On HTTP failure or timeout
 */
public function translate(string $text, string $sourceLang, string $targetLang): string
{
    $response = Http::timeout(30)->post(
        config('services.libretranslate.url') . '/translate',
        [
            'q'      => $text,
            'source' => $sourceLang,
            'target' => $targetLang,
            'format' => 'text',
        ]
    );

    $response->throw(); // Throws on 4xx/5xx
    
    return $response->json('translatedText');
}
```

This structure means: controllers never know LibreTranslate exists; the URL is
configurable via `config/services.php`; timeouts are explicit; errors propagate
cleanly as exceptions that the queue worker can retry.

### Setup and Running the Auxiliary Service

LibreTranslate starts automatically with `docker compose up`. No additional configuration
is required for local development.

```bash
# Start all services including LibreTranslate
cd laravel-api
docker compose up -d

# Verify LibreTranslate is running
curl http://localhost:5000/languages

# Test translation directly
curl -X POST http://localhost:5000/translate \
  -H "Content-Type: application/json" \
  -d '{"q": "Hello", "source": "en", "target": "de", "format": "text"}'
# Expected: {"translatedText": "Hallo"}
```

**Note:** First startup downloads ~500MB of language model files per language pair.
Allow 5–10 minutes for initial model loading before LibreTranslate is ready to
serve requests.

**Production:** LibreTranslate runs inside the Docker network and is not exposed
externally. The `LT_LOAD_ONLY=en,fi,ur,de` environment variable restricts memory usage
to only the required language pairs.

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---
Claude (Anthropic) was used to help write, structure, and format this wiki section.
Implementation code, architectural decisions, and tool choices are the team's own work. Gemini is used for code cleaning and debugging issues mainly related to CORS as API and frontend are deployed on different servers. It was also used for debugging docker container issues on VPS.

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Frontend UI/UX & Documentation: Vue 3 component architecture, Tailwind/DaisyUI styling, Wireframes, and the Screen Workflow diagrams.|Arshman Tariq|14h| 
|Client logic & State Architecture: Integrated Pinia stores with the API, implemented Error Handling, and handled "Complexity/Features" (e.g., File parsing logic).|Atif Bashir|9h| 
|Cloud Infrastructure & Deployment: Production VPS setup, Docker restart policies, SSL management via NPM, and frontend deployment on Render.|Muhammad Bilal|12h| 
|Auxiliary Service Orchestration: Developed the Laravel-to-LibreTranslate bridge, background job logic for word breakdowns, improving documentation of previous deliverables, and the Communication Diagram.|Muhammad Faizan Tanveer|9h| 
|||| 