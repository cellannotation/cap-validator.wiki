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
  - Checks if the file has a proper `.h5ad` extension.
  - Calls internal methods to check the count matrix, embeddings, obs columns, and var index.
  - Raises a `CapMultiException` if any validation errors are encountered.
  - Print success message if `report_success=True`; otherwise, silently finish validation if no errors are found.
