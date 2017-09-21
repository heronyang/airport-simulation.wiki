![](https://github.com/heronyang/airport-simulation/raw/master/figure/scheduler-idea.png)

## Input

- surface data (airport state)
- request (start location, end location, scheduled time, aircraft)

## Constrain

- separation
- temporal
- occupancy

## Output

- routes: [e1, e2, ...]
- spot release time
- push back time

## Performance

- minimize queue size at runway
- minimize taxi time
- or, others

## note

- taxi time: from leaving spot to take off
- it's better to stay at gate if delayed when making push back decision
- run way could be use in some specific direction and it may change
- dynamic scheduling is more realistic
- how often scheduling is happened, and what is the window size
