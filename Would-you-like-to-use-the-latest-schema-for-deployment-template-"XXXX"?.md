There are currently three valid Azure schemas for use with deployment templates targeted toward resource group deployment:

  https://schema.management.azure.com/schemas/2014-04-01-preview/deploymentTemplate.json#
  https://schema.management.azure.com/schemas/2015-01-01/deploymentTemplate.json#
  https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#

The first two schemas are still valid but will not include all Azure resource types and API versions going forward, in order to minimize the performance impact of a large number of resources on many current JSON tools. The Azure Resource Manager (ARM) Tools extension is able to handle a large number of resource types and API versions in the newest schema because it has knowledge about Azure that allows it to prune the validation tree based on individual resource types and versions.

For those using this extension, the most recent version (2019-04-01) of deploymentTemplate.json is recommended, and will ask to automatically make the change for you.  If you are sharing the code with other tools, you may need to do some testing to make sure they can handle the newer schema.

If you never wish to see this prompt for any template file, you can disable it by setting `azureResourceManagerTools.checkForLatestSchema` to `false` in VS Code's settings.