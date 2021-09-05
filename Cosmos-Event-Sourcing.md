Welcome to the CosmosEventSourcing wiki!

First of all, I want to express a huge thank you to Sander Molenkamp for creating the YouTube video that finally helped me cement all my thoughts about EventSourcing and for sharing his demo app which can be found here: [https://github.com/amolenk/CosmosEventSourcing](https://github.com/amolenk/CosmosEventSourcing)

He has shared this with the MIT license, and I have forked it and continued to add to it. Please feel free to contribute or fork and do your thing. 

## So far I have added:

**1. MSSQL VIEWS: ** added code that you can use to replicate your views over into an MSSQL database.

**2. MIGRATION TOOL:** created a Migration/Transformation processor that can copy events from one Cosmos container to another and change names properties. This is helpful if you rename something in your code and you would like all your events to match the new naming conventions.  


