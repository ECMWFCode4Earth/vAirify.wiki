### Invalid Readings


There are two readings that we are currently unsure about.

1. -1
2. 9999

Currently during ETL we ignore any readings of -1 so this doesn't make it to the database.

For readings of 9999 this get's through to the database and presented on the UI. As 9999 is significantly higher than a normal reading, this can malform the display of a graph.

Should we also be ommiting the 9999 value? Generally readings don't go above several hundred, and very rarely breaches 1000. What should the cut off be?

