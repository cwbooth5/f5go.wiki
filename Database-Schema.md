The database being used in v1.0.0 is not actually a database. It's a .pickle file containing serialized python objects.

The database being used for v2.0.0+ is going to be redis, selected for its ease of use and troubleshooting. It's also more scalable.