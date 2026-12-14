# Check and validate content

## What you can do

Evaluate a block against its configured rules, investigate failures and record that you
have reviewed its content.

**Checking** evaluates rules. **Validating** records the human review decision.
An automatic check does not mark a block as validated.

## Before you start

You need permission to edit and validate the block. For an ordinary workbook, this is
the author's task in an editable status. Validation cannot be changed while the
workbook is Awaiting Approval or Approved.

## How to do it

1. Open the workbook in **Run** and select a block.
2. Read the content and inspect its sources. Correct anything incomplete or unsupported.
3. Open the block's validation details and supply missing required inputs.
4. For a Table, fill every cell for every row and configured attribute before checking.
5. Run the block's **Check** action.
6. Review each result and its explanation. Correct failing content and re-check.
7. Once the validation requirements are satisfied, choose **Mark as Validated**.
8. Repeat for each remaining block.

## If validation is unavailable

Review the explanation shown by the block. Common blockers include:

- A missing required document.
- An empty cell in a Table.
- A failing Mandatory rule.
- A workbook status or block lock that prevents changes.

Advisory or Warning failures do not themselves block validation, but you should review
their meaning before accepting the content. Optional documents do not block validation.

## What happens next?

When every block is validated and the workbook contains at least one block, a Draft
workbook becomes Validated. A completion percentage alone is not permission to approve.

The author can submit eligible work for
[review and approval](review-and-approve.md). Self-approval is available only when the
workbook's approval type permits it; it does not bypass a required reviewer.

Validated blocks are locked against editing. If changes are needed, use the permitted
reset action before editing and validate the revised content again. For a submitted
workbook, the author must first withdraw it from approval. Approved content is read-only.
