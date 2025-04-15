General Syntax:

[DataSourceSelector] [VertexSourceSelector] neverFlows [VertexDestinationSelector] [ConditionalSelector]

DataSourceSelector:

Options:
1. Single Data Characteristic (invertible) - E.g. data Encryption.Encrypted
2. List of Data Characteristics (invertible) - E.g. data Encryption.Encrypted, Location.NonEU
3. Variable Name - E.g. data named Encryption

VertexSourceSelector/VertexDestinationSelector:

Options:
1. Vertex Characteristic (invertible) - E.g. vertex Location.NonEU
2. Vertex Type - E.g. vertex type STORE
> 2.1 Types:
> > 2.1.1 DFD: STORE, PROCESS, EXTERNAL

> > 2.1.2 PCM: USER, SEFF, CALLING, RETURNING

ConditionalSelector

Options:
1. VariableConditionalSelector (invertible) - E.g. where present $Location
> 1.1 Variable Name: $Location

> 1.2 List of Values: NonEU, Encrypted

2. EmptySetOperationConditionalSelector - E.g. where empty intersection($Location, (NonEu, Encrypted))

