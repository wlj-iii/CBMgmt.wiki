This script is bound to a Google Sheet, and so has several fun things that are entailed in a non-standalone Google Apps Script project. There are several forms that link into this spreadsheet, but all of them can be accessed from a UI menu on opening. The menu options are:
> * Check In Asset
> * Check Out Asset
> * Mark Asset Missing
> * Fix-It Ticket
> * MASS CHECK OUT

The first four open a sidebar in the Google Sheet with a Google Form embedded that performs its corresponding option, and the above list should link to each action in turn. The last option performs the Check Out Asset in a specific way to every user/chromebook pairing in the sheet labelled 'The Draft'—checking the device out to them with one charger and setting it to be due at the end of the year. This option was initially provided for a speedy recovery after the script was provided to the Tech Department behind schedule, and our records needed to be caught up.

The rest of the event-handler.js file is other events that need to be reacted to, or the functions that create the triggers that do the reacting. There are triggers for both edits and forms, and both need to be routed to the correct function based on the location of the event: if a form is submitted it finds the form based on the sheet it was submitted to, and then runs the corresponding function with the form response data. If the sheet is edited in certain locations or by certain people, options in the Google Forms are updated automatically, or data replicated to the Secretary Spreadsheet (which has its own corresponding edit data replication script)