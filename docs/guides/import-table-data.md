# Import table data

## What you can do

Populate a Table block from a source document rather than retyping each value. Review
column mappings and the imported results before relying on them.

## Before you start

You must be allowed to edit the destination block. For an ordinary workbook, this means
being its author in an editable status, with the block not locked by validation.

Have a document in a format accepted by the upload control. Available formats depend
on the workflow.

## How to do it

1. Open the workbook in **Run** and select the Table block.
2. Use the table's **Import** action and select the source document.
3. Wait for document processing and import to finish. If processing fails, use the
   displayed error and retry options.
4. Review the imported rows against the source.
5. If a mapping-review notice appears, read its explanation and choose **Review Mapping**
   from the block's actions menu.
6. Check that the source columns are mapped to the intended destination attributes,
   especially attributes required for import. Correct the mappings as needed and repeat
   the import to review the resulting values.
7. Complete any remaining cells manually or use **Fill Missing Values** where available,
   then verify the results against the sources.
8. [Check and validate the block](check-and-validate.md).

## Uploading is not the same as importing

Attaching or replacing a Table input document stores and processes the file; that
action alone does not populate the table. Use **Import** or **Fill Missing Values**
explicitly. **Run Now** during a new Method run can perform initial population according
to the configured inputs.

## If the result needs attention

- **Required attribute not mapped:** review the source-to-destination mappings.
- **Low-confidence matches:** check that similarly named columns mean the same thing.
- **No columns mapped to this object:** confirm that the document's mappings target the
  intended table.
- **Empty cells:** supply missing values and their supporting information before
  checking or validating the table.

An import is not a guarantee of accuracy. Review both the mapping and the resulting data.
