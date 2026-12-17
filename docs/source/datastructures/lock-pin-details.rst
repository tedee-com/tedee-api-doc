Lock PIN details
-----------------------

+--------------------+------------+-------------------------------------------------------+
| Name               | Type       | Description                                           |
+====================+============+=======================================================+
| alias              | string     | name of the pin                                       |
+--------------------+------------+-------------------------------------------------------+
| dayEndTime         | datetime   | end time when pin has access to the device            |
+--------------------+------------+-------------------------------------------------------+
| dayStartTime       | datetime   | start time when pin has access to the device          |
+--------------------+------------+-------------------------------------------------------+
| endDate            | datetime   | end date when pin has access to the device            |
+--------------------+------------+-------------------------------------------------------+
| id                 | number     | id of the pin                                         |
+--------------------+------------+-------------------------------------------------------+
| pin                | string     | value of the pin                                      |
+--------------------+------------+-------------------------------------------------------+
| startDate          | datetime   | start date when pin has access to the device          |
+--------------------+------------+-------------------------------------------------------+
| weekDays           | number     | week days when pin has access to the device           |
+--------------------+------------+-------------------------------------------------------+

.. note::
    Only the time of day in ``dayStartTime`` and ``dayEndTime`` is relevant; the date part is always ``1970-01-01``.
