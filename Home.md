# CAP Upload Validation package

## Overview
The `cap_upload_validator` package is designed to validate AnnData files during the upload process. We isolated this code so the user can check if their AnnData files match CAP requirements without need to upload the file to the CAP servers. It performs a series of checks to ensure that the data file contains all the required components, such as a count matrix, valid embeddings, mandatory observation columns, and standard gene identifiers. If any issues are found, the package raises descriptive exceptions that allow clients to understand and correct the problems.

# Installation and Requirements

The package is published on PyPI and can be installed via:

```console
pip install -U cap-upload-validator
```

The package is designed for Python 3.9+. 

# API Documentation

## UploadValidator

The `UploadValidator` class performs a series of validations on the uploaded AnnData file to ensure it meets the required criteria.

```python 
class UploadValidator(adata_path: str) -> None
```
### Parameters

- `adata_path`: string, the path to the target AnnData file. 

### Properties
- `adata_path`: str, returns the path of the AnnData file.
- `organism`: str, returns the detected organism from the dataset. It is filled during validation.
- `ensembl_ids`: pandas.Index, returns a pandas Index of cleaned Ensembl IDs from the dataset with gene version removed.

### Methods

- `validate(report_success: bool = True) -> None`
Validates the input AnnData file. This method:
  - qwe



