Implementation Scope & Breakdown
Domain & Data Models:
Create clean geographic domain models: Location(latitude, longitude) and CampusLocation(name, zone, location).
Update GroupSession (and optionally Event) or provide a resolver to associate sessions with geographic coordinates.
Repositories & Contracts:
LocationProvider: Abstract the Android GPS sensor (FusedLocationProviderClient) behind a domain interface returning a Flow<Location?>.
CampusLocationRepository: Load and resolve campus coordinates/zones (from a bundled resource or mapping).
Domain Logic & Utilities:
Pure Kotlin geodesic distance calculation (e.g. Haversine distance in meters), keeping ViewModels independent of android.location.* for unit testing.
ViewModel Enhancements:
Extend GroupSessionsViewModel & GroupSessionsUiState with:
User's live/last known coordinates.
Selected distance radius filter (e.g., 200m, 500m, 1km, or unrestricted).
Zone filters (e.g., CM, BC).
Distance calculation & filtering logic.
UI & Screen Changes:
Runtime GPS permission handling (Compose rememberLauncherForActivityResult).
Radius filter controls (slider or filter chips in the session filter bar/dialog).
Distance badge displayed on each group session card (e.g. 📍 BC 01 • 150m away).
Location click handler to open the location pin (launching an external Maps geo: Intent or in-app dialog).
Testing:
Unit tests with FakeLocationProvider and FakeCampusLocationRepository checking distance filtering and edge cases (GPS disabled, permissions denied).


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

Parallel Execution Tracks
Track 1 (Infrastructure & GPS): FusedLocationProvider Implementation and Campus CSV/JSON Local Repository can be implemented simultaneously without blocking the UI.
Track 2 (UI & Permissions): GPS Runtime Permission Handling can be scaffolded in parallel with repository development.
Track 3 (Pure Logic & Unit Tests): Pure Kotlin Distance Calculator and its unit tests have zero dependencies on Android or Firebase and can be developed and validated immediately.