# RPG to Petri Net

Assignment for the Model Driven Engineering course at the University of Antwerp. A model transformation that translates a dungeon RPG into a Petri net. The game and Petri net metamodels are first merged, then fourteen transformation rules translate tiles, creatures, items, doors and traps into places, transitions and arcs. The resulting net runs on its own Petri net semantics.

The Petri net metamodels and semantics are in [`petrinet`](./petrinet), the intermediate results of each rule in [`snapshots`](./snapshots). [`translate_runner.py`](./translate_runner.py) runs the transformation.

Built on muMLE, the modelling framework used in the course. Run the scripts from within a muMLE checkout so its packages can be imported.
