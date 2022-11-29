Parsley is the successor to Lobster, Evergreen’s log viewer.  Parsley borrows several design elements from Lobster but there are some key differences between the two log viewers.  This page will walk through Parsley’s interface and key features. 

Interface: 

The Parsley log viewer consists of a few major components listed below:
Search bar: The dropdown provides three modes: search, filter, and highlight. You can write a regex expression in the text input and press enter to apply the search, filter, or highlight.
Side Panel: The side panel is where you can manage your filters, expanded lines, and highlighted terms. The side panel is collapsible. Hovering over the collapsed side panel will expand it temporarily.
Bookmark Pane: The bookmark pane contains your bookmarks and share line. Click on any of the line numbers to automatically jump to that log line.
Log Pane: The log pane contains the log text. You can interact with the pane by double clicking any log line, which adds the log line to your bookmarks, or by clicking the link icons, which designates that log line as a line to share in the URL.
Details menu: The menu provides a variety of togglable settings which can affect the log view as well as the functionality of searching and filtering. These settings will be discussed in detail in further sections. The menu also provides external links to the raw and HTML logs.

Each component is covered in detail below. 

Line Wrapping: 

Log lines can be wrapped/unwrapped by toggling the wrap button under show details. 


Search: 

To search for a term in a log, enter a regexp search term in the search bar with the "Search" mode active. Hit enter to navigate to the first appearance of the term. You can paginate through the search results by either manually clicking on the next and previous buttons, or using the n and p keys on your keyboard. 



As seen above, search is case insensitive by default. Open the details menu to toggle to turn case sensitivity on and off. Note that the case sensitivity toggle only affects searching, having no effect on filtering or highlighting. 

You can limit your search between the certain lines by specifying a range in the details menu. 
 


Filters: 
To apply a filter, enter a regexp search term in the search bar with the "Filter" mode active. 


There are several options associated with a filter, which are described below:
Edit filter: Click the pencil icon next to the filter to edit the filter term.
Delete filter: Click the X icon to remove a filter. 
Toggle visibility: Click the eye icon to hide or show a filter.
Toggle case sensitivity: Insensitive means log lines must match the filter, case insensitive. This means that "error" will match "error", "ERROR", "errOR", et cetera. Sensitive means that log lines must match the filter, case sensitive. This means that "error" will only match "error."
Toggle match type: Exact means log lines must exactly match filter criteria. Inverse means that log lines must not match filter criteria. 

Expanding filtered lines:
When a filter is applied, unmatching lines are collapsed and are represented by a row that indicates the number of lines skipped. A collapsed row consists of two buttons: one to expand all collapsed lines between filtered lines, and one to expand 5 lines above and 5 below. If there are fewer than five lines to expand, the second button is grayed out. Expanded lines appear in the side panel, and can be re-collapsed by clicking the X icon on the left of each entry. 



You can hide the skipped line indicators entirely by toggling the expandable row option off in the details menu. 




Multiple filters can be applied at the same time. Each filter’s settings can be managed individually as described in previous sections. 





You can change the filtering logic from AND and OR using the toggle in the details menu. Filtering logic will affect how multiple filters are processed.


Highlights: 

Add Highlight can help call attention to log lines matching a specific regexp by highlighting matching terms. 

You can add multiple highlights concurrently. If you want to remove highlights, you can do so through the side panel.  

Bookmarks:
You can bookmark a line by double-clicking on any part of the log line except the link icon. You can then navigate to your bookmarked lines by clicking on the corresponding line number in the bookmark pane.
The clear button at the top of the bookmark pane clears all bookmarks.



Bookmarked lines can also be copied to your local clipboard in JIRA formatting. To copy bookmarked text, click on the Jira button in the details menu. This button will copy the text content of all bookmarks of the current log file, sandwiched between {noformat} tags so they can be pasted into any JIRA ticket as monospaced text.

Sharing log lines
To share a particular log line with others, click on the link icon next to the log line. This will save the line in the URL and highlight the log line. Loading that URL will jump to the linked line.

Navigating to other pages. 
The task page link above the log links to the task page on Spruce. 

Raw and HTML buttons in the details menu links to the raw and HTML versions of the current log. 

Job Logs Page
Resmoke.py – the test runner for mongodb-mongo-* tests – has a concept of a 'job' for organizing groups of tests to run. mongodb-mongo* logs include a “Job Logs” button that allows you to view all logs within a single job.  
The Job Logs button links to the Jobs Log page on Spruce for the current test.

 
Keyboard Shortcuts: 
Parsley lets you perform certain tasks directly from the keyboard.
Pressing Shift and ? brings up the shortcut menu for Parsley: 

Ctrl + F or Cmd + F moves the cursor to the search bar. 
Ctrl + S or Cmd + S cycles between search filter and highlight. 
] switches between displaying and hiding the side panel. 
N and P paginate forward and backward for search results. 
 
 
 
Uploading local logs
You can also upload local log files on Parsley.


Upon clicking the button, you will see a box to drag and drop local files. You can also select a file using  a file picker if you click the "Select from Files" button.

Once a local log file is uploaded, you can choose how to parse your logs. The options are as follows:.   
Raw: Logs do not have server-specific color coding, and will apply minimal ANSII processing. Typically choose this one if you're not looking at a resmoke log.
Resmoke: Logs have color coding to differentiate between individual config server nodes, replica set nodes, mongos, etc.  that the logs are coming from.

