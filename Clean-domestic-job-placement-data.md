`us_state_geoms.rds` = US State geometries. Unclear where this were downloaded from originally. Should expect to use this file for geometries each year without updating

<img width="582" src="https://github.com/user-attachments/assets/5d7a2268-257b-4fa2-86c3-2b8ec39f3b58" />

goal is to create a df of counts of initial placements by state. will be used to build a heatmap of the US where states are filled with color to represent the # of initial job placements

1. filter for correct 3 years in section 0
2. Run sections 1 & 2 to join initial job placement data to US state geometries, then count the number of initial job placements per state
3. Write dfs to file to save to `bren-student-data-explorer/data/`