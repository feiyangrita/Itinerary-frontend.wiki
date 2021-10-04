Welcome to the Itinerary-frontend wiki!

# Features
## 1. Check the weather.
Get weather information for specified city and date. List the weather(temperature/cloud) between 12:00 to 18:00.
If a city doesn't exist or is not supported by openweathermap API, trip planner still adds a record for this city but shows None for other columns.

## 2. Save the plan.
Trip planner will save all the cities and dates into one plan. The plan name is unique. Currently edit/delete plan is not supported.

## 3. Load the plan.
Tripper planner support to list all existing plans and user can choose one to load all the information. If the trip date is already out of date, weather info shows None.

## 4. Generate summary.
If any weather records shown in the table, cloud is great than 90 or temperature is below 10 degree, summary information will pop out after clicking the button.


5. Reset.
Reset button support to clear all the input filed and table.

# How to start
1. yarn
2. yarn start

# What to improve
* 1. Pagination: After user querying several cities, weather records are getting more. It's better to support pagination.
* 2. Support plan modification and deletion.