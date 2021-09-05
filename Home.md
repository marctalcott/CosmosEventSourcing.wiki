Welcome to the CosmosEventSourcing wiki!

### Technology:
This is a .Net 5.0 implementation of EventSourcing for demonstration purposes
It utilizes Azure CosmosDB for the Event Store and for the views.
I added an optional MSSQL Projection engine that can duplicate your views (or build different views) into a MSSQL database which may help you with reporting.  The MSSQL views will not affect your event store at all so it can be used to create a read-only reporting database.

First of all, I want to express a huge thank you to Sander Molenkamp for creating the YouTube video that finally helped me cement all my thoughts about EventSourcing and for sharing his demo app which can be found here: https://github.com/amolenk/CosmosEventSourcing

He has shared this with the MIT license, and I have forked it and continued to add to it. Please feel free to contribute or fork and do your thing.

### So far I have added:
**1. MSSQL VIEWS:** added code that you can use to replicate your views over into an MSSQL database.

**2. MIGRATION TOOL:** created a Migration/Transformation processor that can copy events from one Cosmos container to another and change names properties. This is helpful if you rename something in your code and you would like all your events to match the new naming conventions.

