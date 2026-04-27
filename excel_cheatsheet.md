# Excel Cheatsheet — Product & Business Analyst Edition

---

## 1. Mental Model: Excel as an Analytical Layer

```
Data Source (raw table / exported CSV)
            │
            ▼
    Power Query (ETL)         ← clean, reshape, merge tables
            │
            ▼
    Data Model / Tables       ← structured, named, auto-expanding
            │
       ┌────┴────┐
       ▼         ▼
  PivotTables  Formulas       ← aggregate & calculate
       │         │
       └────┬────┘
            ▼
         Charts / Dashboard   ← communicate insights
```

---

## 2. Formula Anatomy

```
= FUNCTION ( argument1 , [optional_arg] , argument2 )
│                                                    │
└── always starts with =                             └── close paren

Reference types:
  A1      → relative (moves when copied)
  $A$1    → absolute (locked row & col)
  $A1     → mixed: col locked, row moves
  A$1     → mixed: row locked, col moves

Press F4 to cycle through reference types
```

---

## 3. Lookup Functions — Decision Tree

```
Need to look up a value?
        │
        ├── Single column lookup, exact match?
        │       └── XLOOKUP (modern) or INDEX/MATCH (universal)
        │
        ├── Return multiple columns from one lookup?
        │       └── XLOOKUP with array return range
        │
        ├── Lookup on multiple conditions?
        │       └── XLOOKUP with lookup_value = A1&B1 (concatenate)
        │           or INDEX / MATCH / MATCH (2D)
        │
        ├── Return all matching rows (not just first)?
        │       └── FILTER function (Excel 365)
        │
        └── Stuck on legacy Excel?
                └── VLOOKUP (col must be to the right) as last resort
```

### XLOOKUP — The Modern Standard
```excel
=XLOOKUP(lookup_value, lookup_array, return_array, [if_not_found], [match_mode], [search_mode])

-- Exact match
=XLOOKUP(A2, Users[UserID], Users[Revenue], "Not Found")

-- Approximate / range lookup (pricing tiers)
=XLOOKUP(B2, Tiers[MinRev], Tiers[Tier], "Unknown", 1)   -- match_mode 1 = next larger

-- Return multiple columns at once
=XLOOKUP(A2, Users[UserID], Users[[Name]:[Segment]:[Revenue]])

-- Reverse search (find last occurrence)
=XLOOKUP(A2, Events[UserID], Events[Date], , 0, -1)
```

### INDEX / MATCH — Universal (works in all Excel versions)
```excel
=INDEX(return_range, MATCH(lookup_value, lookup_array, 0))

-- Example
=INDEX(Users[Revenue], MATCH(A2, Users[UserID], 0))

-- 2D lookup (row + column)
=INDEX(DataTable, MATCH(row_val, RowHeaders, 0), MATCH(col_val, ColHeaders, 0))

-- Multiple criteria (Ctrl+Shift+Enter in old Excel)
=INDEX(C:C, MATCH(A2&B2, D:D&E:E, 0))        -- array formula
```

### VLOOKUP (Legacy — know the limitations)
```excel
=VLOOKUP(lookup_value, table_array, col_index_num, [range_lookup])

=VLOOKUP(A2, $F$2:$H$100, 2, FALSE)   -- FALSE = exact match

-- Limitations:
-- ✗ Lookup column must be leftmost
-- ✗ Fragile — inserting columns breaks col_index_num
-- ✗ Only returns first match
-- Use XLOOKUP or INDEX/MATCH instead
```

---

## 4. Conditional & Logical Functions

```excel
-- IF
=IF(A2>100, "High", IF(A2>50, "Mid", "Low"))          -- nested IF

-- IFS (cleaner multi-condition)
=IFS(A2>=500,"Enterprise", A2>=100,"Mid-Market", A2>=10,"SMB", TRUE,"Free")

-- AND / OR
=IF(AND(A2>100, B2="Active"), "Target", "Other")
=IF(OR(A2="Pro", A2="Enterprise"), "Paid", "Free")

-- IFERROR / IFNA
=IFERROR(VLOOKUP(A2, Table, 2, 0), "Not Found")
=IFNA(XLOOKUP(A2, range, range), 0)

-- SWITCH (like CASE WHEN)
=SWITCH(A2, "US","North America", "CA","North America", "UK","EMEA", "Other")
```

---

## 5. Aggregation & Database Functions

```excel
-- SUMIF / COUNTIF / AVERAGEIF  (single condition)
=SUMIF(Segment_col, "Enterprise", Revenue_col)
=COUNTIF(Status_col, "Active")
=AVERAGEIF(Country_col, "US", LTV_col)

-- SUMIFS / COUNTIFS / AVERAGEIFS  (multiple conditions)
=SUMIFS(Revenue_col, Segment_col,"Enterprise", Country_col,"US")
=COUNTIFS(Status_col,"Active", Plan_col,"Pro", Created_col,">="&DATE(2024,1,1))

-- MAXIFS / MINIFS  (Excel 2019+)
=MAXIFS(Revenue_col, Segment_col, "Enterprise")

-- SUMPRODUCT — weighted sums, multiplying arrays
=SUMPRODUCT(Units_col * Price_col)
=SUMPRODUCT((Segment_col="Pro") * Revenue_col)   -- conditional sum without helper col

-- AGGREGATE — ignore errors/hidden rows
=AGGREGATE(9, 5, Revenue_col)   -- 9=SUM, 5=ignore hidden rows
```

---

## 6. Date & Time Functions

```excel
TODAY()              -- current date
NOW()                -- current datetime
DATE(2024,1,1)       -- construct a date
YEAR(A2)             -- extract year
MONTH(A2)            -- extract month
DAY(A2)
WEEKDAY(A2, 2)       -- day of week (2=Mon=1)
WEEKNUM(A2)
EOMONTH(A2, 0)       -- last day of same month
EOMONTH(A2, -1)+1    -- first day of same month
EDATE(A2, 3)         -- add 3 months
DATEDIF(start, end, "Y")   -- years between (also "M","D")
NETWORKDAYS(start, end)    -- working days between

-- Days since signup
=TODAY() - B2

-- Month label
=TEXT(A2, "MMM-YYYY")   → "Jan-2024"

-- Quarter
="Q" & INT((MONTH(A2)-1)/3+1) & "-" & YEAR(A2)
```

---

## 7. Text Functions

```excel
LEFT(A2, 3)              -- first 3 chars
RIGHT(A2, 4)             -- last 4 chars
MID(A2, 5, 3)            -- 3 chars starting at position 5
LEN(A2)                  -- character count
FIND("@", A2)            -- position of "@" (case-sensitive)
SEARCH("pro", A2)        -- position (case-insensitive)
TRIM(A2)                 -- remove extra spaces
UPPER/LOWER/PROPER(A2)
SUBSTITUTE(A2, "-", "")  -- replace all dashes with nothing
CONCAT(A2, " ", B2)      -- join strings
TEXTJOIN(", ", TRUE, A2:A10)  -- join range with delimiter

-- Extract domain from email
=MID(A2, FIND("@",A2)+1, LEN(A2))

-- Extract first word
=LEFT(A2, FIND(" ",A2)-1)
```

---

## 8. Excel 365 Dynamic Array Functions

```excel
-- FILTER — return rows meeting criteria
=FILTER(Table[UserID]:Table[Revenue], Table[Segment]="Enterprise", "None")

-- SORT / SORTBY
=SORT(range, col_index, -1)               -- sort descending
=SORTBY(data_range, sort_by_range, -1)    -- sort by another column

-- UNIQUE
=UNIQUE(Table[Country])                   -- deduplicated list

-- SEQUENCE — generate number series
=SEQUENCE(12, 1, 1, 1)      -- 1 to 12

-- XLOOKUP returning arrays feed into other functions
=SUM(XLOOKUP(A2, Users[ID], Users[[Rev1]:[Rev2]:[Rev3]]))

-- Combine: top 5 users by revenue
=TAKE(SORTBY(Users[UserID], Users[Revenue], -1), 5)
```

---

## 9. PivotTables — Full Workflow

```
Step 1: Format data as Table (Ctrl+T)
Step 2: Insert → PivotTable
Step 3: Drag fields:
         Rows    → dimension to group by (Segment, Country)
         Columns → second dimension (Quarter)
         Values  → metric (Revenue → Sum, UserID → Count)
         Filters → slicer for interactivity

Key PivotTable techniques:
┌─────────────────────────────────────────────────────┐
│ Right-click value → Show Values As:                 │
│   % of Grand Total  → share of total                │
│   % of Row Total    → row-level breakdown           │
│   Running Total     → cumulative                    │
│   Difference From   → MoM / YoY delta               │
│   % Difference From → % change                      │
└─────────────────────────────────────────────────────┘

Calculated Field (custom metric in pivot):
  PivotTable Analyze → Fields, Items → Calculated Field
  = Revenue / Sessions            (ARPS)
  = Churned_Users / Start_Users   (Churn Rate)

Group dates automatically:
  Right-click a date cell → Group → select Month/Quarter/Year
```

---

## 10. Power Query (ETL — Get & Transform)

```
Access: Data → Get Data → From Table/Range  (or From File/Database)

Common transformations:
┌────────────────────────────────────────────┐
│ Remove Duplicates                          │
│ Filter Rows (like WHERE in SQL)            │
│ Group By (like GROUP BY in SQL)            │
│ Merge Queries (like JOIN in SQL)           │
│ Append Queries (like UNION)                │
│ Pivot / Unpivot columns                   │
│ Add Custom Column (M formula language)     │
│ Replace Values / Errors                   │
│ Split Column by delimiter                 │
│ Change Type (auto-detect or manual)       │
└────────────────────────────────────────────┘

Refresh all queries: Data → Refresh All  (or Ctrl+Alt+F5)

M language snippet — custom column:
= if [Revenue] > 500 then "Enterprise" else if [Revenue] > 100 then "Mid" else "SMB"
```

---

## 11. Chart Selection Guide

```
What to show?
    │
    ├── Comparison over time → Line chart
    │
    ├── Comparing categories → Bar chart (horizontal) / Column chart (vertical)
    │
    ├── Part of whole (few items) → Pie / Donut (≤5 segments max)
    │
    ├── Part of whole (stacked over time) → Stacked bar/column
    │
    ├── Distribution → Histogram or Box & Whisker
    │
    ├── Relationship between 2 metrics → Scatter plot
    │
    ├── Two metrics on different scales → Combo (bar + line, dual axis)
    │
    └── Geographic data → Map chart (Excel 365)

Chart best practices:
  • Remove gridlines (or lighten to 15% gray)
  • Direct labels instead of legend when possible
  • Sort bars by value (not alphabetically)
  • Start y-axis at 0 for bar/column charts
  • Use consistent, minimal color palette
  • Add data labels on final bar of a series
```

---

## 12. Keyboard Shortcuts — Power User

```
Navigation & Selection:
  Ctrl+End         → last cell with data
  Ctrl+Shift+End   → select to last cell
  Ctrl+Space       → select entire column
  Shift+Space      → select entire row
  Ctrl+*           → select current region

Editing:
  Ctrl+D           → fill down
  Ctrl+R           → fill right
  Alt+Enter        → new line within cell
  F2               → edit cell
  F4               → toggle $absolute reference
  Ctrl+`           → show formulas (toggle)

Data:
  Ctrl+T           → format as Table
  Alt+D+F+F        → toggle AutoFilter
  Ctrl+Shift+L     → toggle Filter
  Alt+A+T          → Remove Duplicates

Pivot:
  Alt+N+V          → Insert PivotTable
  Alt+JT+I+F       → Calculated Field

Analysis:
  Alt+F1           → create chart from selection
  F5 → Special     → go to special cells (blanks, formulas, etc.)
```

---

## 13. Dashboard Design Framework

```
Layout (left-to-right reading flow):

┌──────────────────────────────────────────────────────┐
│  TITLE & DATE RANGE                    [Slicer: Seg] │
├──────────┬──────────┬──────────┬───────────────────  │
│ KPI Card │ KPI Card │ KPI Card │  KPI Card           │
│ Revenue  │ Users    │ Conv%    │  Churn%             │
├──────────┴──────────┴──────────┴───────────────────  │
│  Trend Chart (line — main story)                     │
├────────────────────────┬───────────────────────────  │
│  Breakdown (bar chart) │  Detail Table (top 10)      │
└────────────────────────┴───────────────────────────  │

Rules:
  1. One primary insight per dashboard
  2. 3–5 KPIs max in header row
  3. Most important chart largest and top-left
  4. Consistent color: 1 accent color + grays
  5. Use cell formatting (no borders chaos)
  6. Protect sheet, lock data ranges
  7. All charts linked to one date slicer
```

---

## 14. Common Product Metrics Formulas

```excel
-- Conversion Rate
= Conversions / Visitors

-- Month-over-Month Growth
= (Current_Month - Prior_Month) / Prior_Month

-- Churn Rate (monthly)
= Churned_Users / Start_of_Month_Users

-- Net Revenue Retention (NRR)
= (Starting_MRR + Expansion - Contraction - Churn) / Starting_MRR

-- LTV (simple)
= ARPU * (1 / Churn_Rate)

-- CAC Payback Period (months)
= CAC / (ARPU * Gross_Margin)

-- DAU/MAU Stickiness
= DAU / MAU

-- Feature Adoption Rate
= Users_Using_Feature / Total_Active_Users
```
