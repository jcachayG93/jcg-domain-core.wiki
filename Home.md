## JCG-DOMAIN-CORE (Alpha version)
**This library is in development, apha version**
A library that abstracts some complexity from the domain layer, so the client code can better express intent.

It achieves this by decoupling the domain aggregate from the code that mutates its state and assert invariant rules.

Each **domain event** and **invariant rule** has a handler. The library uses reflection to find these handlers and create **pipelines** (chain of responsibility gof pattern)
## Dependencies
Net 6.0

## Features
### Domain Event Handlers Pipeline
- You create Aggregate state updating handlers, one for each Domain Event type. 
- This library will find them via reflection, and assemble them into a pipeline.
- In the aggregate code, you can apply a domain event to update the state.

### Invariant Rule Handlers Pipeline
- You create Aggregate state handlers that assert the Aggregate state, one for each Invariant rule.
- This library will find them via reflection and assemble them into a pipeline.
- In the aggregate, each time you update the state, the updated aggregate will pass thru this pipeline to assert the validity of it's state.
### Aggregate base class
- Maintains a version number that increments each time a domain event is applied.
- Keels an array with all the Domain Events that were applied.



