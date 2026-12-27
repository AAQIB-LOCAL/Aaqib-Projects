# Aaqib Projects

A curated portfolio of software projects built by **Aaqibhafeezkhan**, showcasing practical engineering across backend services, frontend platforms, microfrontend architecture, progressive web apps, civic data, and mobile development.

The projects are presented as working codebases rather than isolated technology demos. Each entry links to its source repository and highlights the problem space, architecture, core capabilities, technology choices, and ways to explore the implementation.

**Focus areas:** Java and Spring Boot · React and TypeScript · Microfrontends · AI-assisted operations · Security analytics · Progressive Web Apps · Mobile engineering · Fleet and workforce applications · Developer tooling

<p align="center">
  <a href="https://github.com/Aaqibhafeezkhan">
    <img src="https://img.shields.io/badge/GitHub-Aaqibhafeezkhan-181717?style=for-the-badge&logo=github" alt="GitHub profile" />
  </a>
  <a href="https://github.com/AAQIB-LOCAL/Aaqib-OSS-Contributions">
    <img src="https://img.shields.io/badge/Explore-Open_Source_Contributions-2F6FEB?style=for-the-badge&logo=github&logoColor=white" alt="Open-source contributions" />
  </a>
</p>

## Core 15 repositories

These are the **15 designated Core repositories** under the personal GitHub account `Aaqibhafeezkhan`. This is the current Core 15 set and is kept separate from other personal projects and organisation-owned projects. The Core count does not include forks or repositories in an organisation.

| Project | Category | Repository |
|---|---|---|
| DeHTML | Developer tooling | [DeHTML](https://github.com/Aaqibhafeezkhan/DeHTML) |
| GameVault | Browser games | [GameVault](https://github.com/Aaqibhafeezkhan/GameVault) |
| NoCodeComments | Developer tooling | [NoCodeComments](https://github.com/Aaqibhafeezkhan/NoCodeComments) |
| DeenTime | Islamic PWA | [DeenTime](https://github.com/Aaqibhafeezkhan/DeenTime) |
| OpenNewsGrid | News aggregation | [OpenNewsGrid](https://github.com/Aaqibhafeezkhan/OpenNewsGrid) |
| pedant | AI instruction linting | [pedant](https://github.com/Aaqibhafeezkhan/pedant) |
| polyglot-utilities-toolkit | Cross-language utilities | [polyglot-utilities-toolkit](https://github.com/Aaqibhafeezkhan/polyglot-utilities-toolkit) |
| Books API | Backend service | [Books-API](https://github.com/Aaqibhafeezkhan/Books-API) |
| CSS Animation Studio | Creative developer tool | [CSS-Animation-Studio](https://github.com/Aaqibhafeezkhan/CSS-Animation-Studio) |
| Form Components Builder | Developer tooling | [Form-Components-Builder](https://github.com/Aaqibhafeezkhan/Form-Components-Builder) |
| AI Benchmark | AI evaluation | [AI-Benchmark](https://github.com/Aaqibhafeezkhan/AI-Benchmark) |
| CMS Microfrontend | Frontend architecture | [CMS-Microfrontend](https://github.com/Aaqibhafeezkhan/CMS-Microfrontend) |
| skillself | Agent skills | [skillself](https://github.com/Aaqibhafeezkhan/skillself) |
| Curriculum Vitae Forge | Productivity application | [Curriculum-Vitae-Forge](https://github.com/Aaqibhafeezkhan/Curriculum-Vitae-Forge) |
| SecureAuth | Android security | [SecureAuth](https://github.com/Aaqibhafeezkhan/SecureAuth) |

### Core 15 project details

#### DeHTML Studio

**A browser-based toolkit for working with HTML and related web code.**

[Source repository](https://github.com/Aaqibhafeezkhan/DeHTML) · [Live application](https://aaqibhafeezkhan.github.io/DeHTML/)

DeHTML brings common markup and text tasks into one React application, with separate tools for transformation, comparison, formatting and preview.

**Tools**
- **Strip Tags:** Extract readable text from pasted HTML and show character, word and line counts.
- **Encode / Decode:** Convert text to HTML entities and decode entities or markup.
- **Diff Viewer:** Compare two text inputs line by line, identifying unchanged, removed and added lines.
- **Formatter:** Indent pasted HTML to make its structure easier to inspect.
- **Minifier:** Apply lightweight HTML, CSS or JavaScript text transformations.
- **Previewer:** Render pasted HTML, CSS and JavaScript in a sandboxed iframe.

**Technology and design**
- React and Vite.
- Browser DOM APIs for HTML-related operations.
- Lightweight text transformations for formatting and minification.
- Sandboxed iframe preview.
- GitHub Pages deployment.

**Engineering focus:** Focused developer utilities, interactive browser tooling, text processing and safe isolation of preview content.

**Limitations:** The formatter and minifier are intentionally lightweight rather than full standards-compliant parsers. Previewed scripts execute in a sandboxed iframe, so the previewer is not a sanitizer or security boundary for untrusted content.

**Explore:** [Live application](https://aaqibhafeezkhan.github.io/DeHTML/) · [Source code](https://github.com/Aaqibhafeezkhan/DeHTML)

#### DeenTime

**A local-first Islamic PWA for prayer times and everyday worship utilities.**

[Source repository](https://github.com/Aaqibhafeezkhan/DeenTime) · [Live application](https://aaqibhafeezkhan.github.io/DeenTime/)

DeenTime brings prayer-time calculations and everyday Islamic utilities into an installable browser application. It runs without an account or application backend and keeps user settings and personal state in browser storage.

**Capabilities**
- Calculate prayer times using multiple methods and Standard or Hanafi Asr settings.
- Configure location and IANA timezone explicitly.
- Show the next prayer and a second-by-second countdown.
- Display Qibla direction with progressive device-compass support.
- Browse Gregorian and Hijri calendar views.
- Use a digital Tasbih with locally persisted state and selectable dhikr.
- Browse searchable content for the 99 Names of Allah.
- Install the PWA and use its cached application shell offline.

**Technology and design**
- Framework-free JavaScript, HTML and CSS.
- Bundled PrayTimes.js calculation engine.
- Service Worker and versioned cache lifecycle.
- Browser local storage for settings and Tasbih state.
- Static GitHub Pages deployment.

**Privacy and operational behavior**
- No account, analytics service or application backend is required.
- Location permission is requested only after the user chooses location detection.
- Coordinates are not sent to a reverse-geocoding service.
- Geolocation, notifications and device-compass access are optional browser capabilities.

**Engineering focus:** Deterministic calculation inputs, timezone-aware date handling, local-first design, offline caching, accessibility and progressive browser capabilities.

**Explore:** [Live application](https://aaqibhafeezkhan.github.io/DeenTime/) · [Testing guide](https://github.com/Aaqibhafeezkhan/DeenTime/blob/main/TESTING.md) · [Source code](https://github.com/Aaqibhafeezkhan/DeenTime)

#### NoCodeComments
A browser-first source-code comment remover. Its lexical scanner protects comment-like text inside supported strings, template literals and regular expressions, preserves line breaks in removed multiline comments, and supports local-file processing without uploading source code.

**Stack:** JavaScript, HTML, CSS, Node.js test runner.

[Source](https://github.com/Aaqibhafeezkhan/NoCodeComments) · [Live app](https://aaqibhafeezkhan.github.io/NoCodeComments/)

#### OpenNewsGrid
A global news aggregation application combining RSS feeds, NewsAPI and GNews integrations. It includes regional browsing, category pages, full-text search, filters, duplicate-story handling, and responsive article views.

**Stack:** Next.js 15, TypeScript, Tailwind CSS, RSS and news APIs.

[Source](https://github.com/Aaqibhafeezkhan/OpenNewsGrid) · [Live app](https://open-news-grid.vercel.app/)

#### Polyglot Utilities Toolkit
A capability-first collection of small reusable utilities with language-specific implementations. It groups common collection, string, number, date and validation helpers, and includes a cross-language test matrix rather than assuming every utility exists in every language.

**Stack:** TypeScript, JavaScript, Python, C++, Java, Go, Rust, C#, Kotlin.

[Source](https://github.com/Aaqibhafeezkhan/polyglot-utilities-toolkit)

#### Books API

**A Spring Boot service for book discovery through the Open Library API.**

[Source repository](https://github.com/Aaqibhafeezkhan/Books-API)

Books API provides a focused REST interface over Open Library search. It supports general discovery and structured filtering, with pagination and in-process caching to avoid repeating identical upstream requests.

**Capabilities**
- Search books by title, author, subject or ISBN.
- Paginate search results with configurable page and size parameters.
- Cache responses with Caffeine using configurable TTL and maximum size.
- Explore the API through OpenAPI documentation and Swagger UI.
- Run the service locally or in a container using the supplied Dockerfile.

**Technology and design**
- Java 17 and Spring Boot 3.
- Open Library API integration.
- Caffeine in-process cache with configurable limits.
- OpenAPI 3 documentation.
- Multi-stage Docker build.

**Engineering focus:** REST API design, external-service integration, query filtering, pagination, caching strategy and containerized delivery.

**Explore:** [README and API examples](https://github.com/Aaqibhafeezkhan/Books-API#readme) · [Source code](https://github.com/Aaqibhafeezkhan/Books-API)

#### CSS Animation Studio
A progressive web app for browsing a curated animation library and building custom CSS keyframes. It includes search and filters, animation previews, a visual builder, side-by-side comparisons, favorites, playlists, CSS import/export and offline-capable installation.

**Stack:** React, JavaScript, CSS, Vite, PWA.

[Source](https://github.com/Aaqibhafeezkhan/CSS-Animation-Studio)

#### Form Components Builder
A browser-based drag-and-drop form designer. It provides a component palette, canvas reordering, field properties, validation rules, conditional visibility, multi-step forms, themes, preview mode, templates, and exports to JSON Schema, standalone HTML and React JSX.

**Stack:** HTML5, CSS3, JavaScript.

[Source](https://github.com/Aaqibhafeezkhan/Form-Components-Builder) · [Live app](https://aaqibhafeezkhan.github.io/Form-Components-Builder/)

#### AI Benchmark
A Next.js workspace for side-by-side LLM comparison. It supports mock runs for offline UI experimentation, provider-backed responses where credentials are supplied, streamed output, manual scoring, runnable prompt cases, and a LiveBench leaderboard view. The repository distinguishes exploratory comparisons from versioned benchmark records and does not claim that live-provider results are scientifically reproducible.

**Stack:** Next.js, TypeScript, React.

[Source](https://github.com/Aaqibhafeezkhan/AI-Benchmark) · [Live app](https://aaqib-hafeez-khan-in.github.io/AI-Benchmark/)

#### CMS Microfrontend Platform

**A multi-framework CMS composed from independently developed frontend applications.**

[Source repository](https://github.com/Aaqibhafeezkhan/CMS-Microfrontend)

The platform demonstrates how applications built with different frontend frameworks can coexist within one product. A single-spa shell coordinates application lifecycles and routes, while SystemJS and import maps resolve the modules at runtime.

**Architecture**

| Module | Framework | Responsibility |
|---|---|---|
| Root orchestration | TypeScript, single-spa | Shell, routing and runtime composition |
| Authentication | Angular 11 | Authentication experience and role contract |
| Editorial | React 17, TypeScript | Article creation, editing and publishing workflow |
| Collaboration | Svelte 3, TypeScript | Team collaboration and activity interface |
| Media | Vue 2.6, TypeScript | Media library and asset-management interface |

**Capabilities**
- Compose Angular, React, Svelte and Vue applications in one CMS experience.
- Register and mount applications through single-spa lifecycle functions.
- Resolve microfrontend bundles using SystemJS and import maps.
- Keep module builds and development servers independent.
- Demonstrate shared session state, protected routes and role-based permission contracts.
- Bundle independently built modules for the platform deployment setup.

**Technology and design**
- single-spa and single-spa-layout.
- SystemJS and import maps.
- Angular, React, Svelte and Vue.
- TypeScript, Webpack and framework-specific build tooling.

**Engineering focus:** Microfrontend boundaries, runtime module loading, framework interoperability, application lifecycle management, routing and cross-module contracts.

**Important scope note:** The repository documents a client-side demonstration architecture. Its browser-side session and authorization model should not be treated as production-grade server-side security.

**Explore:** [Architecture and setup guide](https://github.com/Aaqibhafeezkhan/CMS-Microfrontend#readme) · [Source code](https://github.com/Aaqibhafeezkhan/CMS-Microfrontend)

#### GameVault
A browser arcade that brings together more than 50 playable arcade, puzzle, card, word, reflex and strategy games. Game components are loaded within a shared React interface, with browser storage used for supported high scores and saved state.

**Stack:** React, JavaScript, Vite, Styled Components.

[Source](https://github.com/Aaqibhafeezkhan/GameVault) · [Live app](https://arcadegame-vault.vercel.app/)

#### pedant

A zero-runtime-dependency CLI and TypeScript library that lints AI-agent instruction files and prompts. It detects unfinished placeholders, contradictory or vague directions, structural problems and accidental secrets in Markdown instructions. It includes a rule registry, CLI, embeddable TypeScript library and contributor tooling.

**Project status:** Source version 0.1.0. The first npm publication and GitHub release are manual maintainer steps; the README documents running it from a source checkout until publication.

**Stack:** TypeScript, Node.js.

[Source](https://github.com/Aaqibhafeezkhan/pedant)

#### skillself

A collection of 16 practical agent skills for software engineering, covering code review, API design, security, scaffolding, testing, DevOps and incident response. Each skill follows the open Agent Skills folder format and includes activation tests, realistic example input and exact example output, plus specialist references or deterministic scripts where needed. The repository provides installers for OpenAI Codex and Claude Code.

**Stack:** Python, Agent Skills format, OpenAI Codex, Claude Code.

[Source](https://github.com/Aaqibhafeezkhan/skillself)

#### Curriculum Vitae Forge
A browser-based resume builder with a drag-and-drop section toolbox, inline editing, 10 section types and six pre-built templates. It also includes version history, a command palette, rule-based text suggestions, undo/redo, JSON import/export, live style controls, auto-save, session restore and keyboard navigation. PDF export and a print stylesheet support sharing the finished resume.

**Stack:** HTML5, JavaScript (ES2022), CSS custom properties, html2pdf.js, localStorage.

[Source](https://github.com/Aaqibhafeezkhan/Curriculum-Vitae-Forge) · [Live app](https://curriculum-vitae-forge.vercel.app/)

#### SecureAuth
An offline Android authenticator for one TOTP account. It accepts a manually entered Base32 secret and generates six-digit HMAC-SHA1 codes on 30-second time steps. The secret is encrypted with AES-GCM using an Android Keystore key and stored in app-private SharedPreferences. Deleting the account clears the stored ciphertext and deletes the Keystore key. The app has no backend, network access, account sync or cloud storage.

**Security and tests:** JVM tests cover RFC 4226 and RFC 6238 vectors, Base32 normalization and input validation. Instrumented tests cover encrypted-storage lifecycle and detection of modified ciphertext.

**Limitations:** One account is supported; QR and otpauth URI import, biometric gating, backup and recovery are not included. The documented build uses Gradle 6.5, Android Gradle Plugin 4.1.1, Android SDK 30 and Java 8 bytecode.

**Stack:** Java, Android, Gradle, Android Keystore, SharedPreferences.

[Source](https://github.com/Aaqibhafeezkhan/SecureAuth)

## Other personal-account projects

These projects are also under `Aaqibhafeezkhan`, but they are **not part of the Core 15**. Treat them as the separate personal-project pipeline and possible future Core candidates. They only become Core repositories when explicitly promoted into the Core 15 list.

| Project | Category | Repository |
|---|---|---|
| Incident Copilot Dashboard | AI-assisted IT operations | [Incident-Copilot-Dashboard](https://github.com/Aaqibhafeezkhan/Incident-Copilot-Dashboard) |
| Indian Parliament Explorer | Civic data | [IndianParliamentInfographic](https://github.com/Aaqibhafeezkhan/IndianParliamentInfographic) |
| India Civic Pulse | Civic information | [India-Civic-Pulse](https://github.com/Aaqibhafeezkhan/India-Civic-Pulse) |
| Pollinations AI Chat Platform | AI application | [Streamlit-Pollination-Chatbot](https://github.com/Aaqibhafeezkhan/Streamlit-Pollination-Chatbot) |
| i18n Missing Translations Detector | Developer tooling | [i18n-Translations-missing-script](https://github.com/Aaqibhafeezkhan/i18n-Translations-missing-script) |
| Evergreen Countdown | Developer utility | [Evergreen-Countdown](https://github.com/Aaqibhafeezkhan/Evergreen-Countdown) |
| Clipper | Image utility | [Clipper](https://github.com/Aaqibhafeezkhan/Clipper) |
| Image Picker | Android library | [Image-picker](https://github.com/Aaqibhafeezkhan/Image-picker) |
| Privacy Permitter | Browser security utility | [Privacy-Permitter](https://github.com/Aaqibhafeezkhan/Privacy-Permitter) |
| ForkSync | Developer workflow automation | [ForkSync](https://github.com/Aaqibhafeezkhan/ForkSync) |
| Script Scheduler | Automation tool | [Script-Scheduler](https://github.com/Aaqibhafeezkhan/Script-Scheduler) |
| Anti-Doomscroll Journal | Mobile application | [Anti-Doomscroll-SDK](https://github.com/Aaqibhafeezkhan/Anti-Doomscroll-SDK) |
| Tactical XI - World Cup | Sports application | [Tactical-XI-World-Cup](https://github.com/Aaqibhafeezkhan/Tactical-XI-World-Cup) |
| MicrobloggingApp | Full-stack application | [MicrobloggingApp](https://github.com/Aaqibhafeezkhan/MicrobloggingApp) |
| CoreQA | Community application | [CoreQA](https://github.com/Aaqibhafeezkhan/CoreQA) |
| Invisibility Cloak | Computer vision demo | [invisibility-cloak](https://github.com/Aaqibhafeezkhan/invisibility-cloak) |
| MyTechAccounts | Personal developer hub | [MyTechAccounts](https://github.com/Aaqibhafeezkhan/MyTechAccounts) |
| Simple Resume Builder | Productivity application | [SimpleResumeBuilder](https://github.com/Aaqibhafeezkhan/SimpleResumeBuilder) |
| LogPulse | Security log analysis | [Log-Pulse](https://github.com/Aaqibhafeezkhan/Log-Pulse) |
| FreeCodeCamp Projects | Learning collection | [FreeCodeCampProjects](https://github.com/Aaqibhafeezkhan/FreeCodeCampProjects) |
| Bunch of Clones | Learning collection | [Bunch-of-clones](https://github.com/Aaqibhafeezkhan/Bunch-of-clones) |
| React Redux Starter | Starter template | [react-redux-starter](https://github.com/Aaqibhafeezkhan/react-redux-starter) |
| React.js Interview Epic | Technical reference | [ReactJs-Interview-Epic](https://github.com/Aaqibhafeezkhan/ReactJs-Interview-Epic) |
| Spring Boot Interview Epic | Technical reference | [Spring-Boot-Interview-Epic](https://github.com/Aaqibhafeezkhan/Spring-Boot-Interview-Epic) |

### AI, data and civic technology

#### Incident Copilot Dashboard
An incident-operations workspace with a searchable incident queue, service-impact context, timelines, runbook retrieval and an AI-assisted investigation flow. It produces structured summaries, root-cause hypotheses, confidence estimates, prioritized actions, supporting evidence and missing-information prompts. An OpenAI-compatible provider can power analysis, with a deterministic fallback when no key is configured.

**Scope:** This is a demonstration MVP using sample incident and runbook data. Status-change requests are not persisted, no production incident systems are connected, and the copilot recommends actions rather than executing remediation. Authentication, authorization, durable storage, tenant isolation, audit logging and production integrations remain outside the current demo scope.

**Stack:** Next.js, TypeScript, Node.js, OpenAI-compatible chat completions, Vitest.

[Source](https://github.com/Aaqibhafeezkhan/Incident-Copilot-Dashboard)

#### Indian Parliament Explorer

**A civic-data explorer for representation across the Lok Sabha and Rajya Sabha.**

[Source repository](https://github.com/Aaqibhafeezkhan/IndianParliamentInfographic) · [Live application](https://aaqibhafeezkhan.github.io/IndianParliamentInfographic/)

Indian Parliament Explorer turns published parliamentary member datasets into a searchable and comparable browser experience. It loads data automatically, makes source dates visible and provides tools to explore representation across both Houses.

**Capabilities**
- Load Lok Sabha and Rajya Sabha member records on first visit.
- Search, filter, sort and compare members across both Houses.
- Explore member profiles and historical Parliament references.
- View representation analytics derived from the loaded records.
- Share views through URL-based filters.
- Export filtered data to CSV.
- Cache successful data locally and retain the last successful snapshot when refresh fails.
- Show source snapshot dates separately from browser retrieval time.

**Data provenance and integrity**
- Retrieves published JSON snapshots from RTI Wiki.
- Attributes the snapshots and documents their CC BY 4.0 licensing.
- Links to source and data-license documentation.
- Maps only fields present in the source records.
- Does not present unavailable attendance, questions, debates, bills, assets, liabilities or criminal-case values as verified data.
- Clearly distinguishes source snapshot dates from retrieval timestamps.

**Technology and design**
- Browser-based JavaScript application.
- Published JSON data sources.
- Browser storage for successful data snapshots.
- Static GitHub Pages deployment.

**Engineering focus:** Data provenance, transparent freshness, resilient client-side data loading, derived analytics, filtering and export workflows.

**Scope note:** This is an independent visualization project, not an official Parliament of India, Lok Sabha, Rajya Sabha or Digital Sansad product. A successful data download does not imply that the underlying snapshot is real-time or independently verified.

**Explore:** [Live application](https://aaqibhafeezkhan.github.io/IndianParliamentInfographic/) · [Sources](https://github.com/Aaqibhafeezkhan/IndianParliamentInfographic/blob/main/SOURCES.md) · [Source code](https://github.com/Aaqibhafeezkhan/IndianParliamentInfographic)

#### India Civic Pulse
A map-first civic information reader that connects public-interest updates to source records, publication dates and carefully caveated geography. Its ingestion pipeline works with official RBI and SEBI RSS feeds, while the browser interface provides a searchable story feed, topic filters and a Leaflet map. Publisher records are not presented as independently fact-checked reporting.

**Stack:** Python, JavaScript, Leaflet, RSS, JSON.

[Source](https://github.com/Aaqibhafeezkhan/India-Civic-Pulse)

#### Pollinations AI Chat Platform
A Streamlit chatbot with model selection, streaming responses, document-based retrieval, conversation management, prompt personas, exports and analytics. Its local data layer uses SQLite and ChromaDB for conversation and retrieval state.

**Stack:** Python, Streamlit, SQLite, ChromaDB.

[Source](https://github.com/Aaqibhafeezkhan/Streamlit-Pollination-Chatbot)

### Developer tools and productivity

#### i18n Missing Translations Detector
A zero-configuration CLI that scans language JSON files for translation values that remain identical to the base language. It supports configurable language lists, whitelists, structured reports and a non-zero exit code suitable for CI checks.

**Stack:** TypeScript, Node.js.

[Source](https://github.com/Aaqibhafeezkhan/i18n-Translations-missing-script) · [Live demo](https://aaqibhafeezkhan.github.io/i18n-Translations-missing-script/)

#### Evergreen Countdown
A reusable countdown system for profile READMEs and standalone pages. A shared countdown engine handles target parsing and IANA timezones, while a serverless endpoint generates an embeddable SVG and the static frontend provides a themed countdown page.

**Stack:** JavaScript, SVG, Vercel serverless functions.

[Source](https://github.com/Aaqibhafeezkhan/Evergreen-Countdown) · [Countdown API](https://evergreen-countdown.vercel.app/api/countdown)

#### Clipper
A focused, client-side image utility for adding a white border or removing a border by cropping. Users can select or drop an image, adjust the percentage, preview the result and download a PNG. Image processing uses browser canvas APIs without a server-side processing service.

**Stack:** HTML, CSS, JavaScript, File API, Canvas.

[Source](https://github.com/Aaqibhafeezkhan/Clipper)

#### Image Picker
An Android image-picker library for selecting an image from the camera or gallery, with image cropping, compression and EXIF-based rotation handling. The repository documents JitPack integration and callback-based result handling.

**Stack:** Java, Android SDK, Gradle.

[Source](https://github.com/Aaqibhafeezkhan/Image-picker)

#### Privacy Permitter
A Chrome extension that lists installed extensions and scores their declared permissions and host access using a deterministic heuristic. It groups results into risk bands and supports search and filtering. The score is an awareness aid, not a definitive security verdict or a source-code/runtime audit.

**Stack:** JavaScript, Chrome Extensions APIs.

[Source](https://github.com/Aaqibhafeezkhan/Privacy-Permitter)

#### ForkSync
A GitHub fork-maintenance utility that discovers repositories across configured personal and organization scopes and synchronizes eligible default branches with their upstreams. It processes repositories independently with bounded concurrency, reports conflicts and unavailable upstreams separately, and maintains a single manual-attention issue as the queue changes.

**Safety behavior:** ForkSync does not force-push, delete branches, resolve conflicts automatically, change repository settings or log access tokens. A dry run is available before live synchronization.

**Stack:** Python, GitHub REST API, GitHub Actions.

[Source](https://github.com/Aaqibhafeezkhan/ForkSync)

#### Script Scheduler
A script scheduling application with a browser UI and backend execution service. It supports shell and batch-script uploads, recurring schedules, execution history, status filtering, cancellation and persistent schedule data.

**Stack:** Node.js, React, SQLite, JavaScript.

[Source](https://github.com/Aaqibhafeezkhan/Script-Scheduler)

### Applications and interactive experiences

#### Anti-Doomscroll Journal

**A React Native digital-wellbeing application built around screen-time awareness and guided reflection.**

[Source repository](https://github.com/Aaqibhafeezkhan/Anti-Doomscroll-SDK)

Anti-Doomscroll Journal combines native screen-time monitoring with a structured gratitude intervention. When configured usage conditions are met, the app can interrupt a scrolling session with a reflection flow rather than relying only on passive usage statistics.

**Capabilities**
- Monitor foreground application usage through native Android and iOS capabilities.
- Present a guided gratitude reflection flow with timed sessions and structured entries.
- Track streaks and historical journal activity.
- Show usage insights, including mood distribution, trigger-app analysis and a 90-day activity view.
- Support light, dark and system-adaptive themes.
- Store journal entries and app state on-device.

**Technology and design**
- React Native 0.73.
- React Navigation 6 and Zustand.
- MMKV for application state.
- SQLite through react-native-quick-sqlite for journal data.
- Reanimated, Lottie and react-native-svg.
- Native Android UsageStatsManager and iOS DeviceActivity integrations.
- Background fetch and local notifications.

**Engineering focus:** Native platform integration, mobile state management, local persistence, background capabilities and data visualization.

**Platform requirements:** Android development requires JDK 17 and the Android SDK. iOS development requires Xcode and CocoaPods. Access to native screen-time APIs depends on platform permissions and capabilities.

**Explore:** [Project overview and setup](https://github.com/Aaqibhafeezkhan/Anti-Doomscroll-SDK#readme) · [Source code](https://github.com/Aaqibhafeezkhan/Anti-Doomscroll-SDK)

#### Tactical XI - World Cup
A football tactics sandbox and historical men's World Cup explorer. It combines lineup construction, formations, player roles and tactical controls with a historical tournament archive. The application keeps recorded historical facts, reconstructed tactical metadata and hypothetical simulation output distinct; its app-generated ratings are not official FIFA ratings.

**Stack:** TypeScript, JavaScript, browser-based data visualization.

[Source](https://github.com/Aaqibhafeezkhan/Tactical-XI-World-Cup) · [Live app](https://aaqibhafeezkhan.github.io/Tactical-XI-World-Cup/)

#### MicrobloggingApp
A full-stack microblogging platform with short posts, image uploads, timeline filtering, post management and real-time updates. The solution separates API, core services, data access, frontend and test projects.

**Stack:** C#, ASP.NET Core 8, Razor Pages, SQL Server, Entity Framework Core, Azure Blob Storage, SignalR, Hangfire.

[Source](https://github.com/Aaqibhafeezkhan/MicrobloggingApp)

#### CoreQA
A dependency-light Q&A forum with registration, authentication, questions, replies, tags, search, pagination, Markdown rendering, voting, moderation and administrator workflows. It supports SQLite for local development and MySQL/MariaDB for deployment.

**Stack:** PHP 8.2+, PDO, SQLite, MySQL/MariaDB.

[Source](https://github.com/Aaqibhafeezkhan/CoreQA)

#### Invisibility Cloak
A browser-based computer-vision demo that captures a clean background and replaces pixels matching a selected cloak color in a live camera feed. It includes background calibration, HSV range controls, mask smoothing and PNG snapshot export.

**Stack:** Python, Streamlit, OpenCV, NumPy, WebRTC.

[Source](https://github.com/Aaqibhafeezkhan/invisibility-cloak)

#### MyTechAccounts
A personal developer hub for finding coding, learning, data and freelance profiles. It provides search, filtering, quick external links, theme switching and persistent pinned profiles.

**Stack:** HTML, CSS, JavaScript, browser local storage.

[Source](https://github.com/Aaqibhafeezkhan/MyTechAccounts) · [Live app](https://aaqibhafeezkhan.github.io/MyTechAccounts/)

#### Simple Resume Builder
A browser-only resume editor with drag-and-drop section ordering, inline editing, multiple templates, theme and typography controls, local auto-save, session restore and PDF output through the browser print dialog.

**Stack:** HTML, CSS, JavaScript, localStorage.

[Source](https://github.com/Aaqibhafeezkhan/SimpleResumeBuilder) · [Live app](https://aaqib-hafeez-khan-in.github.io/SimpleResumeBuilder/)

### Security and operations

#### LogPulse
A Java and Spring Boot security-log analysis tool for identifying suspicious authentication patterns. It processes uploaded XML, LOG, TXT, JSON, CSV and sample files, looking for repeated failed logins, failed-then-successful authentication sequences, logins at unusual hours, account creation events and users authenticating from multiple IP addresses. Results can be explored in a dashboard and exported to CSV.

**Data lifecycle:** The current implementation uses an in-memory H2 database, so stored analysis data is reset when the application restarts. It is a portfolio detection project, not a persistent production SIEM.

**Stack:** Java 17, Spring Boot, Maven, H2.

[Source](https://github.com/Aaqibhafeezkhan/Log-Pulse)

### Learning collections and technical references

#### FreeCodeCamp Projects
A portfolio collection of 12 backend, API, security and full-stack curriculum projects, including an exercise tracker, file metadata service, issue tracker, message board, personal library, stock price checker and timestamp microservice. The repository also contains a static showcase.

**Stack:** JavaScript, Node.js, Express, APIs and related web technologies.

[Source](https://github.com/Aaqibhafeezkhan/FreeCodeCampProjects) · [Project showcase](https://aaqib-hafeez-khan-in.github.io/FreeCodeCampProjects/)

#### Bunch of Clones
A collection of interface and application-clone exercises built with a modern React/Next.js stack. The README identifies Netflix and YouTube as the implemented examples and lists the other concepts as planned work, so the catalogue does not present all listed clones as completed.

**Stack:** Next.js, TypeScript, Tailwind CSS, Framer Motion.

[Source](https://github.com/Aaqibhafeezkhan/Bunch-of-clones) · [Live site](https://bunch-of-clones.vercel.app/)

#### React Redux Starter
A single-page application starter combining React, Redux and TypeScript, with Sass styling, Webpack bundling and Jest/Enzyme testing.

**Stack:** React, Redux, TypeScript, Sass, Webpack, Jest, Enzyme.

[Source](https://github.com/Aaqibhafeezkhan/react-redux-starter)

#### React.js Interview Epic
A continuously maintained React interview reference covering JavaScript and browser fundamentals, React rendering and hooks, modern React APIs, server components, SSR, TypeScript, performance, accessibility, testing, security and frontend system design.

**Stack:** React, JavaScript, TypeScript, technical documentation.

[Source](https://github.com/Aaqibhafeezkhan/ReactJs-Interview-Epic)

#### Spring Boot Interview Epic
A version-aware Java and Spring Boot interview knowledge base covering core Java, dependency injection, MVC, data access, transactions, security, testing, observability, messaging, deployment, distributed systems and system design.

**Stack:** Java, Spring Framework, Spring Boot, technical documentation.

[Source](https://github.com/Aaqibhafeezkhan/Spring-Boot-Interview-Epic)

## Organisation-owned projects

These public projects are owned by the `AAQIB-LOCAL` organisation, not by the personal GitHub account. They are intentionally kept outside both the Core 15 count and the personal-account candidate list.

| Project | Category | Repository |
|---|---|---|
| ContactLens | Browser contact utility | [ContactLens](https://github.com/AAQIB-LOCAL/ContactLens) |
| Daywell | Local-first journal PWA | [Daywell](https://github.com/AAQIB-LOCAL/Daywell) |
| Fleet Management | Operations platform | [fleet-management](https://github.com/AAQIB-LOCAL/fleet-management) |
| AWOL Employee Tracker | Android attendance | [AWOL-Employee-tracker](https://github.com/AAQIB-LOCAL/AWOL-Employee-tracker) |
| BookShelf | Java web application | [BookShelf](https://github.com/AAQIB-LOCAL/BookShelf) |

### Personal utilities and local-first applications

#### ContactLens
A browser-based contact lookup tool for CSV and vCard files. It parses common vCard name and telephone fields, handles folded lines, detects common CSV phone-column names, normalizes Indian phone-number formats, checks one or many numbers against a local contact index, identifies ambiguous matches and exports lookup reports as CSV.

**Privacy:** Contact files are processed in the browser; the application has no backend, database or external API.

**Stack:** JavaScript, HTML, CSS, CSV and vCard parsing.

[Source](https://github.com/AAQIB-LOCAL/ContactLens) · [Live app](https://aaqib-local.github.io/ContactLens/)

#### Daywell
A quiet, local-first calendar journal. Each date opens into a long-form writing page, with debounced autosave, previous/next-day navigation and monthly previews of dates that contain entries. Journal data is stored in IndexedDB with a localStorage fallback, and users can export or restore JSON backups. The installable PWA caches its application shell for offline use.

**Privacy and storage:** The app requires no account, server, analytics or cloud sync. Entries remain in the browser profile and device where they were created; users should export backups to move or protect their journal.

**Stack:** HTML, CSS, JavaScript, IndexedDB, Service Worker, Web App Manifest.

[Source](https://github.com/AAQIB-LOCAL/Daywell) · [Live app](https://aaqib-local.github.io/Daywell/)

### Operations and workforce applications

#### Fleet Management
A two-part fleet management platform with a Node.js API and a separately served browser UI. The API covers vehicle management, charging sessions and policy operations, with health monitoring and versioned endpoints under `/api/v1`.

**Stack:** Node.js 24, Express, JavaScript.

[Source](https://github.com/AAQIB-LOCAL/fleet-management)

#### AWOL Employee Tracker
An Android attendance application with separate employee and administrator experiences. The documented capabilities include employee clock-in/out, biometric verification, live shift status, attendance history, workforce management, GPS-based workplace proximity checks and offline-first SQLite storage.

**Project status:** The repository documents an incremental production-readiness roadmap covering Android platform modernization, authentication, data synchronization, geofencing reliability, accessibility and release validation. The roadmap should not be read as a claim that these production gates are complete.

**Stack:** Android, Java, SQLite, Gradle.

[Source](https://github.com/AAQIB-LOCAL/AWOL-Employee-tracker)

### Backend application demonstrations

#### BookShelf
A layered Java web application for managing a book list without adding a web framework or database. JSP pages and Servlets route requests to a plain-Java service layer and an in-memory repository. The application supports adding, searching, editing and deleting books, with input validation, duplicate-ISBN checks and output escaping.

**Data lifecycle:** Books are kept in memory and disappear when the application restarts or is redeployed. A Render deployment is intended only as an ephemeral portfolio demonstration, not as durable book storage.

**Stack:** Java 8, JSP, Java Servlet 3.1, Apache Tomcat 9, Maven, Docker.

[Source](https://github.com/AAQIB-LOCAL/BookShelf)

## Engineering themes

Across these projects, the recurring engineering concerns are:

- **Backend and API design:** predictable REST interfaces, external API integration, filtering, pagination, caching and documentation.
- **Frontend architecture:** independent application boundaries, runtime composition, reusable interfaces and responsive browser experiences.
- **Reliability:** explicit state transitions, resilient data loading, cache lifecycle management and reproducible test workflows.
- **Privacy and local-first design:** minimizing backend dependencies, keeping personal state on-device and making permission requests user-driven.
- **Data integrity:** identifying source provenance, showing data freshness and distinguishing source facts from derived analytics.
- **Developer experience:** practical browser tools, clear setup instructions, API examples and focused workflows.
- **AI-assisted operations:** incident investigation support, evidence-oriented summaries, runbook retrieval and clear boundaries between recommendations and automated actions.
- **Security and operations:** authentication-event analysis, fleet operations, attendance workflows and explicit data-lifecycle boundaries.
- **Engineering automation:** safe fork synchronization with independent repository outcomes and human handling for conflicts.

## Technology coverage

| Area | Technologies represented |
|---|---|
| Languages | Java, JavaScript, TypeScript, Python, C#, PHP, Scala, HTML, CSS |
| Backend and APIs | Spring Boot, ASP.NET Core, Node.js, PHP/PDO, REST APIs, OpenAPI |
| Frontend | React, Angular, Svelte, Vue, Next.js, Vite, Razor Pages |
| Mobile | React Native, Android, Android Keystore, native iOS and Android APIs |
| Data and storage | SQLite, SQL Server, MySQL/MariaDB, H2, ChromaDB, Caffeine, MMKV, browser local storage |
| AI and data | LLM evaluation, retrieval-augmented generation, OpenCV, data ingestion, civic-data visualization |
| Architecture | Microfrontends, single-spa, SystemJS, import maps, local-first applications, PWA |
| Delivery and tooling | Docker, Nginx, GitHub Pages, Vercel, service workers, Webpack, Gradle, SBT |

## Inventory scope

The catalogue separates three ownership tracks:

1. **Core 15:** the current set of 15 public repositories owned by `Aaqibhafeezkhan`.
2. **Other personal-account projects:** public non-Core repositories under `Aaqibhafeezkhan`; these are possible future Core candidates, not current Core members.
3. **Organisation-owned projects:** selected public projects under `AAQIB-LOCAL`; these remain separate and are not counted as personal Core repositories.

Private repositories, empty repositories, third-party collections, profile/portfolio shells and upstream forks are not presented as original public projects. The Aaqib-OSS organisation is used for open-source contribution work; upstream repositories there belong to their respective maintainers and are tracked separately through the contribution portfolio. Prototypes, environment-dependent integrations, ephemeral demos and legacy artifacts are labelled rather than described as production-ready.

## Related work

- **[Open-source contributions](https://github.com/AAQIB-LOCAL/Aaqib-OSS-Contributions):** Separate record of upstream contributions and contributor activity. Repositories in the Aaqib-OSS organisation are not counted as personally owned projects in this catalogue.
- **[GitHub profile](https://github.com/Aaqibhafeezkhan):** Professional overview, experience, skills and contact links.
- **[Portfolio](https://aaqibhafeezkhan.github.io/aaqibhafeezkhan.cv):** Extended professional profile.


---

This repository is a curated index. For implementation details, setup instructions, limitations, licenses and current status, use the README and documentation in each linked source repository.
