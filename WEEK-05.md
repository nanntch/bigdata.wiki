# PIG LATIN

Local run เครื่องเดียว
Map-reduce

Pig ยืดหยุ่นกว่า hive
hive : fbคิด
pig : yahooคิด ไม่มี schema ก็ได้

PIG
```
LINKS_DATA = LOAD '/user/cloudera/input/smallmovielens/links.csv' USING 
PigStorage(',') AS (movieId : int, imdbId : chararray, tmdbId : int)

MOVIES_DATA = LOAD '/user/cloudera/input/smallmovielens/movies.csv' USING 
PigStorage(',') AS (movieId : int, title : chararray, genres : chararray)

RATINGS_DATA = LOAD '/user/cloudera/input/smallmovielens/ratings.csv' USING
PigStorage(',') AS (userId : int, movieId : int, rating : float, timestamp : int)

TAGS_DATA = LOAD '/user/cloudera/input/smallmovielens/tags.csv' USING
PigStorage(',') AS (userId : int, movieId : int, tag : chararray, timestamp: int)



A = FOREACH RAW_DATA GENERATE scode AS s, dcode AS d;
B = GROUP A by (s,d);
COUNT = FOREACH B GENERATE group, COUNT(A) AS freq;
SORT = ORDER COUNT BY freq DESC;
STORE SORT INTO '/user/cloudera/result/flights';


(year: int, month: int, day: int, dow: int,
dtime: int, sdtime: int, arrtime: int, satime: int,
carrier: chararray, fn: int, tn: chararray,
etime: int, setime: int, airtime: int,
adelay: int, ddelay: int,
scode: chararray, dcode: chararray, dist: int,
tintime: int, touttime: int,
cancel: chararray, cancelcode: chararray, diverted: int,
cdelay: int, wdelay: int, ndelay: int, sdelay: int,
latedelay: int);

A = FOREACH RAW_DATA GENERATE scode AS s, dcode AS d;
B = GROUP A by (s,d);
COUNT = FOREACH B GENERATE group, COUNT(A) AS freq;
SORT = ORDER COUNT BY freq DESC;
STORE SORT INTO '/user/cloudera/result/flights';
```

```
MOVIES_DATA = LOAD '/user/cloudera/input/smallmovielens/movies.csv' USING 
PigStorage(',') AS (movieId : int, title : chararray, genres : chararray)

RATINGS_DATA = LOAD '/user/cloudera/input/smallmovielens/ratings.csv' USING
PigStorage(',') AS (userId : int, movieId : int, rating : float, timestamp : int)

Fltrd = filter MOVIES_DATA by userId == 555 and rating = 5.0;

Jnd = join Fltrd by movieId, MOVIES_DATA by moviesId;

TITLE = FOREACH Jnd GENERATE title;
STORE TITLE INTO '/user/cloudera/result1/flights';

```

``
MOVIES_DATA = LOAD '/user/cloudera/input/smallmovielens/movies.csv' USING 
PigStorage(',') AS (movieId : int, title : chararray, genres : chararray)

RATINGS_DATA = LOAD '/user/cloudera/input/smallmovielens/ratings.csv' USING
PigStorage(',') AS (userId : int, movieId : int, rating : float, timestamp : int)

Fltrd = filter MOVIES_DATA by userId == 555 and rating = 5.0;

Jnd = join Fltrd by movieId, RATINGS_DATA by moviesId;

TITLE = FOREACH Jnd GENERATE title;

STORE TITLE INTO '/user/cloudera/result1/flights';
``

``
MOVIES_DATA = LOAD '/user/cloudera/input/smallmovielens/movies.csv' USING 
PigStorage(',') AS (movieId : int, title : chararray, genres : chararray);

RATINGS_DATA = LOAD '/user/cloudera/input/smallmovielens/ratings.csv' USING
PigStorage(',') AS (userId : int, movieId : int, rating : float, timestamp : int);

Fltrd = filter RATINGS_DATA by userId == 555 and rating = 5.0;

Jnd = join Fltrd by movieId, MOVIES_DATA by moviesId;

TITLE = FOREACH Jnd GENERATE title;

STORE TITLE INTO '/user/cloudera/result1/flights';
``

