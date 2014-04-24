# Urban Airship Docs

bitprophet's done a ton of valuable work investigating other dashboards and their limitations/issues:

* [OPS-4767 - Consider descartes](https://tofurkey.urbanairship.com/browse/OPS-4767)
* [OPS-4482 - Graphite dashboarding](https://tofurkey.urbanairship.com/browse/OPS-4482)
* [OPS-4768 - Consider Tasseo for ultra high level overviews](https://tofurkey.urbanairship.com/browse/OPS-4768)
* [OPS-5974 - Bigboard-oriented dashboarding](https://tofurkey.urbanairship.com/browse/OPS-5974)

# Inspiration

* [stathat](http://www.stathat.com) has some interesting data displays [showcased on their blog](http://blog.stathat.com/2014/04/09/web-app-interface-changes-stats.html), along with a rundown of [what powers the UI](http://blog.stathat.com/2014/04/10/whats-powering-the-new-web-interface.html). 
* Ditto for github's [internal performance dashboard app](https://github.com/blog/1252-how-we-keep-github-fast). 

## External Graphite Dashboard Surveys

* [Dashboard Dude]() has a [survey of graphite dashboards](http://dashboarddude.com/blog/2013/01/23/dashboards-for-graphite/) (over a year old), as well as slightly more detailed thoughts on [Tasseo](http://dashboarddude.com/blog/2013/11/09/dashboard-tasseo/) and [Giraffe](http://dashboarddude.com/blog/2013/12/16/dashboard-giraffe/). 
* Graphite's Read the Docs site maintains [its own list of tools](http://graphite.readthedocs.org/en/latest/tools.html) which include a lot of front-ends. 

## Other Graphite Front Ends

The built-in Graphite front-end tools are pretty crappy, and haven't been updated in years, so there are tons of third-party dashboards. 


### Javascript

* [Grafana](http://grafana.org/) is a recent JavaScript-based front end, derived from the [Kibana](http://www.elasticsearch.org/overview/kibana/) front end for logstash. 
* [Giraffe](http://giraffe.kenhub.com/) is a recent dashboard, but fairly limited in functionality. Also JavaScript. 
* [Graphitus](http://ezbz.github.io/graphitus/) is another client-side dashboard, starting with graphite static images at high level, drilling down to interactive graphs. 

### Ruby

* [Jason Dixon (obfuscurity)](http://obfuscurity.com/) is practically a one-man Graphite front-end industry all unto himself. He's created [Tasseo](https://github.com/obfuscurity/tasseo), [Descartes](https://github.com/obfuscurity/descartes), and [Dusk](https://github.com/obfuscurity/dusk), which are all complementary to each other. 
* [gdash](https://github.com/ripienaar/gdash)
* [pencil](https://github.com/fetep/pencil). More configuration via Ruby DSL; not updated in over a year. 
* [rearview](https://github.com/livingsocial/rearview/), from Living Social. Originally written in Scala, now in Ruby. More of a monitoring framework on top of graphite's data. 

### Python

* [Leonardo](https://github.com/PrFalken/leonardo) is a re-write of [gdash](https://github.com/ripienaar/gdash) in Python, with some extensions. 
* [Graph-Index](https://github.com/douban/graph-index) has some interesting ideas about making metrics easier to find. 
* [Graphite-Observer](https://github.com/huoxy/graphite-observer) has a bubble view for actionable metrics. Interface copied from Graph-Index.
* Vimeo's [Graph-Explorer](http://vimeo.github.io/graph-explorer/) emphasizes discovery over presentation

### PHP

* [Tattle](https://github.com/wayfair/Graphite-Tattle) focuses on thresholds and predictive checks. Written in PHP. 
* [Graphsky](https://github.com/hyves-org/graphsky)
* [Orion](https://github.com/gree/Orion)
