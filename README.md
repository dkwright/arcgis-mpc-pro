# arcgis-mpc-pro

A Jupyter notebook for creating ArcGIS Pro connection files for **Microsoft Planetary Computer Pro (MPC Pro)** GeoCatalog collections.

## Overview

MPC Pro integrates with ArcGIS Pro via two connection files:

- **`.acs`** — ArcGIS Cloud Storage connection file that points to the Azure Blob Storage container backing a GeoCatalog STAC collection, using a SAS token endpoint for authentication.
- **`.astac`** — ArcGIS STAC connection file that points to the GeoCatalog STAC API and links to the `.acs` file for storage access.

The notebook [`notebooks/manage-mpc-pro-connections.ipynb`](notebooks/manage-mpc-pro-connections.ipynb) automates the creation of both files.

## Prerequisites

| Requirement | Notes |
|---|---|
| **ArcGIS Pro** | Required for `arcpy`. Full functionality (STAC connection file) requires ArcGIS Pro ≥ 3.7.0. Earlier versions support GeoCatalog authentication and ACS file creation. |
| **Python** (ArcGIS Pro environment) | `arcpy` is only available in the ArcGIS Pro conda environment |
| **Azure CLI** (optional) | Used for credential-free authentication; falls back to interactive browser or device code |
| **MPC Pro GeoCatalog** | Access to an Azure GeoCatalog instance |

### Python packages

> **Important:** Do **not** install packages directly into the default ArcGIS Pro conda environment. Instead, [clone it first](https://pro.arcgis.com/en/pro-app/latest/arcpy/get-started/work-with-python-environments.htm) and work in the clone to avoid breaking the managed environment.

Install the additional dependencies into your cloned ArcGIS Pro environment using `conda`, which handles ArcGIS-specific dependency constraints better than pip:

```bash
conda install -c conda-forge azure-identity requests
```

If a package is not available on `conda-forge`, fall back to pip:

```bash
pip install -r requirements.txt
```

> **Note:** `arcpy` ships with ArcGIS Pro and cannot be installed via pip or conda — it is intentionally excluded from `requirements.txt`. See the [ArcGIS Pro Python environment docs](https://pro.arcgis.com/en/pro-app/latest/arcpy/get-started/what-is-conda.htm) for more details.

## Configuration

Open the notebook and set the variables in the first code cell:

| Variable | Description | Example |
|---|---|---|
| `arcgis_authname` | Connection Name of your external auth provider in ArcGIS Pro > Options > Authentication | `"your_arcgispro_auth_connection_name"` |
| `output_folder` | Folder where `.acs` and `.astac` files will be written | `r"C:\projects\my-output"` |
| `acs_file_name` | File name for the ACS file | `"MPC_Pro.acs"` |
| `astac_file_name` | File name for the ASTAC file | `"MPC_Pro.astac"` |
| `GEOCATALOG_URL` | Full URL of your GeoCatalog instance | `"https://geocatalog.<id>.<region>.geocatalog.spatio.azure.com"` |
| `COLLECTION_ID` | ID of the STAC collection to connect to | `"your_collection_name"` |
| `API_VERSION` | MPC Pro API version | `"2025-04-30-preview"` |

## Authentication

The notebook tries the following credential methods in order:

1. **Azure CLI** — runs silently if you are already logged in (`az login`)
2. **Interactive browser** — opens a browser sign-in window
3. **Device code** — prints a code to paste at `microsoft.com/devicelogin`

To target a specific tenant or app registration, set `TENANT_ID` and/or `CLIENT_ID` in the second code cell before running it.

## Usage

1. Clone the repository and open `notebooks/manage-mpc-pro-connections.ipynb` in ArcGIS Pro or VS Code (with the ArcGIS Pro Python kernel selected).
2. Set the configuration variables in the first code cell.
3. Run all cells. The notebook will:
   - Authenticate to the GeoCatalog STAC API.
   - Fetch collection metadata to derive the storage account and container names.
   - Create the `.acs` file using `arcpy.management.CreateCloudStorageConnectionFile` (available in all supported ArcGIS Pro versions).
   - Create the `.astac` file using `arcpy.CreateSTACConnectionFile` (**requires ArcGIS Pro ≥ 3.7.0**).
4. Add the generated `.astac` file as a STAC connection in ArcGIS Pro.

## References

- [Connect ArcGIS Pro to Microsoft Planetary Computer Pro](https://learn.microsoft.com/en-us/azure/planetary-computer/create-connection-arc-gis-pro)
- [ArcGIS Pro: Create Cloud Storage Connection File](https://pro.arcgis.com/en/pro-app/latest/tool-reference/data-management/create-cloud-storage-connection-file.htm)
