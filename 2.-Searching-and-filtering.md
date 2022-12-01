**Line Wrapping:** 
Log lines can be wrapped/unwrapped by toggling the wrap button under show details. 


[[https://github.com/sanjogDB/images/blob/main/wrap.png]]


**Search: **

To search for a term in a log, enter a regexp search term in the search bar with the "Search" mode active. Hit enter to navigate to the first appearance of the term. You can paginate through the search results by either manually clicking on the next and previous buttons, or using the n and p keys on your keyboard. 

[[https://github.com/sanjogDB/images/blob/main/search%20example.png]]


As seen above, search is case insensitive by default. Open the details menu to toggle to turn case sensitivity on and off. Note that the case sensitivity toggle only affects searching, having no effect on filtering or highlighting. 

[[https://github.com/sanjogDB/images/blob/main/case%20sensetive.png]]

You can limit your search between the certain lines by specifying a range in the details menu. 
 
[[https://github.com/sanjogDB/images/blob/main/range.png]]


**Filters: **
To apply a filter, enter a regexp search term in the search bar with the "Filter" mode active. 

[[https://github.com/sanjogDB/images/blob/main/filter%20name.png]]

There are several options associated with a filter, which are described below:

Edit filter: Click the pencil icon next to the filter to edit the filter term.

Delete filter: Click the X icon to remove a filter. 

Toggle visibility: Click the eye icon to hide or show a filter.

Toggle case sensitivity: Insensitive means log lines must match the filter, case insensitive. This means that "error" will match "error", "ERROR", "errOR", et cetera. Sensitive means that log lines must match the filter, case sensitive. This means that "error" will only match "error."

Toggle match type: Exact means log lines must exactly match filter criteria. Inverse means that log lines must not match filter criteria. 

**Expanding filtered lines:**

When a filter is applied, unmatching lines are collapsed and are represented by a row that indicates the number of lines skipped. A collapsed row consists of two buttons: one to expand all collapsed lines between filtered lines, and one to expand 5 lines above and 5 below. If there are fewer than five lines to expand, the second button is grayed out. Expanded lines appear in the side panel, and can be re-collapsed by clicking the X icon on the left of each entry. 

[[https://github.com/sanjogDB/images/blob/main/exp%20row%20example.png]]


You can hide the skipped line indicators entirely by toggling the expandable row option off in the details menu. 

[[https://github.com/sanjogDB/images/blob/main/exp%20rows.png]]

[[https://github.com/sanjogDB/images/blob/main/exp%20row%20off.png]]

[[https://github.com/sanjogDB/images/blob/main/exp%20row%20on.png]]



Multiple filters can be applied at the same time. Each filter’s settings can be managed individually as described in previous sections. 

[[https://github.com/sanjogDB/images/blob/main/two%20filters.png]]



You can change the filtering logic from AND and OR using the toggle in the details menu. Filtering logic will affect how multiple filters are processed.

[[https://github.com/sanjogDB/images/blob/main/filter%20logic.png]]
