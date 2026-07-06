# Lab 05 - Calculations, Table Calculations, and Parameters

## Objectives

- Create calculated fields.
- Use table calculations.
- Create and apply a parameter.

## Steps

### Step 1 - Create net revenue

Create calculated field:

```text
Net Revenue = [Revenue] - [Discount]
```

Build a sheet with `Course` and `Net Revenue`.

### Step 2 - Create revenue per enrolment

Create:

```text
Revenue per Enrolment = SUM([Revenue]) / SUM([Enrolments])
```

Add it to a table by `Course`.

### Step 3 - Create target achievement

Create:

```text
Revenue Target Achievement = SUM([Revenue]) / SUM([Target Revenue])
```

Format as percentage.

### Step 4 - Add running total

1. Build monthly revenue.
2. Add a table calculation for running total.
3. Rename the sheet `Running Revenue`.

### Step 5 - Create revenue threshold parameter

1. Create parameter `Revenue Threshold`.
2. Data type: integer or float.
3. Current value: `10000`.
4. Create calculated field:

```text
Above Threshold = SUM([Revenue]) >= [Revenue Threshold]
```

5. Use it on Color.

## Deliverable

Submit:

- Calculated field notes.
- Revenue per enrolment table.
- Target achievement view.
- Running total screenshot.
- Parameter screenshot.

