# M2 GPS & Campus Location Features

## 1. Feature Overview
* **Interactive Map Pins**: Tapping the location tag on a group session card displays the pin on a map or launches navigation.
* **Smart Search & Filtering**:
  * **By Name**: Search study sessions by specific room or building names.
  * **By Zone**: Filter sessions by campus sector/zone (e.g., `BC`, `CM`, `INM`, `CO`).
  * **By Walking Distance**: Dynamically filter sessions within a configurable radius around the user's current GPS position (e.g., 200m, 500m, 1km).

---

## 2. On-Device Location Storage (JSON)

### JSON Structure Example (`res/raw/campus_locations.json`)
```json
[
  {
    "room": "BC 01",
    "zone": "BC",
    "latitude": 46.5186,
    "longitude": 6.5619
  },
  {
    "room": "CM 1 100",
    "zone": "CM",
    "latitude": 46.5204,
    "longitude": 6.5652
  },
  {
    "room": "INM 202",
    "zone": "INM",
    "latitude": 46.5192,
    "longitude": 6.5668
  }
]
```

### Advantages of Bundling Locations on the Phone
1. **Zero-Latency Instant Lookups**: Room coordinates and zone mappings are resolved in-memory with $0\text{ ms}$ network overhead, making search auto-completion and radius recalculations instantaneous while scrolling.
2. **100% Offline Resilience**: Campus buildings, basements, and study halls frequently suffer from patchy cellular coverage or overloaded Wi-Fi. Having the coordinates on-device guarantees location lookups and distance filtering work uninterrupted.
3. **Data Immutability & Battery Conservation**: Campus building coordinates and room IDs are static geographic landmarks that almost never move. Fetching them repeatedly over network requests wastes battery and data bandwidth unnecessarily.
4. **No External API or Backend Costs**: Eliminates dependencies on external third-party geocoding services (such as the Google Places API, which has quotas and costs per query) or maintaining a separate backend service for static map data.

---

## 3. Implementation Scope & Architecture Breakdown

### Domain & Data Models
* **`Location` & `CampusLocation`**: Create pure Kotlin data classes containing coordinates (`latitude`, `longitude`) and metadata (`room`, `zone`).
* **Session Association**: Extend `GroupSession` (and optionally `Event`) or provide a domain resolver to link session location strings to geographic coordinates.

### Repositories & Sensor Contracts
* **`LocationProvider` Interface**:
  * Abstracts Android’s `FusedLocationProviderClient` behind a clean reactive contract returning `Flow<Location?>`.
  * Protects the presentation layer from Android SDK dependencies.
* **`CampusLocationRepository`**:
  * Loads and caches the bundled `campus_locations.json`.
  * Exposes query methods such as `getAllLocations()`, `findByZone(zone)`, and `findByName(query)`.

### Domain Logic & Utilities
* **Pure Geodesic Calculator**:
  * Implement the Haversine formula directly in pure Kotlin.
  * Allows unit-testing distance calculations on the JVM without mocking `android.location.Location`.

### ViewModel & Presentation State
* **`GroupSessionsUiState` Extensions**:
  * Holds the current user coordinates (`Location?`).
  * Tracks active distance filter radius (e.g., `200m`, `500m`, `1km`, or `null` for any).
  * Tracks selected zone filters (e.g., `Set<String>`).
* **`GroupSessionsViewModel`**:
  * Combines sessions, location updates, and filter selections.
  * Computes relative distance to each session and applies the radius cutoff.

### UI & Screen Changes
* **Permissions**: Handle runtime `ACCESS_FINE_LOCATION` and `ACCESS_COARSE_LOCATION` requests using Compose’s `rememberLauncherForActivityResult`.
* **Radius & Zone Filter Controls**: Add slider or filter chip controls to the sessions filter bar.
* **Session Card Distance Badge**: Display real-time proximity (e.g., `📍 BC 01 • 150m away`).
* **Location Pin Interaction**: Trigger an external `geo:` Intent (opening Google Maps or OsmAnd) or an in-app pin preview upon clicking the location chip.

### Testing Strategy
* **Unit Tests**:
  * Validate distance computations and filter combinations.
  * Test `GroupSessionsViewModel` with `FakeLocationProvider` (covering GPS enabled, disabled, and permission-denied flows).
* **Instrumented UI Tests**:
  * Verify UI chip toggles and badge rendering using simulated coordinates.

---

## 4. Task Dependency Roadmap

```mermaid
graph TD
  subgraph MOD["Data Models & Utilities"]
    T_LOC_MODEL["Location and CampusLocation Models"]:::done
    T_DIST_UTIL["Pure Kotlin Distance Calculator"]:::done
    T_GRP_MODEL["Session Location Mapping & Resolution"]:::active
  end

  subgraph REP["Repositories & GPS Integration"]
    T_LOC_PROV_CONTRACT["LocationProvider Contract"]:::done
    T_LOC_PROV_IMPL["FusedLocationProvider Implementation"]:::active
    T_CAMPUS_REP_CONTRACT["CampusLocationRepository Contract"]:::done
    T_CAMPUS_REP_IMPL["Campus CSV/JSON Local Repository"]:::ready
  end

  subgraph VM["ViewModel & State"]
    T_VM_STATE["GroupSessionsUiState Radius & Location Extensions"]:::ready
    T_VM_LOGIC["GroupSessionsViewModel Distance & Radius Filter Logic"]:::blocked
  end

  subgraph UI["UI & Navigation"]
    T_PERM_FLOW["GPS Runtime Permission Handling"]:::ready
    T_UI_RADIUS["Distance Radius & Zone Filter Controls"]:::blocked
    T_UI_CARD_PIN["Session Card Distance Badge & Map Intent Action"]:::blocked
    T_UI_INTEG["Wire Screen and ViewModel Integration"]:::blocked
  end

  subgraph TST["Testing"]
    T_TEST_DIST["Distance & Filtering Unit Tests"]:::ready
    T_TEST_VM["ViewModel StateFlow Unit Tests with Fake Location"]:::blocked
    T_TEST_SCREEN["Compose Screen Instrumented Tests"]:::blocked
  end

  %% Flow from Models to Repositories & State
  T_LOC_MODEL --> T_DIST_UTIL
  T_LOC_MODEL --> T_LOC_PROV_CONTRACT
  T_LOC_MODEL --> T_CAMPUS_REP_CONTRACT
  T_LOC_MODEL --> T_GRP_MODEL

  T_LOC_PROV_CONTRACT --> T_LOC_PROV_IMPL
  T_CAMPUS_REP_CONTRACT --> T_CAMPUS_REP_IMPL

  %% Flow into ViewModel
  T_GRP_MODEL --> T_VM_STATE
  T_LOC_PROV_CONTRACT --> T_VM_STATE
  T_VM_STATE --> T_VM_LOGIC
  T_DIST_UTIL --> T_VM_LOGIC
  T_CAMPUS_REP_IMPL --> T_VM_LOGIC
  T_LOC_PROV_IMPL --> T_VM_LOGIC

  %% Flow into UI
  T_VM_LOGIC --> T_UI_RADIUS
  T_VM_LOGIC --> T_UI_CARD_PIN
  T_PERM_FLOW --> T_UI_INTEG
  T_UI_RADIUS --> T_UI_INTEG
  T_UI_CARD_PIN --> T_UI_INTEG

  %% Flow into Testing
  T_DIST_UTIL --> T_TEST_DIST
  T_VM_LOGIC --> T_TEST_VM
  T_UI_INTEG --> T_TEST_SCREEN

  classDef active fill:#ffd9b0,stroke:#d9742b,color:#4a2406
  classDef ready fill:#fff1b8,stroke:#b88a00,color:#3d2e00
  classDef blocked fill:#ffd0d0,stroke:#cf2c2c,color:#5a1010
  classDef done fill:#d0f0d6,stroke:#2da44e,color:#0f3d1e
```

---

## 5. Parallel Execution Tracks

* **Track 1 (Infrastructure & GPS)**: `FusedLocationProvider Implementation` and `Campus CSV/JSON Local Repository` can proceed concurrently without waiting on UI tasks.
* **Track 2 (UI & Permissions)**: `GPS Runtime Permission Handling` can be scaffolded in Jetpack Compose in parallel with repository development.
* **Track 3 (Pure Logic & Testing)**: `Pure Kotlin Distance Calculator` and its unit tests have zero dependencies on Android frameworks and can be written and tested immediately.