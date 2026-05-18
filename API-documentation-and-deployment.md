# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>are going to make the API available for others to use. To that end, they are going to write documentation and deploy the API in a network infrastucture to make it available for others to sue</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Write API documentation</li>
<li>Deploy an API in an infrastucture (either Docker or server)</li>
</ul>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 19 points)</strong>
</summary>

<bloquote>
You can get a maximum of 19 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API documentation

## API Documentation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
<li><em>If you are using an hypermedia type you must provide the profile utilized, including:</em> 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
</ul>

</bloquote>

</details>

---


:pencil2: <em>Put the link to your API documentation here</em>

The live documentation is available at:
https://linguist-api.ddns.net/docs/api#/

---

# Web API deployment

**NOTE: This section might have some changes along the course, please stay tunned to possible modifications. They will be discussed in Discord / Lovelace**


## Deployment architecture
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide an architecture diagram of the system ready for production deployment, including all the different components as well as their connections. 


</bloquote>

</details>

---

:pencil2: *Add your diagram here*

```text
┌─────────────────────────────────────────────┐
                │              Production Server (VM)          │
                │                                              │
Browser/Client    │  ┌─────────────────────────────────────┐    │
────────────────► │  │  Nginx Proxy Manager  (port 80/443) │    │
HTTPS (443)       │  │  - TLS termination (Let's Encrypt)  │    │
│  │  - Reverse proxy                    │    │
│  └────────────────┬────────────────────┘    │
│                   │ HTTP (port 8000)         │
│  ┌────────────────▼────────────────────┐    │
│  │  Laravel App Container              │    │
│  │  - PHP 8.2 + php artisan serve      │    │
│  │  - Port: 8000                       │    │
│  │  - Laravel 11 REST API              │    │
│  │  - Laravel Sanctum (auth)           │    │
│  │  - Spatie Permissions (RBAC)        │    │
│  │  - Filament Admin Panel             │    │
│  └──────┬──────────────┬──────────────┘    │
│         │              │                     │
│  MySQL  │  HTTP        │  Docker Network     │
│  (3306) │  (5000)      │  (linguist_network) │
│  ┌──────▼──┐   ┌──────▼──────────────┐     │
│  │  MySQL  │   │  LibreTranslate      │     │
│  │  8.0    │   │  (port 5000)         │     │
│  │  Data   │   │  en, fi, de, ur      │     │
│  │  Volume │   └─────────────────────┘     │
│  └─────────┘                                │
│                                              │
│  ┌─────────────────────────────────────┐    │
│  │  PhpMyAdmin (port 9000) — dev only   │    │
│  └─────────────────────────────────────┘    │
│                                              │
│  ┌─────────────────────────────────────┐    │
│  │  Supervisor (process monitor)        │    │
│  │  - Monitors: php artisan serve       │    │
│  │  - Monitors: php artisan queue:work  │    │
│  │  - Auto-restarts on crash            │    │
│  └─────────────────────────────────────┘    │
└─────────────────────────────────────────────┘
```

```mermaid
graph TB
    subgraph VM [Production Server VM]
        
        subgraph DN [Docker Network: linguist_network]
            Nginx[Nginx Proxy Manager <br> Port 80/443]
            
            subgraph Laravel_Stack [Laravel Container Context]
                Laravel[Laravel 11 App <br> Port 8000]
                Queue[Background Worker <br> artisan queue:work]
            end
            
            MySQL[(MySQL 8.0 <br> Port 3306)]
            LT[LibreTranslate <br> Port 5000]
            PMA[PhpMyAdmin <br> Port 9000 - dev only]
        end
    end

    Client[Browser / Client] -->|HTTPS 443| Nginx
    Nginx -->|HTTP 8000| Laravel
    Laravel -->|Eloquent| MySQL
    Laravel -->|HTTP /translate| LT
    Laravel -.-> PMA
    Queue -->|Processes Jobs| MySQL
    Queue -->|HTTP /translate| LT
```

All services communicate within an isolated Docker bridge network (`linguist_network`).
Only ports 80, 443 (Nginx), and 81 (Nginx admin) are exposed externally.

---

### Tools description

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
List all components you are using and a description of the role and functionality that this component has in the system. Explain why this component is necessary for and list alternatives. 

</bloquote>

</details>

---

:pencil2: *Add your text here*

| Component | Role | Necessity | Alternatives |
|---|---|---|---|
| **Laravel 11** | PHP backend framework; implements REST API, auth, business logic, ORM | Core — defines the API | Symfony, Lumen |
| **MySQL 8.0** | Relational database storing all resource state | Core — persistent storage | PostgreSQL, MariaDB |
| **Laravel Sanctum** | Token-based API authentication | Core — secures the API | Laravel Passport (OAuth), JWT |
| **Spatie Permission** | Role-based access control (teacher/student) | Core — enforces authorization | Custom middleware |
| **Filament v3** | Admin panel for content management via web GUI | Useful — alternative to API for admin tasks | Nova, custom admin |
| **LibreTranslate** | Self-hosted machine translation service | Core to automation — translates sentences | Google Translate API (costly, not self-hosted) |
| **Nginx Proxy Manager** | Reverse proxy; terminates TLS; routes to Laravel; serves static assets | Required for production HTTPS | Caddy, raw Nginx config |
| **Docker & Compose** | Containerizes all services; ensures reproducible environments | Core — dev/prod parity | Kubernetes (overkill at this scale) |
| **Supervisor** | Process monitor inside the container; restarts `artisan serve` and `queue:work` if they crash | Required for production reliability | systemd, PM2 |
| **PHPUnit** | PHP testing framework; runs Feature and Unit tests | Core — validates API correctness | Pest PHP |
| **PhpMyAdmin** | Web-based MySQL GUI for database inspection | Dev-only convenience | TablePlus, DBeaver |
| **L5-Swagger** | Generates OpenAPI 3.0 docs from PHP annotations | Documentation — enables live API explorer | Scribe, Postman |

---

## Deployment

<details>
<summary>
:computer: Content that must be included in this section
</summary>

<bloquote>
You must deploy the Wep API in environment similar to the one proposed in Exercise 3 and show that is working
&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
<strong>The code repository must contain: </strong>
<ol>
	<li>Scripts needed to setup the environment and deploy the web apit&nbsp;</li>
	<li>Software needed to create and maintain the certificates </li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>List of components that must be installed</li>
			<li>How to setup the environment</li>
			<li>How to deploy the web api into the environment</li>
			<li>How to run the different tests to check that your environment is properly configure</li>
		</ul>
	</li>
</ol>
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or created by AI.</strong>
</bloquote>

</details>

---

:pencil: *Do not need to write anything here. Deploy your API and include all necessary files in the repository*

https://linguist-api.ddns.net/

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 


Claude (Anthropic) was used to help draft and format this wiki section. Gemini was used to resolve issues with Docker and API documentation. All
deployment decisions, configurations, and diagrams reflect the team's actual implementation.

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Core Backend, JWT authentication, api documentation|Atif Bashir|14h| 
|Auxiliary Service, automated word breakdown, LibreTranslate|Muhammad Faizan Tanveer|12h| 
|Deployment, Ngrok setup, dockerization|Muhammad Bilal|15h| 
|Frontend development, UI/UX, documentation, QA|Arshman Tariq|12h| 

