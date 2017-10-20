# TL;DR

A generic airport simulation written in Python

# Design goals

- To design an airport simulation works for multiple airports
- To works with an external scheduler in runtime, and be able to show performances
- To be extensible for adding new constrains, features in the future

# Code

[asset2](https://github.com/heronyang/airport-simulation/tree/master/asset2)

# Data Source

The simulation will work with different airports as long as the data is loaded under `data/<AIRPORT_CODE>/build/`. Refer to `data/sfo/build/` to see what files are required. Scripts for fetching, parsing, or generating the required data can be placed under `data/<AIRPORT_CODE>/`.

# Link Node Model

All surface components are built from nodes or links, where links are composed by nodes. Node represents a geo point, and could be inherited by Gate, Spot Position, etc. Link represents a sequence of nodes and could be inherited by Taxiway, Runway, etc.

# Routing

![](https://raw.githubusercontent.com/heronyang/airport-simulation/master/figure/routing-draft.png?token=ABjQ7YF-sDgMqfWQUJjU5Op7-la-uRDPks5Z7ZEtwA%3D%3D)

Shortest routes between two nodes (including the two end nodes of a link) are calculated before simulation starts. The steps of building all route pairs are:

1. links two nodes with distance < 30ft (we assume these 2 nodes are the same spot)
2. fill in the distance of the two end nodes
3. run floyd-warshall algorithm to get all shortest path

We should also store the links in each cell of the table so we will be able to find the link in simulation.

# Flow

```
start() {
  airport_state <- init
  conflicts <- 0
  while(every T_SCHEDULE_RATE) {
    schedule = scheduler.get_best_schedule(airport_state, simulation = this)
    airport_state = this.get_next_state(airport_state, schedule, T_SCHEDULE_RATE, NULL)
    conflicts += airport_state.get_conflicts()
  }
}

// Can be accessed by scheduler
get_next_state(airport_state, schedule, time_after, uncertainty_module) {
  ...
}
```