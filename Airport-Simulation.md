# TL;DR

A generic airport simulation written in Python

# Design goals

- To design an airport simulation works for multiple airports
- To works with an external scheduler in runtime, and be able to show performances
- To be extensible for adding new constrains, features in the future

# Code

[airsim](https://github.com/heronyang/airport-simulation/tree/master/airsim)

# Data

## Surface Data (Static, Input from file)

### Airport

1. Name
2. Geo Rectangle (four corners)

### Unit: Node

1. Index
2. Used by (some point objects like gate, spot position)
3. Geo Coordinate

### Unit: Line

1. Index
2. Used by (some line objects like runway, taxiway)
3. List of Node

### NodeImpl: Gate

1. Name
2. [Node] Geo Coordinate

### NodeImpl: Spot Position

1. Name
2. [Node] Geo Coordinate

### NodeImpl: Arrival Node

1. Name
2. [Node] Geo Coordinate

### NodeImpl: Departure Node

1. Name
2. [Node] Geo Coordinate

### NodeImpl: Runway Crossing Node

1. Name
2. [Node] Geo Coordinate

### LineImpl: Taxi Way (Gate to Spot)

1. Name
2. [Line] Geo Line
3. Available direction

### LineImpl: Taxi Way (Spot to Runway)

1. Name
2. [Line] Geo Line
3. Available direction

### LineImpl: Runway

1. Name
2. [Line] Geo Line
3. Available direction

## Aircraft Data (Static, Input from File)

1. Model Name
2. Type (Small, Large, etc)
3. Seperation Metrix
4. Capacity (# of people)

## Schedule (Static, Input from File)

A list of flights (flight schedule of a day)

### Flight

1. Type: departure or arrival
2. Scheduled time
3. From (airport code)
4. To (airport code)
5. Airline
6. Name (ex. AA231)
7. Gate

## Runtime Data

### A. RuntimeRunway

1. Queue of aircrafts
2. Runway

### B. RuntimeNode

1. Is occupied
2. Node

# Todo

- Use openstreetmap data directly