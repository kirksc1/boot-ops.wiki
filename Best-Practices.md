If you find that starting your BootOps implementation feels a little daunting, take a look at these best practices to help keep your implementation decoupled and prepared for whatever infrastructure changes come your way.

## Each aspect of infrastructure that the Item affects should have its own Attribute.
Since software infrastructure changes over time, its best to define specifics for each aspect of infrastructure with its own Attribute.  For example, if your BootOps process is managing the repository and build pipeline configuration for a source code project, define one attribute for your Git repo and a different one for your build pipeline service... even if its the same tool suite.  This enables the ability to move a portion of the infrastructure without affecting a broader set of the process.

## Validate the appropriate Attribute(s) are present before executing logic.
Choosing to apply configuration for an Item to a piece of infrastructure should always start with confirming that the Item contains the appropriate Attribute(s).  **DO NOT ASSUME ANYTHING.** For example, a piece of converge logic to apply an integration between a specific Git repo and a specific pipeline tool should only execute if the Item has an Attribute for the Git repo and an Attribute for the pipeline tooling (otherwise no-op).  This enables migration to new infrastructure/tooling with little or no impacts.

## More Coming Soon!