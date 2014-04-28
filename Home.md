* [References](References) contains links to internal dashboard investigations, and lots of external content that can be used for technical or design reference or inspiration. 
 
## Design

The general model for Cronenberg is one of **dashboards**, **queries**,
and **presentations**. 

_Queries_ define what data we're pulling from Graphite.

A _presentation_ defines a visual representation for a query. In
typical graphite dashboards those are one and the same -- a graph
defines both the data and the representation. In this model, multiple
presentations can share a single query to display difference aspects
of the data. Presentations are also not limited to timeseries graphs -
they can be a simple presentation of a summary number as text, a
sparkline, a chart, a sortable data table, etc...

A _dashboard_ is a collection of queries, presentations, and a grid
layout defining the positioning and sizing for the presentations.

## Event Based connections

At an implementation level, there's a central query registry object
that raises events when data is being fetched is available. Each
presentation registers an event handler, so that when the data is
available it can generate or update its display.

## Refinements

I'm also thinking of links between entities. On a dashboard, one of
the presentations that shows an overview graph might link to another
presentation that shows more detail (such as an average latency graph
linking to a graph that shows average and all the percentiles). If
it's a drill down to a single chart that would be displayed
effectively as a dashboard with a single, large presentation. They
could link to other dashboard too though.
