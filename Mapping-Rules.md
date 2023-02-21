A mapping rule defines the logic to map data from one source to data from the other source.

## DstToHubBaseMappingRule
Base class for any mapping rule for the Dst to Hub Direction. When required, 10-25 Category is created based on _SysML Stereotype_ applied to the current _SysML Element_.

## BlockDefinitionToElementDefinitionMappingRule
Mapping Rule used to map _SysML Block_ to _Element Definition_. 

## RequirementElementToRequirementMappingRule
Mapping Rule used to map _SysML Requirement_ to _Requirement_. 

## EnterpriseArchitectConnectorToBinaryRelationshipMappingRule
Mapping Rule used to map _SysML Connector_ to _BinaryRelationship_. 

## HubToDstBaseMappingRule
Base class for any mapping rule for the Hub to Dst Direction. When required,_SysML Stereotype_ is created based on 10-25 Category applied to the current _10-25 Thing_.

## ElementDefinitionToBlockMappingRule
Mapping Rule used to map _Element Definition_ to _SysML Block_.

## HubRequirementToDstRequirementMappingRule
Mapping Rule used to map _Requirement_ to _SysML Requirement_.

## BinaryRelationshipToEnterpriseArchitectConnectorMappingRule
Mapping Rule used to map _BinaryRelationship_ to _SysML Connector_.