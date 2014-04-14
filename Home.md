* [References](References) contains links to internal dashboard investigations, and lots of external content that can be used for technical or design reference or inspiration. 

## Naming

``cronenberg`` was a very automation-specific choice. As this becomes more general purpose, a more general purpose name might be appropriate. ~~At the moment, I really like [Chronon](http://en.wikipedia.org/wiki/Chronon).~~ Update: damn - it's already a [commercial system](http://chrononsystems.com/). 
 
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

Tagging entities, like Descartes does, would be great, so each
dashboard could have a sidebar list of related dashboards.


-----

Random thoughts follow....beware. 

# Server

## Model

- reusable parameterized presentations, for showing same data across a cluster, for example

## Persistence

- settle on basic model
  - Dashboard, query set, grid, presentations
  - don't get too fancy!
  - using templates for clusto expansion is probably simpler/better
    than current approach of modelling every graphite function w/a
    class + special RASH class
- persistence w/simple REST API (ala Opendash)
  - API is optional if we do UI templating server side

## Data fetching

- ~~don't fetch data from graphite on server side (demo hack)~~
- ~~populate page with query URLs and fetch from browser
  - will make it easier to test w/random data (randomWalkFunction())~~
- ~~keep all data results in a central object, w/names matching query
  names set in model (for presentations to share; don't double-fetch
  the same queries)~~


## Dashboard rendering

- "LEGO" for dashboards concept

- templates for basic presentations
  - ~~singlestat~~
  - multistat - text presentation of mean/max/last (or mean/min/max, combo of %iles, etc...)
  - ~~simple timeseries~~
  - ~~complex timeseries~~
  - ~~stacked area~~
  - pie/donut chart
  - [tasseo](https://github.com/obfuscurity/tasseo)-like presentation of single timeseries + singlestat
- automatically switch to graphite PNG rendering if the timescale is long (more than 1 or 2 days). SVG rendering of tons of datapoints in the browser is very slow/memory intensive. 

- ~~use bootstrap grid to start~~
- maybe replace with [GridList](https://github.com/uberVU/grid) or
  [Gridster](https://github.com/ducksboard/gridster.js) eventually for
  slick editing. Flexible grid would go in a single span12
- could do templating on either server or client side. Slight
  preference for client side for the sake of interactive editing, but 
  easier to get going w/server side
- Investigate frameworks like angular (which has a nice bootstrap3
  integration), backbone, spine, ember, etc...
- grafana query editor is decent
- descartes editor is nice, but only edits a few parameters. descartes graph builder sucks.

### Presentations

#### Singlestat

- implement a rotating multi-stat version with carousel that flips
  every N seconds (using [slick](http://kenwheeler.github.io/slick/))

## Specific Dashboards

- Cluster overview.
  - 1 row per machine
  - CPU, memory, network, disk

- Cluster Java overview (per service)
  - 1 row per machine for a single service
  - java memory spaces, thread pools

## Miscellany

- Add support for dark/light theme switching
- could use graphite raw format instead of JSON. more efficient to transfer.
- cubism.js!
- loading activity indicator
