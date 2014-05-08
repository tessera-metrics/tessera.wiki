## Dashboard Endpoints

#### ``/api/dashboard`` (GET, POST)

List all dashboards, returning their metadata, or create a new dashboard. 

##### Optional Parameters

* ``sort`` - A criterion to sort the resulting list by. One of ``created``, ``modified``, ``title``, ``category``, or ``id``
* ``order`` - The sorting order. One of ``asc`` or ``desc`` (defaults to ``asc``). 

#### ``/api/dashboard/<id>`` (GET, PUT)

Retrieve or update a single dashboard. By default this returns only the dashboard metadata, not the complete definition. The complete definition will be included by passing the ``definition=true`` query parameter. The UI fetches the dashboard with ``rendering=true``, which also includes the current config and preferences objects, which are necessary for dashboard rendering. 

#### ``/api/dashboard/tagged/<tag>`` (GET)

Retrieve all dashboards tagged with ``<tag>``. 

##### Optional Parameters

* ``sort`` - A criterion to sort the resulting list by. One of ``created``, ``modified``, ``title``, ``category``, or ``id``
* ``order`` - The sorting order. One of ``asc`` or ``desc`` (defaults to ``asc``). 

#### ``/api/dashboard/<id>/definition`` (GET, PUT)

Manage the definition for a single dashboard; can be used to update the dashboard contents independently of the metadata. 

