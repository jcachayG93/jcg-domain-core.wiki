# Domain events
You need to create a domain event for each possible state change for the aggregate.

There are two types of domain events:

## Creational-Domain events
This is an event that is intended to initialize an aggregate (usually used in a constructor), so it's AggregateId value does not have to match
the current Aggregate Id value

The DomainEvent can be a class, record or interface.

**Example**
```
public record CustomerCreated
        (Guid AggregateId, string Name) : ICreationalDomainEvent;
```
## Non-Creational domain events
This is an event that is intended to update an aggregate. So, it's AggregateId value must match the Aggregate identity value, otherwise and exception will be thrown by the AggregateRootBase class when applying the event.

The DomainEvent can be a class, record or interface.

```
public record CustomerNameUpdated
        (Guid AggregateId, string Name) : INonCreationalDomainEvent;
```
