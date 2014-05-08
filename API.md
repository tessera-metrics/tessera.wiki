### Dashboards

##### Sorting Parameters

Any endpoint which can list more than one dashboard entities supports the following query parameters to control sorting:

* ``sort`` - A criterion to sort the resulting list by. One of ``created``, ``modified``, ``title``, ``category``, or ``id``
* ``order`` - The sorting order. One of ``asc`` or ``desc`` (defaults to ``asc``). 

#### ``/api/dashboard`` (GET, POST)

List all dashboards, returning their metadata, or create a new dashboard. 

#### ``/api/dashboard/<id>`` (GET, PUT, DELETE)

Retrieve or update a single dashboard. By default this returns only the dashboard metadata, not the complete definition. The complete definition will be included by passing the ``definition=true`` query parameter. The UI fetches the dashboard with ``rendering=true``, which also includes the current config and preferences objects, which are necessary for dashboard rendering. 

#### ``/api/dashboard/tagged/<tag>`` (GET)

Retrieve all dashboards tagged with ``<tag>``. 

#### ``/api/dashboard/category/<cat>`` (GET)

Retrieve all dashboards that belong to the category ``<cat>``. 

#### ``/api/dashboard/<id>/definition`` (GET, PUT)

Manage the definition for a single dashboard; can be used to update the dashboard contents independently of the metadata. 

### Tags

#### ``/api/tag`` (GET)

List all tags. 

#### ``/api/tag/<id>`` (GET, PUT)

Retrieve or update a specific tag. 

### Assorted 

#### ``/api/config`` (GET)

Retrieve the current configuration in the ``config`` property of the response. 

**Example Response**

```json
{ 
  "ok": true,
  "config" : {
    "DEFAULT_FROM_TIME" : "-3h", 
    "GRAPHITE_URL" : "http://graphite.prod.urbanairship.com"
  }
}
```

#### ``/api/preferences`` (GET, PUT)

Retrieve or set the current user preferences. 

**Example Response**

```json
{
  "ok": true, 
  "preferences": {
    "interactive": false, 
    "theme": "light"
  }
}
```