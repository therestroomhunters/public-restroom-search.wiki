Place notes here.

Ian and I figured out that the best way to search and organize the results would be to do a default fetch with no filtering parameters. This way a user sharing their location would simply get results back, then they can select filter options as necessary. 

If a user is searching by address/location, they could input the search parameters before searching, but the javascript will still make the same default fetch request and store the results. It can then filter the results for the user based on their search parameters. This will limit the number of times we have to fetch data from the restroom API. 