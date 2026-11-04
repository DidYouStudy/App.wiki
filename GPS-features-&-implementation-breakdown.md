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