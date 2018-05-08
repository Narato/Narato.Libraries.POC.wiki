 ### Why is the interface for the *dataprovider* in the Domain project?
 Very simple actually. The Domain project is the "heart" of your application. Ideally you don't want the domain to have a 
 dependency on **any** other project (in your solution). Therefore it's also the domain's responsibility to define a "contract" to which
 implementing projects (dataprovider in this case) have to supply an implementation.

 Basically this means that the coupling happens in the API project (Startup.cs).
 
 ### What's with the mapping? Why does it happen twice?
 There are 2 points where mapping takes place. The first time is a mapping between the dataprovider model and the domain (business) model.
 The domain model doesn't care how the data is actually persisted (or built up) in the dataprovider layer, all it cares about is that by the time it gets
 to the domain layer, it's well formed. In most relational database scenarios, the dataprovider model and the domain model will be (almost) identical, so this step could be ommitted, but for completeness sake, we gave an example anyway.

 The next mapping is a mapping from the business model to a DTO model that is useful to the end-user. They don't care how the model looks internally, all they care about is that what comes out of the API is what they expect.  
 **NOTE**: In the future, the mapping from business model to DTO will most likely happen in the controllers (so that the ONLY model used within the domain layer is the business model)

 