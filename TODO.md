### Build/Organization

- integrate some proper JS build-fu to minify and compress all the
  javascript, etc...
- _Grunt_
  - [ ] Compile CSS from LESS with
    [grunt-contrib-less](https://github.com/gruntjs/grunt-contrib-less)
  - [ ] More sophisticated javascript concatenation + minification can be
    done with
    [grunt-contrib-uglify](https://github.com/gruntjs/grunt-contrib-uglify)
- or _[Gulp](http://gulpjs.com/)_
  - [gulp-handlebars](https://www.npmjs.org/package/gulp-handlebars)
  - [browserify-handlebars](https://www.npmjs.org/package/browserify-handlebars)

### Optimization

- consider moving to graphite's raw text protocol
- [ ] integrate
  [handlebars-async](https://www.npmjs.org/package/handlebars-async)
  which will be useful when we need to fetch data from clusto for
  templates.

### Model & Persistence

- Thresholds
  - Attach them to queries, not presentations
  - if a threshold is triggered, update ALL presentations linked to it
- [ ] Transforms (pka Drilldowns)
  - [ ] They should be entities in the model
  - [ ] each transform defines how to generate the new display
    - from a single graph to the same graph on multiple time scales
    - or breaking out a multi-host chart into one chart per host
    - or simple link to another dashboard
    - Presentations can have more than one transform
- The [simple-statistics](https://github.com/tmcw/simple-statistics) library looks like an easy way to add more sophisticated stats analyses to the client side. 
  - graphite can also do a lot more of that in queries, but integrating that into drilldowns is trickier without parsing graphite expressions
- add standard deviation to summation model
- only dashboards are named entities right now. Presentations should
  *optionally* be named entities, so they can be reused between
  dashboards w/o duplication (ditto queries).
  - templatized presentations should also be named entities
  - that requires queries to be (optionally) named entities too, since
    they're independent of presentations
  - groups (such as sections, see below) are probably the most useful
    form of shared building-block.
  - UPDATE: Now that dashboards are also dashboard-items, dashboard is
    already effectively a unit of named reuse. No real need to have a
    separate unit. Hooray for consistent models.

### API

- [ ] custom error views for API that return proper API responses
- [ ] Refactor how from_json() works, maybe a metaclass or somesuch, to
  cut down on the janky dispatching. UPDATE: With the model existing on the client side now, the server side implementation is likely to disappear soon. 

### Presentations

- New presentations
  - [ ] ``SummationComparisonTable``, compare 2 series w/% change indicator (see stathat)
  - [ ] ``ComparisonSingleStat`` - compare a single summation number between two metrics (i.e. this week & last) w/%change as the primary value shown. Show actual A/B numbers smaller
  - [ ] For very compact dashboards summarizing lots of metrics, could use simple [bootstrap badges](http://getbootstrap.com/components/#badges) for a
    singlestat value, plus actual mini sparklines
  - [ ] multi-stat version of ``SingleStat`` that flips through them using a
    carousel (i.e. [Slick](http://kenwheeler.github.io/slick) which is
    the......slickest carousel I've found yet).
  - nvd3 can do combination area/line graphs
  - Integrate actual sparklines (such as [jquery.sparkline](http://omnipotent.net/jquery.sparkline/#s-about) or [peity(http://benpickles.github.io/peity/)) for very high density displays. 
  - [ ] nvd3's [sparkline plus](https://github.com/novus/nvd3/blob/master/examples/sparklinePlus.html) might obviate the need for a separate sparkline lib
  - [ ] [reD3](http://bugzu.github.io/reD3/) has an interesting [day/hour heatmap](http://bugzu.github.io/reD3/#/heatmap)
  - [punchcard](https://github.com/fogleman/Punchcard) is similar, implementing a github-style punchcard view. In python, so server-side.
  - [dc.js](http://nickqizhu.github.io/dc.js/) with [crossfilter](http://square.github.io/crossfilter/).
  - [ ] nvd3: [multi-bar](http://nvd3.org/examples/multiBar.html) option for time series
  - [ ] nvd3: has an [excellent implementation](http://nvd3.org/examples/bullet.html) of
    Stephen Few's [bullet graph](http://www.perceptualedge.com/articles/misc/Bullet_Graph_Design_Spec.pdf).
  - horizon graphs with [Cubism](http://square.github.io/cubism/)
- Updates to existing presentations
  - [x] Switch to [Marked](https://github.com/chjj/marked) for markdown rendering - it supports git-flavored markdown (and other niceties)
  - [ ] Thought of a use for the icon picker - adding icons to singlestats (& jumbotron version) could be nice. Potentially change icon along w/threshold rendering. 
  - [ ] 2nd Y axis support
    - existing options should change from yAxisLabel, yAxisThis, yAxisThat to an array of axis options
  - [ ] allow selection of which columns are display in ``SummationTable``
  - [ ] ``JumboTronSinglestat`` is a hack. A properly responsive presentation
    that scales w/size of parent would rock.
  - [ ] more options for time formatting
  - [ ] tabbed dashboard sections (not as useful as auto-flipping carousel for bigboard displays)

### Actions/Drilldowns

- [ ] create some demo dashboards with drilldown explorations
  - time shifting
    - ``SummationComparisonTable`` will be a good one to add for that
  - percentile expansion
  - moving averages/medians
  - mostDeviant
  - scan obfuscurity's blog and teh int3rwebz for interesting graphite tricks that could be automated

### Editing

- [sidr](http://www.berriart.com/sidr/) looks like an easy way to add an editing sidebar
- [ ] display count of queries
- [ ] display count of presentations
- [ ] basic info updates (title, category, tags)
- [ ] Grafana's [javascript parser for graphite queries](https://github.com/torkelo/grafana/tree/master/src/app/services/graphite) could be useful

### UI

- [ ] Tag links on the dashboard list page don't preserve sorting options
- Investigate [react](http://facebook.github.io/react/)
  - [Why you might not need MVC with React](http://www.code-experience.com/why-you-might-not-need-mvc-with-reactjs/)
- Add option to include a graph on the front page - something like our
  carbon metrics, on the state of the graphite system itself
- custom error views (for 404, etc...)
- custom **date-time range picker**
  - [bootstrap-datetimepicker](https://github.com/Eonasdan/bootstrap-datetimepicker)
    looks very nice, fits well with bootstrap 3.
- configuration for the recent time ranges shown in the easy picker
- user preferences page
  - default auto-refresh period
  - recent time ranges
  - whether action menus are shown by default or not
- Grid alternatives. Other ways of laying out the dashboard grid, as an alternative to the
  bootstrap CSS grid. Some of these are interactive, with possibilities for editing.
  - [Nested](http://suprb.com/apps/nested/)
  - [uberVU grid](https://github.com/uberVU/grid)
  - [gridster.js](https://github.com/ducksboard/gridster.js)
  - [jquery.shapeshift](https://github.com/McPants/jquery.shapeshift)
- [x] other themes, like [Solarized](http://ethanschoonover.com/solarized).

### Navigation

- Table of Contents -- [tocify](http://gregfranko.com/jquery.tocify.js/) generates an interactive TOC from the DOM with bootstrap styling and scroll-spy support; could be good for large dashboards with lots of sections.
- Drilldowns - define links from individual presentations to other
  dashboards, or to larger presentations (i.e. a generic dashboard
  page that shows a single presentation from the parent scaled up)

### Demos

- [ ] Add chef runs to single node overview

### Integration

- LDAP integration
  - persistent sessions based on login
  - user preferences



- [ ] flags for controlling loading/rendering (raw data flag & interactive flag) are clumsy; maybe just let presentations access them as globals in current context? could make multiple dashboards on a page tricky
- [ ] support Query objects in the API (currently client-side only; just strings in API)
- [ ] switch markdown rendering to marked, which supports GFM
- [ ] enable auto-refresh by default
- [ ] preference for default auto-refresh interval
- [ ] Add some small UI indicator of what the current refresh period is
- [ ] fix the interactive-mode toggle button's active state
- [ ] set up list of color themes dynamically; move .css files to a themes dir