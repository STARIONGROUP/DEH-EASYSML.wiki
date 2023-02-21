## Dispatcher

The _Dispatcher_ handles the behavior for each EA Events.

It makes the link between an event done by the user and the [[DstController]]

## MappingConfigurationService

The MappingConfigurationService takes care of handling all operation related to saving and loading configured mapping.

When opening an 10-25 Iteration, this service will take care of loading each saved configured mapping so the user is able to select one mapping to load. When processing a transfer of data, this service will save the current mapping done inside the ExternalIdentifierMap of the Iteration.