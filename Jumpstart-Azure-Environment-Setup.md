## Purpose
Set up Azure resources to prepare for hosting Jumpstart as a web application. This project will use Azure App Services with Windows hosting and Node.js. PostgreSQL will remain local during the initial development phase.

## Creating Azure Resources

1. Sign into the Azure portal.
2. Search for "Resource groups" and select "Create"
3. Configure the resource group:
     * Subscription - Azure subscription 1
     * Resource group - Jumpstart
     * Region - Central US
4. Select "Review + Create", then "Create."

## Configure Application Hosting

1. Search for "App Services" and select "Create Web App."
2. Configure the following settings:
     * Subscription - Free tier
     * Resource group - Jumpstart
     * Web App name - Jumpstart
     * Publish - Code
     * Runtime - Node.js 
     * Operating system - Windows 
     * Region - Central US
     * App Service plan - Jumpstart
     * Pricing tier - Free F1
3. Keep the default networking settings and skip optional monitoring
4. Select "Review + create", review the estimated cost, and select "Create."

The Web App name has to be globally unique. Verified the selected pricing tier before deployment because other resources or usage may cause charges.

## Verify the Environment

1. Open the Web App in the Azure portal.
2. Confirm the resource group, Windows operating system, Node.js runtime, and pricing tier.
3. Confirm the resource status and locate the assigned "Default domain."
4. Record the configuration and any issues.

The default domain resembles:

jumpstart-etgkghcvewhaeqf7.centralus-01.azurewebsites.net

The assigned domain confirms that a URL exists; application functionality will not be verified until the application is deployed.
