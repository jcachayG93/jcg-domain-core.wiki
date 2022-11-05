## One Handler for each domain event
You must create one handler for each Domain Event for each Aggregate type. 

## Handlers must
1. Be derived from DomainEventHandlerBase<TAggregate>
2. Be a non-abstract, non-generic class
3. Have a parameterless constructor.

In addition, handlers must be **stateless** as there is always only one instance of a handler, it will be used to update all instances of the aggregate in the system, and this may happen in parallel.

## Examples

The following example initializes a customer aggregate by setting it's Id and Name property values.
```
internal class CustomerCreatedHandler : DomainEventHandlerBase<Customer>
{
    /// <inheritdoc />
    protected override bool PerformHandling(Customer aggregate,
        IDomainEvent domainEvent)
    {
        if (domainEvent is DomainEvents.CustomerCreated cev)
        {
            aggregate.Id = cev.AggregateId;
            aggregate.Name = cev.Name;

            return true;
        }

        return false;
    }
}
```

Note the return type is boolean. You must return true if the domain event was handled, this will short cut the pipeline. Returning false will delegate 
handling to the next handler in the pipeline.

Note that if a domain event is not handled an exception will be thrown by the AggregateRootBase class.