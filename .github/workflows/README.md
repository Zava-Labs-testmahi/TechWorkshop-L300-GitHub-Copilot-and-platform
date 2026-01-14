# Minimal GitHub Actions Workflow: .NET App Container Build & Deploy

This repository includes a minimal workflow to build and deploy the .NET app as a container to Azure App Service using GitHub Actions.

## Setup Instructions

1. **Configure GitHub Secrets** (in your repository settings > Secrets and variables > Actions > Secrets):
   - `AZURE_CLIENT_ID`: Azure service principal client ID
   - `AZURE_TENANT_ID`: Azure tenant ID
   - `AZURE_CLIENT_SECRET`: Azure service principal client secret
   - `AZURE_CONTAINER_REGISTRY`: ACR login server (e.g. `myacr.azurecr.io`)
   - `AZURE_WEBAPP_NAME`: Name of the App Service Web App
   - `AZURE_RESOURCE_GROUP`: Resource group of the App Service
   - `AZURE_SUBSCRIPTION_ID`: Azure subscription ID

2. **Configure GitHub Variable** (in your repository settings > Secrets and variables > Actions > Variables):
   - `IMAGE_NAME`: Name for the container image (e.g. `zava-storefront`)

3. **Trigger the Workflow**
   - Push to the `main` branch or run the workflow manually from the Actions tab.

The workflow will build the Docker image, push it to ACR, and deploy it to your Azure Web App.# GitHub Actions Deployment Configuration

This workflow builds a Docker container from the .NET app and deploys it to Azure Container App.

## Required GitHub Secrets

Navigate to your repository → **Settings** → **Secrets and variables** → **Actions** to configure:

### Secrets (encrypted values)

1. **ACR_USERNAME**: Azure Container Registry username
   - Get from: Azure Portal → your ACR → Access keys → Username

2. **ACR_PASSWORD**: Azure Container Registry password
   - Get from: Azure Portal → your ACR → Access keys → password/password2

3. **AZURE_CREDENTIALS**: Azure service principal credentials in JSON format
   ```bash
   az ad sp create-for-rbac --name "github-actions-sp" \
     --role contributor \
     --scopes /subscriptions/{subscription-id}/resourceGroups/{resource-group} \
     --sdk-auth
   ```
   Copy the entire JSON output and paste as the secret value.

### Variables (plain text values)

1. **AZURE_CONTAINER_REGISTRY**: Your ACR name (without .azurecr.io)
   - Example: `myregistry`

2. **CONTAINER_APP_NAME**: Your Azure Container App name
   - Get from: Azure Portal → your Container App → Overview → name

3. **RESOURCE_GROUP_NAME**: Your Azure resource group name
   - Example: `rg-zava-storefront-prod`

## Triggering the Workflow

The workflow runs automatically on:
- Push to `main` branch
- Manual trigger via **Actions** tab → **Build and Deploy** → **Run workflow**

## Verify Deployment

After the workflow completes, visit your Container App URL to verify the deployment.
