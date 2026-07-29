# Power BI DAX Measures for Superstore Sales Dashboard and Reports

This document contains some of the more complex DAX measures used to create the Superstore Sales Dashboard and Reports.  I did not include all of the DAX measures as they are in the pbix file in the repository and many of the DAX measures are redundant in nature.

## Key Measures

### Previous Year Sales

This measure calculates the previous years sales from the date selected in the slicer.  Since the dataset is from 2014 thru 2017 instead of ending in 2026 a simple SAMEPERIODLASTYEAR function would not work

```DAX
Previous Year Sales = 
VAR SelectedStartDate =
    MIN ( DimDate[Date] )
VAR SelectedEndDate =
    MAX ( DimDate[Date] )
VAR PreviousStartDate =
    EDATE ( SelectedStartDate, -12 )
VAR PreviousEndDate =
    EDATE ( SelectedEndDate, -12 )
RETURN
    CALCULATE (
        [Total Sales],
        REMOVEFILTERS ( DimDate ),
        DATESBETWEEN (
            DimDate[Date],
            PreviousStartDate,
            PreviousEndDate
        )
    )
```

### YoY Sales %

This calculates the sales from the date selected vs. the same period from the previous year

```DAX
YoY Sales % = 
VAR CurrentSales =
    [Total Sales]
VAR PreviousSales =
    [Previous Year Sales]
RETURN
    IF (
        NOT ISBLANK ( PreviousSales ),
        DIVIDE (
            CurrentSales - PreviousSales,
            PreviousSales
        )
    )
```

### YoY Sales Reference Label

This creates a ▲ icon based on the percentage of the YoY Sales % measure.  ▲ for positive change, ▼ for negative

```DAX
YoY Sales Reference Label = 
VAR ChangePercentage =
    [YoY Sales %]
VAR Arrow =
    SWITCH (
        TRUE (),
        ISBLANK ( ChangePercentage ), BLANK (),
        ChangePercentage > 0, UNICHAR ( 9650 ),
        ChangePercentage < 0, UNICHAR ( 9660 ),
        UNICHAR ( 8212 )
    )
RETURN
    IF (
        ISBLANK ( ChangePercentage ),
        BLANK (),
        Arrow & " " & FORMAT ( ChangePercentage, "0.0%;-0.0%;0.0%" )
    )
```

### YoY Sales Color

Provides conditional formatting for the reference label.  Green for positive, red for negative and black for no change.

```DAX
YoY Sales Color = 
VAR ChangePercentage =
    [YoY Sales %]
RETURN
    SWITCH (
        TRUE (),
        ISBLANK ( ChangePercentage ), "#808080",
        ChangePercentage > 0, "#008000",
        ChangePercentage < 0, "#C00000",
        "#808080"
    )
```

### Cumulative Revenue

This is one of the measures I utilized to create the Pareto (80/20) analysis. In this scenario I first have to calculate the cumulative revenue starting with the top selling sub-category to help determine where the TopN% of sales come from in other measures.

```DAX
Cumulative Revenue = 
IF(
    ISINSCOPE(DimProduct[SubCategory]),
    CALCULATE(
        [Total Sales],
        TOPN([Dynamic SubCategory Rank],
        ALLSELECTED(DimProduct[SubCategory]),
        [Total Sales])
    ),
    [Total Sales])
```

### Dynamic Subcategory Rank

This measure calculates the ranking of sub-categories by total sales dynamically

```DAX
Dynamic SubCategory Rank = 
VAR SubCategoryRank =
    RANKX(
        ALLSELECTED(DimProduct[SubCategory]),
        [Total Sales],
        ,
        DESC,
        DENSE
    )
RETURN
    IF(
        ISINSCOPE(DimProduct[SubCategory]),
        SubCategoryRank,
        BLANK()
    )
```

### Cutoff Subcategory

This measure was used to calculate what sub-category hits the 'cutoff point based on cumulative revenue %.  In this instance the parameter is set to determine how many sub-categories does 80% of our revenue come from.  This DAX measure determines that 78% of our revenue come from the top-8 sub-categories.  The cut-off is set at 78% at the 'copiers' sub-category because the next sub-category is 'bookcases' and that accumulates to 83% of our revenue and that is above our 80% threshold.

```DAX
_Cutoff SubCategory = 
VAR TargetPercentage =
    [Pareto Value]

VAR ClosestSubCategory =
    TOPN(
        1,
        ADDCOLUMNS(
            SUMMARIZE(
                ALLSELECTED(DimProduct),
                DimProduct[SubCategory]
            ),
            "CumulativeRevenuePercent",
                [Cumulative Revenue %],
            "Difference",
                ABS(
                    [Cumulative Revenue %] -
                    TargetPercentage
                )
        ),
        [Difference],
        ASC
    )

RETURN
    MAXX(
        ClosestSubCategory,
        DimProduct[SubCategory]
    )
---


### Cutoff Cumulative Revenue

This measure determines the cutoff of cumulative revenue to meet the parameter threshold (in this case 80% of total revenue)

```DAX
_Cutoff Cumulative Revenue = 
VAR ClosestSubCategory = [_Cutoff SubCategory]
RETURN
IF(
    SELECTEDVALUE('DimProduct'[SubCategory])=ClosestSubCategory,
    [Cumulative Revenue],
    BLANK()
)
```


### Cutoff Cumulative Revenue
