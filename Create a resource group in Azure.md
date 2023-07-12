## 2 Create a resource group in Azure

1. In the Visual Studio Code terminal, run the following command to sign in to Azure:

    ```azurecli
    az login
    ```

1. From the Cloud Shell, to list the regions that are available from your Azure subscription, run the following az account list-locations command.

    ```azurecli
    az account list-locations \
       --query "[].{Name: name, DisplayName: displayName}" \
       --output table
    ```

1. From the Name column in the output, select a region that's close to you.
1. Run az configure to set your default region. Replace <REGION> with the name of the region you selected. 

    ```azurecli
    az configure --defaults location=<REGION>
    ```
1. This example sets australiasoutheast as the default region:

    ```azurecli
    az configure --defaults location=australiasoutheast
    ```

1. Use a `az group create` command to create a resource group named *azure-samples-rg*.

    ```azurecli
    az group create --name azure-samples-rg --location australiasoutheast