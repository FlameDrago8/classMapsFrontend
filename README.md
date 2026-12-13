# ClassMaps — iOS front end

A SwiftUI app that gives turn-by-turn walking directions between classrooms,
across floors and buildings, on two campuses: **Rouse High School** and **UT Austin**.

Pick a start and a destination, and the app draws the route on a map and lists
the steps: hallways, stairwells, elevators, and how many floors you change.

The backend lives in [classMapsBackend](https://github.com/FlameDrago8/classMapsBackend).

## How routing works

Each campus is a weighted graph. Nodes are classrooms, hallway junctions,
stairs, elevators, entrances and amenities; edges are walking segments
weighted in seconds (about 1.4 m/s hallway pace, with extra cost for stairs).
The shortest route comes from **Dijkstra's algorithm** with a hand-written
binary min-heap (`Graph.swift`).

Routing can run in either of two places, switchable in the Profile tab:

| Mode | Where it runs | When to use it |
|---|---|---|
| On-device | Swift, inside the app | Works anywhere, including Swift Playgrounds on iPad |
| Java backend | `classMapsBackend` on `localhost:8080` | Same algorithm, served over a small HTTP API |

Both share one `NavigationService` protocol, so the UI doesn't care which one answered.

## Features

- Map view (MapKit) with a searchable start/destination picker
- Route summary: number of stops, floors traversed, estimated walking time
- Saved routes and a display name, stored on-device behind a `CloudStore`
  protocol so a cloud backend can be swapped in later
- iPhone and iPad, portrait and landscape

## Project layout

```
ClassMaps.swiftpm/
  MyApp.swift               app entry point
  ContentView.swift         map, pickers, route sheet
  ProfileView.swift         profile, routing-mode switch, saved routes
  NavigationStore.swift     app state for the current route
  NavigationService.swift   on-device and HTTP routing behind one protocol
  Graph.swift               graph + min-heap + Dijkstra
  GraphData.swift           campus graphs
  Models.swift              campuses, node and edge types
  CloudStore.swift          saved-route storage
  ProfileStore.swift        profile state
```

## Running it

Open `ClassMaps.swiftpm` in **Swift Playgrounds** (iPad or Mac) or **Xcode 15+**
and run. For backend mode, start `classMapsBackend` with `./run.sh` first and run
the app in the iOS Simulator.

## Note on the map data

The Rouse High School graph is an illustrative layout with the right shape
(two floors, hallway spine, stairwells, main rooms), not the building's real floor plan.
