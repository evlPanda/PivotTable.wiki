This is a (non generic) example of pivoting data programatically. There may be a better way to do this using SQL.

The example takes data that is in a 'vertical' format, attendance data by emplid and date, and pivots it into a 'horizontal' format.

The result has the data with a row for each emplid, and a column for each date.

I have combined this with a generic Table class, also included in this git, to create the following:

![](https://i.imgur.com/4yJllMl.png)

