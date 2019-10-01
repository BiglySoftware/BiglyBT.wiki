# Date Formats

There are various columns within the Library views that show dates, for example 'Date Added' and 'Date Completed'. By default BiglyBT uses a set of predefined formats to show these dates and selects an appropriate one based on the width of the column.

This behaviour can be over-ridden for all columns via `Options->Interface->Tables: Custom Date Format` and for specific columns by right-clicking on the column header and selecting the `Date Format` item.

Date formats use the Java data format conventions, see [docs.oracle.com](https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html) for reference.

