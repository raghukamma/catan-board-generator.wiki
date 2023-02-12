Design Plan:
1. Numbers from 2 to 12 except 7 are going to be a part of an array based on their probability. 
Example: [2, 3, 3, 4, 4, 5, 5, 6, 6, 8, 8, 9, 9, 10, 10, 11, 11, 12]. There are 18 elements in this array. Board will have 19 hexagons and that 19th hexagon will be reserved for a desert that will not have any number on it although it is used for 7.

2. Array of resources: we should predefine how many times each resource appears in an array. 
Example: ["sheep", "sheep", "sheep", "sheep", "wood", "wood", "wood", "wood", "wheat", "wheat", "wheat", "wheat", "ore", "ore", "ore", "brick", "brick", "brick"].
Generally, sheep is the cheapest resource on any given board, hence appears relatively more times than other resources on the board. Similarly, wood and wheat are also cheapest resources.