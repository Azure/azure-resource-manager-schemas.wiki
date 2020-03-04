When authoring an Azure Resource Manager template, each Azure resource is validated against a known good resource schema. These schemas are created from the Azure REST specification, also known as the OpenAPI specs. Without a resource schema, the resource cannot be validated.

For some Azure resource providers, the OpenAPI spec to resource schema process is automated. A full list of these resource providers can be found [here](https://github.com/Azure/azure-resource-manager-schemas/projects/1). For others, the process is not yet automated and in many cases, a schema has not been generated for all possible resource versions.

What this means to you is that a template may be crafted with a known good resource version, however, the tools will throw a warning that the resource API version must be updated. The resource is also not validated. This is a good indication that a resource schema has not been generated.

If you are ok with updating the resource apiVersion, select one of the alternates. Doing so will update the resource to a version with a known good schema and the tools will provide full validation and IntelliSense. If you are not ok with updating the apiVersion, please open an issue on the [Azure Resource Schemas GitHub repository](https://github.com/Azure/azure-resource-manager-schemas).

We are working hard to automate the process across all resource providers and apologize for any inconvenience.