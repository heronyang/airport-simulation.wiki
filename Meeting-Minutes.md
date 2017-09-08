# Week 1

## Hangout Meeting (Sep 4)

- Will work on code study and hangout reading separately
- Will create a list of questions for the meeting on Thrusday
- Will create a generalized Makefile for the assetplayer

## Questions to ask

- Which reference listed in the handout should be read first? A: "Planning, Scheduling and Monitoring for Airport Surface Operations" and "[Exact and Heuristic Algorithms for Runway Scheduling](https://www.aviationsystemsdivision.arc.nasa.gov/publications/2016/AIAA-2016-4072.pdf)"
- What is SARDA framework that applied in ASSET for scheduling?
- What is the STP(Simple Temporal Problem) framework being discussed in the paper with regards to analyzing STN?
- What do the timestamps or edge labels in STN Graph(Figure 4) mean?
- Does the existing implementation of the scheduler include the DTMC model described in the "Modeling and Predictive Analysis" section of the paper? A: No

## Discussion

![Mindmap](https://github.com/heronyang/airport-simulation/raw/master/doc/mindmap.png)

# Week 2

Motivation: 

Congestion at key airports as the area in which the traffic capacity problem is most prominent.
Capacity gain requires construction of new runways and expansion of surface area for taxiing. 
Capacity gain means more complexity in Air Traffic Control (ATC) operations, increasing risk of human error, operator workload, and the potential for inefficiencies in operations. 
Capacity gain also means potentially harmful effects on the environment, such as more noise and air pollution, and higher fuel costs for taxiing aircraft.
The practical difficulties of increasing capacity through airport expansion introduce the desire for enhanced airport ground movement efficiency by the intelligent use of the existing resources.

The problem to be solved is a logistics problem: the coordinated movement of humans and machines to accomplish a complex task: getting arriving aircraft to gates and departing aircraft in the air.

Safety and efficiency in operations are the primary goals. Efficiency means smart planning and scheduling and also being able to use data to make smart predictions.  

Some required capabilities of a decision support tool for airport operations:

Surveillance: provide identification and accurate positional information on aircraft, vehicles, and obstacles within the required area.

Guidance: facilities, information, and advice necessary to provide continuous, unambiguous, and reliable information to keep aircraft or vehicles on the surfaces and assigned routes intended for their use.

Control: Application of measures to prevent collisions, runway incursions and to ensure safe, expeditious and efficient movement.

Route planning and scheduling: The planning and assignment of routes to individual aircraft and vehicles to provide safe, expeditious, and efficient movement from its current position to its intended position.


- STP (Simple Temporal Problem) framework