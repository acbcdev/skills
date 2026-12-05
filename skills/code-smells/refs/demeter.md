# Law of Demeter

- Call chains reaching through objects: `a.b().c().d`.
- Caller digs into another object's internals to make a decision (ask, don't tell).
- Function takes a big object but uses one field.
