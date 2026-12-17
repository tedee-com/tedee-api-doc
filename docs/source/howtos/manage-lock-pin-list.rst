How to manage PIN list of the lock
==================================

If you have a lock paired with a keypad and your lock is also paired with a bridge, you can manage pins using API.
In this tutorial we will walk through the process of listing, creating, updating, and deleting pins for the lock device.

Get current pin list
--------------------

If you want to get the current pin list for the lock, you will need deviceId and use :doc:`Get all pins <../endpoints/lockpin/get-all>` endpoint. 

**Sample request for lock with id = 123**

.. code-block:: sh

    curl -X GET "|apiUrl|/api/|apiVersion|/my/lock/123/pin" -H "accept: application/json" -H "Authorization: Bearer <<access token>>"

This endpoint will return all pins for the given lock. By default the list is basic: it contains only ``id`` and ``alias`` of each pin,
the other pin fields are ``null`` and ``details`` in the response is ``0``.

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

.. _using-details:

Getting the pin list with full details
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If you need the pin values and access restrictions of all pins, pass ``?details=1``
(see :doc:`Pin list details <../enums/pin-list-details>`). The pins are then returned with the same data
as from the :doc:`Get single pin <../endpoints/lockpin/get-single>` endpoint, so you don't have to request each pin separately.

Always check ``details`` in the response before reading the pin details:

- ``1`` - every pin on the list contains full details.
- ``0`` - the list is basic and ``pin``, ``startDate``, ``endDate``, ``dayStartTime``, ``dayEndTime`` and ``weekDays`` are ``null``.
  This happens when the device firmware does not support the full pin list yet, even if ``details=1`` was requested.
  In that case use the :doc:`Get single pin <../endpoints/lockpin/get-single>` endpoint to read the details of a selected pin.

The ``details`` parameter can be combined with ``listVersion``. ``listVersion`` reflects only changes of the pin list,
not the level of details: a ``304 Not Modified`` response does not mean that the pins you stored have full details.
If your stored list was returned with ``details`` equal to ``0`` and you now need full details, send the request
without ``listVersion``.

**Sample request for lock with id = 123**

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

.. _using-list-version:

Using the ``listVersion`` parameter
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Every response includes a ``listVersion`` number. This version is incremented after each change to the pin list
(create, update, or delete). You can use it to avoid fetching the full list unnecessarily:

1. On the first call, omit ``listVersion`` — you will receive the full list together with the current ``listVersion``.
2. Store the returned ``listVersion`` value on your side.
3. On subsequent calls, pass the stored value as ``?listVersion=<value>``.

   - If the list has **not changed** since your last fetch, the API returns ``304 Not Modified`` — no data transfer needed.
   - If the list **has changed**, the API returns ``200 OK`` with the full updated list and a new ``listVersion`` to store.
   - If the provided value is **greater** than the current list version on the device, the API returns ``416 Range Not Satisfiable``. Omit ``listVersion`` to get the current list and the current ``listVersion``.

Always update your stored ``listVersion`` to the value returned in the latest ``200 OK`` response.

**Sample request passing the last known list version for lock with id = 123**

.. code-block:: sh

    curl -X GET "|apiUrl|/api/|apiVersion|/my/lock/123/pin?listVersion=2" -H "accept: application/json" -H "Authorization: Bearer <<access token>>"

**Sample response when the provided version of the list is up-to-date**

HTTP status code: ``304``

.. code-block:: js

    {
        "success": false,
        "errorMessages": [
            "List version is up to date."
        ],
        "statusCode": 304
    }

**Sample response when a newer version of the list is available**

HTTP status code: ``200``

.. code-block:: js

    {
        "result": {
            "listVersion": 3,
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

**Sample response when the provided version of the list is greater than the version on the device**

HTTP status code: ``416``

.. code-block:: js

    {
        "success": false,
        "errorMessages": [
            "List version is greater than the current list version on the device."
        ],
        "statusCode": 416
    }


Get pin details
---------------

If you want to get details of a selected pin, you will need deviceId along with pinId and use :doc:`Get single pin <../endpoints/lockpin/get-single>` endpoint.

**Sample request for lock with id = 123 and pin with id = 2**

.. code-block:: sh

    curl -X GET "|apiUrl|/api/|apiVersion|/my/lock/123/pin/2" -H "accept: application/json" -H "Authorization: Bearer <<access token>>"

This endpoint will return pin details.

**Sample response**

HTTP status code: ``200``

.. code-block:: js

    {
        "result": {
            "id": 2,
            "alias": "test pin 2",
            "pin": "192837",
            "startDate": "2021-10-01T00:00:00",
            "endDate": "2021-12-31T00:00:00",
            "dayStartTime": "1970-01-01T10:00:00",
            "dayEndTime": "1970-01-01T18:00:00",
            "weekDays": 1
        },
        "success": true,
        "errorMessages": [],
        "statusCode": 200
    }


Create a new pin
----------------

If you want to add a new pin for the given lock, you will need deviceId and use :doc:`Create pin <../endpoints/lockpin/create>` endpoint.

.. note::
    The pin value must meet the following requirements:

    - pin cannot be null, empty, or whitespace
    - pin length must be between 5 and 8 digits
    - pin can contain only numeric characters (0–9)
    - pin must contain at least 3 different digits
    - pin cannot be a strictly ascending or descending sequence (e.g. ``12345`` or ``54321``)

**Sample request for lock with id = 123**

.. code-block:: sh

    curl -X POST "|apiUrl|/api/|apiVersion|/my/lock/123/pin" -H "accept: application/json" -H "Content-Type: application/json-patch+json" -H "Authorization: Bearer <<access token>>" -d "<<body>>"

This endpoint will return Id of the created pin.

Create a pin with permanent access to the lock
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If you want to have a pin with permanent access to the lock, you only need to send pin alias and pin value:

Body:

.. code-block:: js

        {
            "alias": "test pin 3",
            "pin": "918273"
        }

Create a pin with time restricted access to the lock
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If you want to restrict pin access to the lock you can send fields "startDate" or "endDate", it will mark the period when pin will be active.
You can also restrict access to specific hours of the day by sending "dayStartTime" and "dayEndTime". You can further customize this by selecting days. 
To send it proper way you need to use :doc:`Week days <../enums/week-days>` enum. 

In this case the created pin will be active from 1 October to 31 December:

Body:

.. code-block:: js

        {
            "alias": "test pin 3",
            "pin": "918273",
            "startDate": "2021-10-01T00:00:00.000Z",
            "endDate": "2021-12-31T00:00:00.000Z",
            "dayStartTime": null,
            "dayEndTime": null,
            "weekDays": null
        }

In this case the created pin will be active from 1 October to 31 December, and also will have access only on friday and saturday between 10:00 and 18:00:

Body:

.. code-block:: js

        {
            "alias": "test pin 3",
            "pin": "918273",
            "startDate": "2021-10-01T00:00:00.000Z",
            "endDate": "2021-12-31T00:00:00.000Z",
            "dayStartTime": "2021-10-01T10:00:00.000Z",
            "dayEndTime": "2021-12-31T18:00:00.000Z",
            "weekDays": 48
        }

In this case the created pin will be active only from monday to friday between 8:00 and 16:00:

Body:

.. code-block:: js

        {
            "alias": "test pin 3",
            "pin": "918273",
            "startDate": null,
            "endDate": null,
            "dayStartTime": "2021-10-01T08:00:00.000Z",
            "dayEndTime": "2021-10-01T16:00:00.000Z",
            "weekDays": 31
        }


Update selected pin
-------------------

If you want to update the selected pin for the given lock, you will need deviceId and pinId. 
Before making any changes you should read the pin details to have complete information about the pin. To do that use :doc:`Get single pin <../endpoints/lockpin/get-single>` endpoint.
Once you have all, you can send the updated information to the endpoint :doc:`Update pin <../endpoints/lockpin/update>` to update the pin.

.. note::
    The pin value must meet the following requirements:

    - pin cannot be null, empty, or whitespace
    - pin length must be between 5 and 8 digits
    - pin can contain only numeric characters (0–9)
    - pin must contain at least 3 different digits
    - pin cannot be a strictly ascending or descending sequence (e.g. ``12345`` or ``54321``)

**Sample request for lock with id = 123 and pin with id = 2**

.. code-block:: sh

    curl -X PUT "|apiUrl|/api/|apiVersion|/my/lock/123/pin/2" -H "accept: application/json" -H "Content-Type: application/json-patch+json" -H "Authorization: Bearer <<access token>>" -d "<<body>>"

Body:

.. code-block:: js

        {
            "alias": "new test pin 2",
            "pin": "827364",
            "startDate": "2021-10-01T00:00:00.000Z",
            "endDate": "2021-12-31T00:00:00.000Z",
            "dayStartTime": "2021-10-01T10:00:00.000Z",
            "dayEndTime": "2021-10-01T18:00:00.000Z",
            "weekDays": 1
        }


Delete pin
----------

If you want to delete selected pin for the given lock, you will need deviceId along with pinId and use :doc:`Delete pin <../endpoints/lockpin/delete>` endpoint.

.. note::
    Pins created with an ``endDate`` are automatically removed from the system once they expire.
    Manual deletion is only necessary when you want to revoke a pin before its expiration date, or when removing a permanent pin.

**Sample request for lock with id = 123 and pin with id = 2**

.. code-block:: sh

    curl -X DELETE "|apiUrl|/api/|apiVersion|/my/lock/123/pin/2" -H "accept: application/json" -H "Authorization: Bearer <<access token>>"
