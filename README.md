# tfl-bike-share-sql-analysis
## 1)Checking for duplicate data entries of the rental id column
```sql
SELECT rental_id, COUNT(*) AS instances
FROM journeys
GROUP BY rental_id
HAVING COUNT(*) > 1;
```
## Finding: Zero duplicate rows were found.

## 2)Checking to see if there are rows where the end date is earlier than the start date. Which most likely is an error in data entry.
```sql
SELECT *
   FROM journeys_raw
   WHERE "Start Date" > "End Date";
```
## Finding: No rows were found that the end date was earlier than the start date.
## 3)Quering the top 10 busiest start stations
```sql
SELECT S.station_name, COUNT(*) AS departures
   FROM journeys J JOIN stations S
   ON J.start_station_id = S.station_id
   GROUP BY S.station_name
   ORDER BY departures DESC
   limit 10;
```
## Finding: the query returned the top 10 busiest stations with Waterloo Station 3 Waterloo being the one with the most departures at 1641
## 4)Quering the most populor station-to-station route. Routes that people repeat quite often
```sql
SELECT s_start.station_name AS start_name, s_end.station_name AS end_name, COUNT(*) AS journeys
     FROM journeys J
	 JOIN stations s_start ON J.start_station_id = s_start.station_id
	 JOIN stations s_end ON  J.end_station_id = s_end.station_id
	 GROUP BY s_start.station_name, s_end.station_name
	 ORDER BY journeys DESC
	 LIMIT 1;
```
## Finding: The query showed that the most popular route was parsons green station to st peter's terrace, Fulham. 


