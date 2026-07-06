# Lab 02 - Connect, Clean, Union, Join, and Relate Data

## Objectives

- Validate data types.
- Create a relationship between sales and targets.
- Explain when to use joins, relationships, and unions.

## Steps

### Step 1 - Inspect fields

Check:

| Field | Expected role |
| --- | --- |
| Order ID | Dimension |
| Order Date | Date |
| Region | Dimension |
| Enrolments | Measure |
| Revenue | Measure |
| Satisfaction | Measure |

### Step 2 - Add target data

1. Add `course_targets.csv` to the data source.
2. Relate `course_sales` to `course_targets` on `Course`.
3. Confirm the relationship uses matching course names.

### Step 3 - Create target comparison view

1. Drag `Course` to Rows.
2. Drag `Revenue` to Columns.
3. Drag `Target Revenue` to Columns.
4. Use side-by-side bars or dual axis if your instructor approves.
5. Rename the sheet `Revenue vs Target`.

### Step 4 - Explain data modeling choices

Complete:

| Method | When to use |
| --- | --- |
| Relationship | Tables have different grain and should stay flexible |
| Join | Tables should become one combined table at query time |
| Union | Tables have same columns and should be stacked |
| Extract | Need snapshot or performance improvement |
| Live connection | Need current data from source |

### Step 5 - Data quality check

Create a sheet showing:

- Count of `Order ID`.
- Distinct count of `Course`.
- Minimum and maximum `Order Date`.

## Deliverable

Submit:

- Screenshot of relationship view.
- `Revenue vs Target` worksheet.
- Data modeling explanation table.
- Data quality summary.

