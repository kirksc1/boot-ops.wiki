## Attributes
The BootOps Architecture is characterized by a couple key attributes.

### Extensibility
Through the SpringBoot Autoconfiguration mechanism, BootOps can be enriched to perform a wide range of capabilities.  That may include new item types, new attributes about items, new policies that apply to the items, and even new services that may operate on the item.

### Event-driven
Through the Spring application event mechanism, BootOps provides decoupling of components to reduce the likelihood that a change to one component will have negative impacts on others.  Components that need to operate on the item simply need to listen for the appropriate event within the business process.

## Business Process
The primary business process for BootOps is that of the "converge" command.  The command orchestrates the following basic process:
1. Instantiation - Read the manifest into an Item instance.
2. Initialization - Apply any data population policies to apply opinions to the Item.
3. Validation - Validate the Item data against process validation requirements.
4. Converge - Apply the Item data to infrastructure.
