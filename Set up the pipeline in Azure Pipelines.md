## 5 Set up the pipeline in Azure Pipelines

1. Go to **Pipelines**, and then select **New pipeline**.

1. Do the steps of the wizard by first selecting **GitHub** as the location of your source code.

1. You might be redirected to GitHub to sign in. If so, enter your GitHub credentials.

1. When you see the list of repositories, select your repository.

1. You might be redirected to GitHub to install the Azure Pipelines app. If so, select **Approve & install**.

1. When the **Configure** tab appears, select `.pipelines/azure-pipelines.yml`.

## 5.1 Add pipeline variables

1. In Azure DevOps, go to your project.

1. Under Pipelines, select Library.

1. Select + Variable group.

1. Under Properties, enter **Release** for the variable group name.

1. Add the following variables - 

    |Variable name  | Value  |
    |---------|---------|
    |ServiceConnectionName     |    AzureSamples     |
    |ResourceGroupName     |    azure-samples-rg     |
    |EnvironmentType     |    nonprod     |
    |DeployStorageAccount     |    true     |
