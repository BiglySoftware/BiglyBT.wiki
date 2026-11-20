# Standard UI -vs- Classic UI

The "Classic UI" is the original user interface with tabs along the top for the main components such as "My Torrents", "Options" and "Subscriptions". It is maintained but no longer developed. Some features aren't available such as Device support, if you want this you need to switch to the Standard UI.

The "Standard  UI" has a Side Bar on the left to select the main components rather than along the top. The Side Bar also has various top level categories to group views. It supports more options such as Devices and transcoding.

You can actually make the Standard UI look similar to the Classic by configuring the [[Dashboard]] to show a Tab view (If you right-click on the Dashboard in the sidebar and select Examples->Classic Tab View this will set one up for you) and then

* Hide the Side Bar (F7 or View->Side Bar)
* Hide the Search Bar (View->Search Bar)
* Minimize the sub-tabs at the bottom of the Library (or disable altogether via Options->Interface->Tables [Library]: Show sub-tabs in Library views)

* Make any other configuration changes to align behaviour, e.g. "Options->Interface->Tables [Library]: Double click in torrent views"

If you want to open new views then show the Side Bar (F7), right-click on the view and select "Add To->Dashboard" and hide it again. Alternatively, since 4101_B22, you can enable the "Options->Interface->Display [Side Bar]: If the Side Bar is hidden and the Dashboard is active then add new entries to the Dashboard" option.

# Table Columns

Many tables in the interface (for example the Library views) have additional columns that are not visible by default. To add, remove and configure the table's columns right-click on one of the existing column headers and select 'Column Setup' to show the configuration dialog.

# Date and Time Formats

There are various columns within the Library views that show dates and times, for example 'Date Added' and 'Date Completed'. By default BiglyBT uses a set of predefined formats to show these dates and selects an appropriate one based on the width of the column.

This behaviour can be over-ridden for all columns via `Options->Interface->Tables: Custom Date Format` and for specific columns by right-clicking on the column header and selecting the `Date Format` item.

Date and time formats use the Java data and time format conventions, see [docs.oracle.com](https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html) for reference.

The column-specific date format is capable of supporting multiple formats based on the age of the item. This is done by separating the formats with a `;` and prefixing age related formats with `> number unit` (unit can be `d`, `w`, `m` or `y` to select day, week, month or year). An entry with no age prefix will be used as the default, if present, otherwise the table format applies. This is best explained with an example:

`>3m yyyy; >4w MM/yy; dd/MM/yy`

If the date is older than 3 months then only the year is shown, if older than 4 weeks (and less than 3 months) then month/year otherwise day/month/year.

# Format Overrides

Custom formatting is available for some user interface components such as rate display.

To allow flexibility and extensibility the format overrides are specified using a series of lines of the form

    <component name> : <format specification>

Component names currently defined are

    title.rate    Rate format for the main Vuze window title (when enabled)
    column.size   Column size formatting in library views

Format specifications define how the component's value is displayed. They are made up of a number of parameters separated by commas:

    format_specification: <format_parameters> (, <format_parameters>)*
    format_parameters: <format_parameter> (; <format_parameter>)*
    format_parameter: 

        units=<unit> (&<unit>)+
            [;hide=(y|n)] [;short=(y|n)] [;rate=(y|n)]
        format=<format_pattern>
            [;round=(up|down|halfup|halfdown)]

`format_pattern`: see link below

`unit: b|k|m|g|t`

Format patters are described here: [http://java.sun.com/docs/books/tutorial/i18n/format/decimalFormat.html](https://web.archive.org/web/20230315105617/http://java.sun.com/docs/books/tutorial/i18n/format/decimalFormat.html)

For example, to change the rate display used for the main Vuze window (and hence task-bar information) to just use kilobytes, hide the rate unit and show two decimal places

`title.rate: units=k;hide=y, format=0.00`

To show column sizes in MB with 3 decimal places and rounded up

`column.size: units=m, format=0.000;round=up`



# Searching

## View Filters

View filters are used to select which rows are shown in a tabular view by means of matching the filter against the row contents. 

At their most basic they will match a string against the default useful column. For example, in the Library view it will match against download name. In the Peers view it matches against client name.

Beyond basic matching most filter boxes have a tooltip that shows additional match capabilities. Hover your mouse over the search icon to activate this.

Selecting other data to match on is done by using a ":" prefix. There are two types of this
1) View specific prefixes. These are indicated in the tooltip, for example `c:` is available in the Library view to search comments
2) Column name prefixes. When available the tooltip indicates this. For these use a `<column name>:` prefix, e.g. "Description:" to search the "Description" column. The column name used is exactly as it appears in the column heading. Note that you can rename a column if this is more convenient.

Column prefix matching also supports numeric comparison, where available. To filter the "Size" column to values larger than 1GB use `size:>1G`. Be aware that this requires the column to support numeric matching - not all are currently configured to do so, if it appears not to work please raise an issue.

For equality testing column (and view specific prefixes) can be combined by using `<c1>:+<c2>+...<cn>:` as the prefix. For example, to filter the Library view on "name" or "comments" use `name:+comment:`

The various filter boxes can be switched into and out-of '[regular expression](Regular-Expressions) mode' with the use of CTRL+x

### Library view

In addition to the above the Library view supports [Tag Constraints](Tags#user-content-Constraints) as filters. For example `isStopped()&&size>1G` will filter on stopped downloads larger than 1G.

### Filter Options

If you right-click to the left of the filter box you will get a context menu with a "Filter" sub-menu:
* Active Color - set a background color to be used when a filter is active
* Enable History - whether or not the filter box remembers previous filters
* Default Prefix - modifies the default search filter


## <a name=searching-swarm-discoveries>Swarm Discoveries</a>

Swarm Discoveries has a 'discover by search' menu item and a 'search icon' in the header area that both result in a popup dialog to enter a search expression. This expression can consist of one or more components separated by spaces, results must match all of the components (i.e. the combination logic is 'and', not 'or') in any order. Each of these components can be one of the following:

* A basic string, for example `bunny`
* A basic string prefixed with a `+` - same as the above
* A basic string prefixed with a `-` - the string must NOT appear in the result
* A prefix of `tag:` - the following string is used for a tag search. For example `tag:linux`
* A [regular expression](Regular-Expressions) contained in round brackets, for example `(\d{1,3})` which means "1 to 3 consecutive digits"
* If the string includes `|` characters then it is compiled into a regular expression to obtain 'or' semantics. For example `big|bunny` matches against 'big' or 'bunny'

Remember not to include extra spaces in the expression unless you want to split it into multiple components!
