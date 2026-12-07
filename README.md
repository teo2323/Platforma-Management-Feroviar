<div align="center">

<img src="docs/icons/train.svg" width="64" height="64" alt="SmartRail"/>

# SmartRail

### AI-powered railway management: live train tracking, disruption simulation and route advice from a multi-agent LLM

<p>
  <img src="https://img.shields.io/badge/React-19-1C1C1C?style=for-the-badge&logo=react&logoColor=EAB308&labelColor=262626" alt="React 19"/>
  <img src="https://img.shields.io/badge/Spring_Boot-4-1C1C1C?style=for-the-badge&logo=springboot&logoColor=EAB308&labelColor=262626" alt="Spring Boot"/>
  <img src="https://img.shields.io/badge/Java-17-1C1C1C?style=for-the-badge&logo=openjdk&logoColor=EAB308&labelColor=262626" alt="Java 17"/>
  <img src="https://img.shields.io/badge/PostgreSQL-1C1C1C?style=for-the-badge&logo=postgresql&logoColor=EAB308&labelColor=262626" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Gemini_2.5-1C1C1C?style=for-the-badge&logo=googlegemini&logoColor=EAB308&labelColor=262626" alt="Gemini"/>
  <img src="https://img.shields.io/badge/Ollama-Llama_3.2-1C1C1C?style=for-the-badge&logo=ollama&logoColor=EAB308&labelColor=262626" alt="Ollama"/>
  <img src="https://img.shields.io/badge/Leaflet-1C1C1C?style=for-the-badge&logo=leaflet&logoColor=EAB308&labelColor=262626" alt="Leaflet"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-1C1C1C?style=for-the-badge&logo=tailwindcss&logoColor=EAB308&labelColor=262626" alt="Tailwind"/>
</p>

<img src="docs/screenshots/ai-route-search.png" alt="SmartRail AI route search: an overall AI verdict plus a per-train delay analysis" width="85%"/>

</div>

---

## <img src="docs/icons/zap.svg" width="22" height="22" align="top" alt=""/>&nbsp; In short

**Problem:** passengers see a timetable, but not whether their train is *actually* likely to be late, or whether a storm is blocking the line ahead.

**SmartRail** fixes that:

- <img src="docs/icons/sparkles.svg" width="18" height="18" align="top" alt=""/>&nbsp; **Two AI agents analyse every search.** One summarises each train's delay history. A second combines those summaries with the season and live incidents, then recommends the safest train.
- <img src="docs/icons/map.svg" width="18" height="18" align="top" alt=""/>&nbsp; **Live map of the whole network.** Trains move in real time on a map of Romania, and a train stops when a calamity hits its next station.
- <img src="docs/icons/wagon.svg" width="18" height="18" align="top" alt=""/>&nbsp; **Train composition explorer.** A visual layout of every train, wagon by wagon, plus a chatbot that answers questions from the real fleet data.
- <img src="docs/icons/shield.svg" width="18" height="18" align="top" alt=""/>&nbsp; **AI that keeps working.** If Gemini fails, requests switch to local Llama 3.2, and the reverse. If both are down, a safe default answer is returned.

---

## <img src="docs/icons/camera.svg" width="22" height="22" align="top" alt=""/>&nbsp; Screenshots

<table>
  <tr>
    <td width="50%" valign="top">
      <h3 align="center"><img src="docs/icons/map.svg" width="20" height="20" align="top" alt=""/>&nbsp; Live map and incidents</h3>
      <img src="docs/screenshots/live-map.png" alt="Live map of Romania with moving trains; popup shows speed, last and next station, and delay"/>
      <p>Every train in transit, refreshed every 10 seconds. Each popup shows <b>live speed</b>, the last and next station, and the <b>accumulated delay</b>.</p>
    </td>
    <td width="50%" valign="top">
      <h3 align="center"><img src="docs/icons/wagon.svg" width="20" height="20" align="top" alt=""/>&nbsp; Train composition</h3>
      <img src="docs/screenshots/train-composition.png" alt="Visual train layout with locomotive and wagons; wagon detail card shows class, seats and facilities"/>
      <p>A vagonWEB-style view of each train. Click a wagon to see its <b>class, seats and facilities</b> (AC, Wi-Fi, power outlets, bar).</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3 align="center"><img src="docs/icons/sparkles.svg" width="20" height="20" align="top" alt=""/>&nbsp; AI route analysis</h3>
      <img src="docs/screenshots/ai-route-search.png" alt="Route search results with the overall AI verdict and a per-train analysis"/>
      <p>Pick two stations. Every result gets an <b>AI delay analysis</b>, and a coordinating agent gives an <b>overall verdict</b> based on the current weather and incidents.</p>
    </td>
    <td width="50%" valign="top">
      <h3 align="center"><img src="docs/icons/chat.svg" width="20" height="20" align="top" alt=""/>&nbsp; Fleet chatbot</h3>
      <img src="docs/screenshots/ai-chatbot.png" alt="AI chatbot answering a question about wagon facilities using live database data"/>
      <p>Ask questions about the fleet in plain language. Answers come from <b>the live database</b>, injected into the prompt, so the bot cites real trains instead of guessing.</p>
    </td>
  </tr>
</table>


---

## <img src="docs/icons/sparkles.svg" width="22" height="22" align="top" alt=""/>&nbsp; How the AI works

```mermaid
flowchart LR
    U([Passenger searches<br/>Bucharest → Brașov]) --> API[Spring Boot API]
    API --> DB[(PostgreSQL<br/>trip history)]
    DB --> A1["Route Analyst Agent<br/>(one call per train)<br/>min / avg / max delay + past incidents<br/>→ 30-word insight"]
    A1 --> A2["Traffic Coordinator Agent<br/>all insights + season + active calamities<br/>→ 85-word verdict, safest train"]
    CAL[Live calamities] --> A2
    A2 --> R([Results + AI verdict])

    subgraph LLM [LLM gateway with two-way fallback]
      G[Gemini 2.5 Flash] <-.fallback.-> O[Ollama · Llama 3.2]
    end
    A1 -.-> LLM
    A2 -.-> LLM
```

| Agent | Input | Output |
| :--- | :--- | :--- |
| **Route Analyst** | One train's past trips: min/avg/max delay and incidents on the route | A short statistical insight (≤ 30 words) attached to each result |
| **Traffic Coordinator** | All Route Analyst insights, the current season and active calamities on the route | An overall recommendation (≤ 85 words), returned as `expertizaGenerala` |
| **Fleet Chatbot** | The user's question plus every train and wagon from the database (static RAG) | An answer based only on real fleet data |

**Fallback.** `AiService` uses whichever provider is set as primary (`ai.provider=gemini|ollama`). If that call fails, it retries on the other provider. If both fail, it returns a safe default message so the UI never breaks.

---

## <img src="docs/icons/activity.svg" width="22" height="22" align="top" alt=""/>&nbsp; Real-time simulation engine

Nothing on the map is static. Two scheduled services keep the network moving:

<img src="docs/icons/navigation.svg" width="18" height="18" align="top" alt=""/>&nbsp; **GPS simulator** (`GpsSimulationService`, every 5 s)
1. Loads every trip with state `IN_CURS` (in progress).
2. Computes the train's *effective* time: the current time minus its delay. A train that is 20 minutes late is drawn where it should have been 20 minutes ago.
3. Finds the previous and next stations and **linearly interpolates** the train's coordinates between them.
4. Computes a realistic speed (55–120 km/h) from the segment's distance and scheduled duration.
5. **If the next station has an active calamity, the train stops**: speed drops to 0 and its position freezes.
6. Marks trips as `FINALIZAT` (finished) when they reach their destination. Outside timetable hours, a demo loop keeps trains on the map.

<img src="docs/icons/storm.svg" width="18" height="18" align="top" alt=""/>&nbsp; **Calamity generator** (`CalamitateService`, every 60 s)
- Each station has a **20% chance** of an incident: heavy snow, storm, flood, landslide, snow on the tracks, extreme heat or fallen trees.
- At least one incident is always active, so a demo is never empty.
- `POST /api/calamitati/reset` regenerates the incidents immediately.

---

## <img src="docs/icons/layers.svg" width="22" height="22" align="top" alt=""/>&nbsp; Architecture

```mermaid
flowchart TB
    subgraph FE [Frontend · React 19 + Vite + Tailwind]
      H[Route search + AI] --- M[Live map · React-Leaflet] --- W[Composition + chatbot]
    end
    subgraph BE [Backend · Spring Boot · Java 17]
      C[REST controllers] --> S[Services<br/>AiService · GpsSimulationService · CalamitateService]
      S --> J[Spring Data JPA]
    end
    FE -- REST / JSON · polling every 10 s --> C
    J --> PG[(PostgreSQL)]
    S -- HTTP --> LLM[Gemini API / Ollama]
```

<details>
<summary><b>Database schema</b></summary>

| Table | Purpose |
| :--- | :--- |
| `Statii` | Stations (id, name). Station coordinates live in the GPS simulator |
| `Trenuri` | Fleet: train ID (e.g. `IR-1633`), type, total capacity |
| `Vagoane_Tren` | Wagons: class (1st/2nd), seats, facilities array (`AC`, `Wi-Fi`, `Prize`, `Bar`) |
| `Rute_Programate` | Scheduled routes: departure and arrival stations and times |
| `Opriri_Traseu` | Intermediate stops in order, with arrival and departure times |
| `Instante_Calatorie` | A route run on a specific day: `PROGRAMAT` / `IN_CURS` / `FINALIZAT` (scheduled / in progress / finished) plus delay in minutes |
| `Status_GPS_Live` | Current latitude and longitude of trains in transit |
| `Alerte_Live` | Incidents tied to a trip (active or resolved, e.g. `COPAC_CAZUT`, fallen tree) |

The schema is checked at startup (`ddl-auto=validate`).
</details>

<details>
<summary><b>REST API</b></summary>

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/statii` | All stations |
| `GET` | `/api/rute/cauta?plecare=X&destinatie=Y` | Routes from X to Y, each with an AI analysis, plus the overall AI verdict |
| `GET` | `/api/harta/live` | Live GPS positions, speeds and delays of trains in transit |
| `GET` | `/api/calamitati` | Active calamities with their coordinates |
| `POST` | `/api/calamitati/reset` | Regenerate the calamities |
| `GET` | `/api/trenuri` | The fleet |
| `GET` | `/api/trenuri/{id}` | One train with its wagons |
| `POST` | `/api/trenuri/chat` | Fleet chatbot: `{ "message": "..." }` |
</details>

---

## <img src="docs/icons/terminal.svg" width="22" height="22" align="top" alt=""/>&nbsp; Quick start

**Prerequisites:** JDK 17+, Node.js 18+, PostgreSQL. Optional: a [Gemini API key](https://aistudio.google.com/apikey) and/or [Ollama](https://ollama.com) with `ollama pull llama3.2`.

```bash
# 1. Database: create a database named "smartrail", then load the schema and seed data
psql -d smartrail -f database_scripts/init.sql
psql -d smartrail -f database_scripts/mock_data_extins.sql   # optional: more data

# 2. Backend: runs on http://localhost:8080
cd backend
cp src/main/resources/application.propperties.example src/main/resources/application.properties
#    → in application.properties, set the DB user and password,
#      plus gemini.api.key and/or ai.provider=ollama
./mvnw spring-boot:run

# 3. Frontend: runs on http://localhost:5173
cd ../frontend
npm install
npm run dev
```

<details>
<summary><b>AI configuration (<code>application.properties</code>)</b></summary>

```properties
ai.provider=gemini                 # or: ollama (the other provider is the fallback)
gemini.api.key=YOUR_KEY            # model: gemini-2.5-flash
ollama.api.url=http://localhost:11434/api/generate
ollama.model=llama3.2
```
</details>

---

## <img src="docs/icons/code.svg" width="22" height="22" align="top" alt=""/>&nbsp; Tech stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite, Tailwind CSS, React-Leaflet / Leaflet.js, React Router, Axios, Lucide icons |
| **Backend** | Java 17, Spring Boot, Spring Data JPA, `@Scheduled` jobs, `java.net.http.HttpClient`, Maven |
| **Data** | PostgreSQL |
| **AI** | Google Gemini 2.5 Flash, Ollama (Llama 3.2), multi-agent prompting, static RAG |

---

## <img src="docs/icons/users.svg" width="22" height="22" align="top" alt=""/>&nbsp; Team

<a href="https://github.com/teo2323/Platforma-Management-Feroviar/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=teo2323/Platforma-Management-Feroviar" alt="Contributors"/>
</a>
