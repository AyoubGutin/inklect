# Architecture

Diagrams will be a progessive view of the system from a high abstraction to lower abstractions.

## Context Diagram

Birds-eye view of the system.

![Context Diagram](diagrams/c4_context.png)

- inkelect and sync are decoupled, so that replacing syncthing with any other sync layer will not affect inkelect.
- because inkelect only sees the folder, it is testable without the second device, as an annotated pdf can be simulated.
- inkelect relies on syncthing, LLMs, sources, and the tablets PDF app, but it doesnt control them.

Key ideas that underpin the system design are:

- abstraction barriers -> points above
- modularity -> splitting of systems into parts (see component diagram)
- decoupling through an interface -> folder is the interface between the two modules.

## Container Diagram

Zooms one level into the context diagram, to show the separate things that run or store data.

![Container Diagram](diagrams/c4_container.png)

## Component Diagram

The component diagram is
