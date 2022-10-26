If you find that starting your BootOps implementation feels a little daunting, take a look at these best practices to help keep your implementation decoupled and prepared for whatever infrastructure changes come your way.

## Infrastructure Separation
Since software infrastructure changes over time, its best to define specifics for each aspect of infrastructure with its own Attribute.  For example, if your BootOps process is managing the repository and build pipeline configuration for a source code project, define one attribute for your Git repo and a different one for your build pipeline service... even if its the same tool suite.  This enables the ability to move a portion of the infrastructure without affecting a broader set of the process.

## Logic Pre-validation
Choosing to apply configuration for an Item to a piece of infrastructure should always start with confirming that the Item contains the appropriate Attribute(s).  **DO NOT ASSUME ANYTHING.** For example, a piece of converge logic to apply an integration between a specific Git repo and a specific pipeline tool should only execute if the Item has an Attribute for the Git repo and an Attribute for the pipeline tooling (otherwise no-op).  This enables migration to new infrastructure/tooling with little or no impacts.

## Publish Item Lifecycle Events
BootOps offers basic GitOps functionality in terms of defining, validating, and converging an Item through publishing events.  Publishing your own events can be very helpful when coordinating infrastructure for an Item.  For example, if your BootOps process is managing the repository and build pipeline configuration for a source code project, publishing RepositoryCreated (created), RepositoryReadied (configuration applied), or RepositoryArchived (removed) events could be helpful in orchestrating when to do other work (i.e. populate initial project code after created, create/run build pipelines after readied).

## Use Lifecycle Events to Manage Processing Order
Spring Boot offers the ability to order event listeners through the use of the [Ordered](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/core/Ordered.html) functionality. However, it can make the maintenance of your BootOps more difficult since its less visible (You have to dig into the code). Instead, you should prefer the use of lifecycle events for managing ordering of events.  For example, if logic A needs to executed before logic B, create a new event representing the completion of logic A for which logic B can listen.

***

**More Coming Soon!**