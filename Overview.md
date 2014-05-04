
## Information Model

The general model for Cronenberg is one of **queries**, **presentations**, and **transforms**. 

_Queries_ define what data we're pulling from Graphite.

A _presentation_ defines a visual representation for a query. In
typical graphite dashboards those are one and the same -- a graph
defines both the data and the representation. In this model, multiple
presentations can share a single query to display difference aspects
of the data. Presentations are also not limited to timeseries graphs -
they can be a simple presentation of a summary number as text, a
sparkline, a chart, a sortable data table, etc...

A _dashboard_ is a collection of queries and presentations, plus some metadata to organize them (i.e a title, tags to group dashboards, etc...)