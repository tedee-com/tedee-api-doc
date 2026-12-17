Get all
=========================

Get a list of all pins for the given lock.

By default the list contains only the id and alias of each pin. To get all pin details in a single request
(the same data as returned by :doc:`Get single <get-single>`), pass ``details=1``.

.. code-block:: sh

    GET |apiUrl|/api/|apiVersion|/my/lock/{id}/pin?listVersion={listVersion}&details={details}

**URI Parameters**

+------------------------+-------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
| Name                   | Type              | Description                                                                                                                                                 |
+========================+===================+=============================================================================================================================================================+
| details                | number (optional) | level of pin details to return: ``0`` - basic (default), ``1`` - full (see :ref:`using-details` and :doc:`Pin list details <../../enums/pin-list-details>`) |
+------------------------+-------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
| id                     | number            | id of the lock                                                                                                                                              |
+------------------------+-------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
| listVersion            | number (optional) | last known version of the pin list (see :ref:`using-list-version`)                                                                                          |
+------------------------+-------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+

.. note::
    Always check the ``details`` property of the response to know which data you received.
    It is ``1`` (full) only when full details were requested and every pin on the list contains them.
    Devices with firmware that does not support the full pin list always return the basic list,
    even when ``details=1`` was requested.
    In the basic list ``pin``, ``startDate``, ``endDate``, ``dayStartTime``, ``dayEndTime`` and ``weekDays`` are ``null``.

Responses
-------------

+-----------------------------+--------------------------------------------------------------+------------------------------------------------------------------------------+
| Name                        | Type                                                         | Description                                                                  |
+=============================+==============================================================+==============================================================================+
| 200 OK                      | :doc:`Lock PIN list <../../datastructures/lock-pin-list>`    | successful operation                                                         |
+-----------------------------+--------------------------------------------------------------+------------------------------------------------------------------------------+
| 304 Not Modified            |                                                              | provided list version is up to date                                          |
+-----------------------------+--------------------------------------------------------------+------------------------------------------------------------------------------+
| 400 Bad Request             |                                                              | ``listVersion`` or ``details`` has an invalid value                          |
+-----------------------------+--------------------------------------------------------------+------------------------------------------------------------------------------+
| 403 Forbidden               |                                                              | user doesn't have permission to the lock                                     |
+-----------------------------+--------------------------------------------------------------+------------------------------------------------------------------------------+
| 408 Request Timeout         |                                                              | timeout while fetching data from the device                                  |
+-----------------------------+--------------------------------------------------------------+------------------------------------------------------------------------------+
| 409 Conflict                |                                                              | another request is currently being processed for this device                 |
+-----------------------------+--------------------------------------------------------------+------------------------------------------------------------------------------+
| 416 Range Not Satisfiable   |                                                              | provided list version is greater than the current list version on the device |
+-----------------------------+--------------------------------------------------------------+------------------------------------------------------------------------------+
| 428 Precondition Required   |                                                              | lock is disconnected or device setup is incorrect                            |
+-----------------------------+--------------------------------------------------------------+------------------------------------------------------------------------------+

Scopes
-------------

+------------------------+-------------------------------------------------------------------------+
| Name                   | Description                                                             |
+========================+=========================================================================+
| Device.Read            | Grants user possibility to read data connected with devices             |
+------------------------+-------------------------------------------------------------------------+
| Device.ReadWrite       | Grants user possibility to read and write data connected with devices   |
+------------------------+-------------------------------------------------------------------------+

Examples
-------------

Get a list of all pins for the lock with id 123
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**Sample request**

.. code-block:: sh

    curl -X GET "|apiUrl|/api/|apiVersion|/my/lock/123/pin" -H "accept: application/json" -H "Authorization: Bearer <<access token>>"

**Sample response**

HTTP status code: ``200``

.. code-block:: js

    {
        "result": {
            "listVersion": 2,
            "details": 0,
            "pins": [
                {
                    "id": 1,
                    "pin": null,
                    "alias": "test pin 1",
                    "startDate": null,
                    "endDate": null,
                    "dayStartTime": null,
                    "dayEndTime": null,
                    "weekDays": null
                },
                {
                    "id": 2,
                    "pin": null,
                    "alias": "test pin 2",
                    "startDate": null,
                    "endDate": null,
                    "dayStartTime": null,
                    "dayEndTime": null,
                    "weekDays": null
                }
            ]
        },
        "success": true,
        "errorMessages": [],
        "statusCode": 200
    }

Get a list of all pins with full details for the lock with id 123
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**Sample request**

.. code-block:: sh

    curl -X GET "|apiUrl|/api/|apiVersion|/my/lock/123/pin?details=1" -H "accept: application/json" -H "Authorization: Bearer <<access token>>"

**Sample response**

HTTP status code: ``200``

.. code-block:: js

    {
        "result": {
            "listVersion": 2,
            "details": 1,
            "pins": [
                {
                    "id": 1,
                    "pin": "918273",
                    "alias": "test pin 1",
                    "startDate": null,
                    "endDate": null,
                    "dayStartTime": null,
                    "dayEndTime": null,
                    "weekDays": null
                },
                {
                    "id": 2,
                    "pin": "192837",
                    "alias": "test pin 2",
                    "startDate": "2021-10-01T00:00:00",
                    "endDate": "2021-12-31T00:00:00",
                    "dayStartTime": "1970-01-01T10:00:00",
                    "dayEndTime": "1970-01-01T18:00:00",
                    "weekDays": 1
                }
            ]
        },
        "success": true,
        "errorMessages": [],
        "statusCode": 200
    }

Attempting to get a list of pins after providing the current version of the list
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**Sample request for lock with id = 123**

.. code-block:: sh

    curl -X GET "|apiUrl|/api/|apiVersion|/my/lock/123/pin?listVersion=2" -H "accept: application/json" -H "Authorization: Bearer <<access token>>"

**Sample response**

HTTP status code: ``304``

.. code-block:: js

    {
        "success": false,
        "errorMessages": [
            "List version is up to date."
        ],
        "statusCode": 304
    }

Attempting to get a list of pins after providing a list version greater than the version on the device
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**Sample request for lock with id = 123**

.. code-block:: sh

    curl -X GET "|apiUrl|/api/|apiVersion|/my/lock/123/pin?listVersion=5" -H "accept: application/json" -H "Authorization: Bearer <<access token>>"

**Sample response**

HTTP status code: ``416``

.. code-block:: js

    {
        "success": false,
        "errorMessages": [
            "List version is greater than the current list version on the device."
        ],
        "statusCode": 416
    }
