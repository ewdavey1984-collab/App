## Proposal

### What is the root cause of that problem?

The report initially defaults to Date/ASC correctly. However, when switching from Total back to Date, `SortableHeaderText.tsx` defaults inactive column headings to descending order.

An automated regression test reproduced this behaviour:

- Expected: date, asc
- Received: date, desc

### What changes do you think we should make in order to solve the problem?

Introduce an optional report-specific ascending default through `MoneyRequestReportTableHeader`, `SortableTableHeader` and `SortableTableHeading`.

Apply it only when directly clicking an inactive Date heading, preserving active-column toggling, explicit menu selections and sorting behaviour in other tables.

Local verification:

- Regression failed before the fix and passed afterwards.
- All 29 tests across five suites passed.
- Git diff validation passed.

This investigation overlaps with an earlier proposal. The original RBR scenario and explicit menu interactions still require further validation. Please confirm whether returning from Total to Date is within the intended scope.

### What alternative solutions did you explore? (Optional)

I tested overriding the sort direction in the report header callback but rejected that approach because it could override explicit descending menu selections.

The scoped heading implementation avoids that problem by leaving the menu callback unchanged.

Prepared with AI assistance and tested locally.
