# Organization

* you should solve the problems to your best knowledge
* you have to work in pairs - see your pair [here](https://github.com/paljenczy/progtools-2015-2/blob/master/project/teams.txt)
* Deadline: Thursday, 26th March 9 AM. Late submissions are handled as outlined in the [syllabus](https://github.com/paljenczy/progtools-2015-2/wiki)
* You should share with us a folder (either Dropbox or GoogleDrive) containing all codes and outputs in an organized form, including a short report including graphs and tables that interprets your findigs (at most 5000 characters text).
* at a time determined later, you will come to us with your pair for a 10-minute discussion about your project work
* both team members get the same grade

# Part 1: Scraping NBA data with Python

Your task is to get game-level information of two NBA teams (Boston Celtics
and Portland TrailBlazers) for the regular season 2013-14. Both teams played
82 games. We are going to scrape gamelog information and we will focus on
shots made and missed by players, ordered in time.

An example of a gamelog is [here](http://espn.go.com/nba/playbyplay?gameId=400488888&period=0).
We are going to write functions that take the individual events and get
information out of them so that in the end we have a structured database.

![Boston Celtics](http://i.cdn.turner.com/nba/nba/teamsites/images/legacy/celtics/CelticsLogo_History.gif)
![Portland TrailBlazers](http://i.cdn.turner.com/nba/nba/.element/img/1.0/teamsites/logos/teamlogos_500x500/por.png)

## Roadmap

You have to organize our code into functions. Individual functions do one
specific task and you can test these functions individually by writing them,
giving them some example inputs and see if the output you get meet your
expectations. Read the description of the functions at the end to make sense
of why we need functions that are coming first: we are creating our own functions
and use them in each other.

[Here](https://github.com/paljenczy/progtools-2015-2/blob/master/project/code/download_data.py)
is a file that serves as a skeleton for your work: some parts of some functions are already written, you have to fill in the gaps.

__NOTE__: if you try to run the supplied file as it is, you will run into errors.
Whichever function or part of function
is not yet written, COMMENT IT OUT (Spyder: highlight,
right click -> Comment/uncomment). Progress one step at a time, always
trying out functionality you are trying to implement. Always test with small
examples that your function does what you want it to do (give sample inputs
for which you know what the result should be).

## Functions to be written

### `soup_link`

takes a string as an input, a url. As an output, it returns a
Beautiful Soup object representing the HTML text. Use the `requests.get`
and the `BeautifulSoup` functions as we have seen in class.

### `write_list_of_dicts`

takes two inputs: a list of dictionaries and a filename (with folder, a path).
Walk through the list of dicts and use the `csv` module's `DictWriter` function
to write the data to the place specified in the second input.
Take the first element of the list of dictionaries, get its keys (`.keys()`)
and use the resulting list of keys as an input to the `DictWriter` at the
`fieldnames` input place. Write a header, too.

### `is_timestamp`

For the input string, it determines if it is a timestamp or not.
Valid timestamps begin with one or two digits, then comes a colon (:) then
come exactly two digits and here the string ends. (Example: 7:48 is valid,
12:3 is not valid). Create and use a regex pattern and search the input string.
Return True if a match is found and False if not.

### `is_result`

For the input string, it determines if it is a result or not.
Valid results are one, two or three digits, then comes a das (-) then
come one, two or three digits and here the string ends. (Example: 12-24 is valid,
12:34 is not valid). Create and use a regex pattern and search the input string.
Return True if a match is found and False if not.

### `parse_distance`

This function takes one input and parses the distance information if there
is any. Use a regex that matches one or more digits, then a dash (-) then
"foot". Use parenthesis around the expression that says "one or more digits"
so that in case of a match you can retrieve the information using `.groups()`.

Return the distance as an integer if there is any distance information in the
string and `None` otherwise.

### `parse_points_scored`

Determine based on the input text if 1, 2 or 3 points were scored.
If "three point" is in the string, then 3 points were scored. Otherwise
if "free throw" is in the string, 1 point was scored. In all other cases
two points were scored. Return the scored value as an integer.

### `parse_shot_success`

Determine if a shot was successful. If "makes" is in the string, return
"scores". Otherwise if "misses" or "blocks" is in the string, return
"misses". Otherwise return `None`.


### `get_player_in_action`

This function has two inputs: a string describing an event and a list of
players. Write a for loop that walks through the list of players. For each
player we examine:

* if the player is present at the beginning of the string (first input to the
function), then return the player's name. Create a regex that examines
if the player's name is at the beginning of the string.
* otherwise if "blocks" is present in the string, the player was blocked
and cannot be found at the beginning of the string, but somewhere in the middle.
    * create a variable `trimmed_string`: delete the first word of string
        * do this by splitting the string, taking the second to last elements
        of the list then joining this with `" ".join`
    * create a new regex searching the player's name in `trimmed_string`.
    * return the player's name if found
* if we have not reached a `return` in the for loop, we should return
`"Not in team"`

### `is_shot_type`

This function takes two inputs. Examine if the second input (`shot_type`) is
contained in the first. Return 1 if yes and 0 if not.


### `get_game_ids`

With this function we are downloading game ids and determine if the games were
played home or away.

Before all, go [here](http://espn.go.com/nba/team/schedule/_/name/por/year/2014/)
to see an example of a season of one team, with all 82 games.
If you go on a result, Right click -> Inspect element
you see that the game ids are contained in an `href` attribute of a tag of `a`
type.

* substitute the two inputs `team_id` and `year` to the string that has the
link and soup it using the `soup_link` function we've already defined
(using the `%` operator)
* create a regex that matches the string `"/nba/recap"`
* use the `find_all` function of the soup object to search for tags that are
of `a` type and whose `href` attribute matches the just-defined regex.
Name the result `game_elements`.
* Define an empty list `list_game_ids`. Iterate on `game_elements`:
    * each element works like a dictionary. It has a key `"href"` that
    contains a link that has the game id. You should split this link on `=`
    and get the last element of the resulting list to have the game id. Append
    this to a previously defined empty list

Similarly, let's determine if games were home or away. the `"@"` means
away and `"vs"` means a home game.

* these elements are in an `li` tag, having a `class` attribute `game-status`.
Search for these using `find_all`. Name the result `status_elements`.
* Again, create an empty list in which we'll collect the home or away statuses
(name it, say, `list_statuses`)
* Walk through `status_elements` and if an element's text (use the
`.get_text()` method) is either "@" or "vs", append to `list_statuses`
"home" if the text is "vs" and "away" if "@".

Use `zip` to create a list of tuples from `list_game_ids` and `list_statuses`.
Each pair's first element will be a game id and the second element will be
"home" or "away".

### `get_players`

This function scrapes the roster of a team in a given year. Use the example
contained in one of the [notebooks](http://nbviewer.ipython.org/github/paljenczy/progtools-2015-2/blob/master/code/Modules_for_data_retrieval.ipynb)
to get a list of players. Return the names as a list of strings.

### `extract_gamelog_row`

This is the most important function. It parses information contained in one
of the rows of the large gamelog table. An example gamelog table can be
seen [here](http://espn.go.com/nba/playbyplay?gameId=400488888&period=0).
If you look at a row of the gamelog with Inspect element in your browser, you
will see that the parts of a gamelog row have either "text-align:left;" or "text-align:center;" in the
`style` attribute and all of them are in a "td" tag.

The function has two inputs: `row` which you can regard as a Beautiful soup object
and `list_players` which is the list of players of the team we are interested in.

* first, create an empty dictionary `info_dict` to which we will collect all
the information we are interesed in
* define a regex that matches either "text-align:left;" or "text-align:center;"
* use `row.find_all` to search all tags that are of `td` type and that have
either "text-align:left;" or "text-align:center;" `style` attribute

Timeout and End of quarter lines are special, they do not contain interesting
match events. We know that the input `row` is one of these  types if the lenght
of the result of the previous `row.find_all` is less than 3. In this case,
return an empty dictionary.

Otherwise `row` should be an object that has length 4: the four fields you
see in a gamelog row: time, event with away team, current score, event with
home team. To parse all these, iterate on the four elements with a for loop.

* get the text of the element with `.get_text()`
* use the `.lstrip()` method to get rid of potential initial spaces in the text
* using `is_timestamp` you've defined before, test if the text represents a
timestamp
  * if so, add a key `"time"` to the dictionary `info_dict` that has the text
as value
* if not, test if the text represents current result using `is_result`
  * if yes, add the key `result` to `info_dict` with value being the text
  * add two more keys, `home_result` and `away_result` that have the home
and away scores. (Hint: use the `.split()` method.) Away score is the first
number in the result.
* if the text is neither timestamp nor result, it is a game event.
  * add the text to a key `text` in `info_dict`. This is largely for self-check
after you write out the data
  * Determine if the event happens with home or away team
    * check if `info_dict` already has a key `result`. If yes, this means
      that we are to the right of the result, thus the event concerns the home
team. If not, then the away team. Based on this, create a key `home_or_away`
in `info_dict` that has the value "home" or "away".
  * Determine player in action using your function `get_player_in_action`.
    Use a key `player` in `info_dict`.
  * Determine shot success with your function `parse_shot_success`. Use a key
    `shot_success`.
  * If the shot is successful, parse the points scored with your function
    `parse_points_scored`. Create a key `points_scored` in `info_dict` and add
    the parsed point value as value and 0 if the shot was not successful.
  * For shot types "dunk", "layup" and "free throw" test if the event was such
a shot using your function `is_shot_type`. Create keys `"dunk"`, `"layup"` and
`"free_throw"` (with underscore!) in `info_dict` and add the resulting values
coming from `is_shot_type`.
  * use `parse_distance` to parse the distance information in the gamelog row
    * create a key `distance` in `info_dict`
    * if no distance information is returned, we can still say something in some
    cases. NOTE: only apply these rules IF there is NO distance information
    parsed.
      * if it is a "dunk", the distance is 0
      * if it is a layup, the distance is 1
      * if "tip shot" is contained in the text, distance is 1
      * if "three point" is contained in the text, distance is 23

Finally, after having iterated on all 4 pieces, let's create an `own_score`
and and `opponent_score` field of `info_dict`.

* if the event described in `row` happens to `home`, `own_score` should
have a value same as `home_score` and `opponent_score` as `away_score`.
Vica versa if the event happens to `away`.

Return `info_dict`.

### `filter_game_info`

NOTE: this function is completely written for you.

This function filters gamelog information so that we are left with only those
that contain shooting information.

### `structure_gamelog_info`

This function takes a game and walks through its lines. For each line, it applies
the `extract_gamelog_row` function to extract information.

* substitute the first argument `game_id` to the link, then use `soup_link`
to get a BeautifulSoup object

If you go to a gamelog and look at a row with Inspect element, you'll see
that a row is in a "tr" tag that has a `class` attribute that contains "even" or "odd"

* create a regex that matches either "even" or "odd"
* use `.find_all` to search for such parts of the page, using the
just-created regex
* walk through the found elements which are the rows of the gamelog
  * for each row, create an `info_dict` variable that will be calculated by
`extract_gamelog_row`
  * add the `game_id` variable's value to a key `"game_id"` into `info_dict`
  * append this dict to a previously created `list_info_dicts` list

* after the walking-through is done, use `filter_game_info` to filter the
information contained in the list of dictionaries
* return `list_info_dicts`


### `parse_all_games`

This function uses all others before. Observe how it works

* scrapes all game ids with home or away statuses
* gets all players
* walks through each game and parses the gamelog information
* after collecting all information, it outputs it to a .csv file

NOTE: this function is completely written for you

Part 2: Analysis in Stata
=========================
        
Now you are going to analyze the data you collected from the espn website.  To
restict the amount of tasks we are going to investigate only one topic in deep:
the **hot hand fallacy**. According to 
[Wikipedia](http://en.wikipedia.org/wiki /Hot-hand_fallacy) the hot hand fallacy
is "the fallacious belief that a person who has experienced success with a
random event has a greater chance of further success in additional attempts". We
are going to use the shots of players as random events. Your data is much
richer; feel free to ask and answer other, more interesting questions as well in
case you are interested.

![](http://i.kinja-img.com/gawker-media/image/upload/s--37Ek9zkY--/jvpujot0escuwfbv2uon.jpg)


Input data
----------
        
You should have a data in memory which contains the shots of each team. For that
you should append the data of the teams to each other and generate a new 
variable which identifies the team. I suggest to generate a numeric variable
for team (which take 1 for Boston and 2 for Portland, for example), and apply
a value label later. You can check the commands `label define` and `label values`
to see how you can do that.


Exploratory statistics
----------------------
        
Check whether there is any player who played in both teams during the season
(you can do that with a simple `tabulate`). If there is no such player, you
will not have to worry about the problems which could be caused by such an
overlap.

Let us create some useful variables.

* **Unique game id**: There is a game id in the dataset which defines each game.
However, for this task we want to deal with the games of each team separately.
That is why we would like to have different game ids for the games where Boston
and Portland played against each other as well. One possible way to achieve this
id is to combine game id and team id in a meaningful way to get a unique team-
game id.

* **Quarter**: It would be great to know the quarter number of each shot. For
this we should exploit the information in the `time` variable which goes from
12:00 to 0:00 for each quarter. One possible algorithm is to use the fact that
within quarter time is monotone decreasing and when a new quarter begins time is
set back to around 12:00. So you can define a quarter variable following the 
steps below.

    1. To see when the time is set back to around 12:00 you should first
    calculate the differences in times of shots within each game. Recall that 
    you can use the lag operator if the dataset is a panel or time series. We 
    can look at this dataset as a panel where games are the cross-sectional 
    units and events within games define the time variable. We already have a 
    unique team-game id so let us create an event id within each game. You can
    use `egen` with the function `seq()` to achieve this. 
    2. Set the data as a game-event panel.
    3. You want to calculate the differences in times of events within each 
    game. For this, first you should convert the time variable to a format which
    Stata understands. (As you are going to need only the minutes and seconds, 
    do not bother with the day. It is going to be set to the reference day,
    Jan 1, 1960, but it does not matter. See 
    [this thread](http://www.stata.com/statalist/archive/2007-10/msg00896.html)
    of Statalist for an explanation.)
    4. Calculate the differences in times of events.
    5. Generate a new quarter variable which takes 1 if the shot is the first
    event in a quarter.
    6. Calculate the cumulative sum of the new quarter variable within games
    to get the quarter number of each shot (check 
    [this thread](http://www.stata.com/statalist/archive/2004-04/msg00845.html)
    to see how you can do this).
    7. Tabulate your quarter variable. It should go from 1 to 5 (as in some
    cases there is extra time after the fourth quarter).

* **Player's last name**: Players are now identified by their whole name. Let us
create a new variable which only consist their last name. This is shorter and
could be used for graphs later.

* **Success**: Dummy variable that the shot was successful 
(`shot_success == "scores"`)

* **Minute till the end of quarter**: Now the time variable measures the 
milliseconds till the end of each quarter. Let us create a variable which only
measures the number of minutes.

* **Tight game dummy**: This variable should take 1 if the game is tight when
the shot is made. Let us defined tight as a case when the difference between
the points of the teams is less than 5. (Note that the points variables are
defined as points *after* the shot. For this we need the points *before* the 
shot.)

Now create some exploratory graphs. Each graph has a corresponding sample graph
uploaded (the visual cues are erased when possible to avoid joke-killing). 
Please make effort to create nice graphs (i.e. with meaningful labels, etc.)
The use of `collapse` makes your task easier in most of the cases.

* **Average shot success by game over teams**: Plot a box plot about the
distribution of average shot success in a game by teams.

* **Shots versus success by players**: Plot the average number of shots (across
all games) versus average scoring success for each player. This is going to be a
scatter plot. Use marker labels to identify each player. If you can, use
different colors for players in different teams. Which players are the most
active regarding the number of shots? Are they also the most successful players?

* **Distance versus shots for selected players**: Let's choose two active 
players from both team: LaMarcus Aldridge (Portland), Damian Lillard (Portland),
Jeff Green (Boston), and Brandon Bass (Boston). Plot the number of shots they
took for each distance (measured in feet). Are these players different in which
distance they make shots most often? Are there some 3-Point specialists?

* **Distance versus minutes till end**: Plot the average distance of the shots
by minutes of the quarter. Do you observe the existence of 
[buzzer beaters](http://en.wikipedia.org/wiki/Buzzer_beater)?


Analysis of the hot hand fallacy
--------------------------------

Let us analyze the hot hand fallacy. If hot hand is an existing phenomenon, we
should see that players with lots of successes in a row are more likely to score
in the next shot. To see successes in a row for each player, first we should
reset our dataset to a player-game--event panel: the cross sectional units are
players' games (so the same game is split by players) whereas the events of the
players form the second  dimension. 

To reset the panel first we should define two new ids: (1) player-event-id which
defines the each players event in each game (you can get it similarly to the
event-id before but now separately for each player within each game), and (2)
game-player-id which could be gotten by combining player-id and game-id (note
that you can only use numeric variable for `xtset`). Once you have your panel,
using the lag operator you can easily define variables which show for each shot
whether it happens after 1, 2, 3, or 4 successes in a row (this means 4
variables, possibly created by a for loop).

Now run regressions of the success variable on the successes-in-a-row variables
(separately for each, that is altogether 4 regressions). To control for the fact
that different games of the same player are likely to be not independent of each
other, include player dummies in the regressions as well. Use `esttab` to 
report the results (check the `indicate` option about how to report results on
the player dummies). What can you say about the hot hand fallacy?

If players believe in hot hand, they might be prone to undertake harder shots
after some successes in a row. Distance could be used as a measure of how hard a
shot is. Run the same regressions as before but now use distance as LHS variable
instead of success. (As everything else is the same as before, you might want
to consider to rewrite your code to a for loop.)

Finally, run the same regressions as for the first time but now use the in-a-row
variables interacted with the tight variable. Is there any difference between
tight and less tight situations regarding the hot hand phenomenon?