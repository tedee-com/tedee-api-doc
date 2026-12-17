Lock PIN
-----------------------

+--------------------+------------+---------------------------------------------------------------------------------------------------------------------+
| Name               | Type       | Description                                                                                                         |
+====================+============+=====================================================================================================================+
| alias              | string     | name of the pin                                                                                                     |
+--------------------+------------+---------------------------------------------------------------------------------------------------------------------+
| dayEndTime         | datetime   | end time when pin has access to the device; ``null`` in the basic list                                              |
+--------------------+------------+---------------------------------------------------------------------------------------------------------------------+
| dayStartTime       | datetime   | start time when pin has access to the device; ``null`` in the basic list                                            |
+--------------------+------------+---------------------------------------------------------------------------------------------------------------------+
| endDate            | datetime   | end date when pin has access to the device; ``null`` in the basic list                                              |
+--------------------+------------+---------------------------------------------------------------------------------------------------------------------+
| id                 | number     | id of the pin                                                                                                       |
+--------------------+------------+---------------------------------------------------------------------------------------------------------------------+
| pin                | string     | value of the pin; ``null`` in the basic list                                                                        |
+--------------------+------------+---------------------------------------------------------------------------------------------------------------------+
| startDate          | datetime   | start date when pin has access to the device; ``null`` in the basic list                                            |
+--------------------+------------+---------------------------------------------------------------------------------------------------------------------+
| weekDays           | number     | week days when pin has access to the device (see :doc:`Week days <../enums/week-days>`); ``null`` in the basic list |
+--------------------+------------+---------------------------------------------------------------------------------------------------------------------+

.. note::
    The detail fields are filled only when the list was returned with full details (``details`` equal to ``1`` in :doc:`Lock PIN list <lock-pin-list>`).
    In the full list they have the same values as in :doc:`Lock PIN details <lock-pin-details>`, so ``null`` there means no restriction.
    Only the time of day in ``dayStartTime`` and ``dayEndTime`` is relevant; the date part is always ``1970-01-01``.
