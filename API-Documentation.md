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

### Examples

```console
>>> from cap_upload_validator import UploadValidator
>>> uv = UploadValidator("multiple_error.h5ad")
>>> uv.validate()
Traceback (most recent call last):
  File "<python-input-2>", line 1, in <module>
    uv.validate()
    ~~~~~~~~~~~^^
  File "/home/rm/.pyenv/versions/scTab/lib/python3.13/site-packages/cap_upload_validator/upload_validator.py", line 59, in validate
    raise self.multi_exception
cap_upload_validator.errors.CapMultiException: CapMultiException:
AnnDataFileMissingCountMatrix: DataFile Incorrect format: raw data matrix is missing in .raw.X or .X.
AnnDataMissingEmbeddings:
        The embedding is missing or is incorrectly named: embeddings must be a [n_cells x 2]
        numpy array saved with the prefix X_, for example: X_tsne, X_pca or X_umap.

AnnDataMisingObsColumns:
            Required obs column(s) missing: file must contain
            'assay', 'disease', 'organism' and 'tissue' fields with valid values,
            see (link to obs section of upload requirements) for more information.

AnnDataNonStandardVarError:
            File does not contain valid ENSEMBL terms in var.
            We currently support Homo sapiens and Mus musculus.
            In the case of multiple species in the dataset, orthologous Homo sapiens genes are required.
            If there are other species you wish to upload to CAP, please contact
            support@celltype.info and we will work to accommodate your request.

>>>
```