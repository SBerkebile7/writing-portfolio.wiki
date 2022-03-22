# ServiceNow Reports
ServiceNow is a platform for working multiple types of IT-centric workflows, from the creation of incident/problem tickets, to on-call databases and dashboard reporting<sup name="back1">[1](#myfootnote1)</sup>. While initially flush with capabilities, the tools provided allow for the narrowing the lenses placed upon users through the use of report dashboards. While this product is readily available, it's uses are for companies looking to expand their IT capabilities, and to allow easier integration of departments within a single tool.

## Table of Contents

- [Benefits](#benefits)
- [Creation](#creation)
- [First Report](#first-report)
- [Second Report](#second-report)
- [Third Report](#third-report)
- [Dashboard styling](#dashboard-styling)

## Reports
### Benefits
First and foremost, why should you care about reports on this platform? How can they benefit your team? Well, the best benefit of the reports is as mentioned earlier, the narrowing of the "lens". When tickets are placed into ServiceNow it's a lot of raw data placed into said tickets. This encompasses descriptions, services, locations, assignment groups, etc. - and this can be way too much to get a clear scope. What if your team is making a deployment and you needed to see how often tickets come in for your new system? Or to get a gauge on where your tickets are generally being placed from? This takes us to the next steps of creating said dashboard with some nested reports.

### Creation
* The first steps needed to be taken to create a dashboard is very straightforward → go to the dashboard home page and click the "New" button to begin developing your dashboard.
* Once you've gotten to the next page it's time to name the dashboard! This can easily be changed later, so just make a placeholder one for now - in my case I'd go with something simple like "Spencer's Dashboard".
* We've now entered the realm of creation, and a very blank screen! So it's time to begin deciding upon the "what" for the build: what are we building? What are we trying to display? What is the intended outcome of our dashboard? For the sake of time, let's say the "what" is a basic display on ticket items from the previous day so some things we can do is:
    * Show all previous day ticket totals
    * Show previous day tickets by service used
    * Show previous day tickets based on location of submitter

While there are obviously a slew of other things we could build upon, these three items will be sufficient for now.

### First Report
To begin let's first build out our very first report: showing all previous day tickets as a total.

1. Looking at the top right, there is a '+' sign that will open a sidebar on the right side of the blank dashboard to "Add Widgets". Nested inside this sidebar is a "Widget Category" dropdown, we are looking to navigate to "Reports" option.
1. Now that we've chosen this, we can now see an button called "#New Report", click on this and be prepared to repeat these steps 2 more times to build out the next two reports. Once selected we will need to press the blue "Add" button to add the blank placeholder report to the dashboard.
1. Once this has been clicked, the blank placeholder has been placed! Now when you hover over the top of the new report, on the far right side 5 icons will appear from left-to-right: stacked up/down arrow, a pencil, reset circle, gear cog, X in a circle. The icon we need is the pencil, as this will allow us to edit the report itself!
1. You've now clicked the pencil and entered the report to edit it, let's add in a name, and select a table source. Sources can vary from place to place, so let's just assume you need incident ticket data and select that, pressing next to continue.
1. Now we've got to select the report we want, since we are just looking for a single aggregate number if we scroll down slightly we should see a "Single Score" option, click this to choose it and then click "Next" again to move to the next step.
1. We don't need to change anything within the Configure or Style tabs, but we are looking to modify the conditions (there will be a filter icon or you can click where it says "Edit Condition"). Modifying the conditions will allow us to hone in on the exact numbers we want, and with this being a rather simple report we only need to add one condition.
1. From the dropdown of options we must choose three things going from left to right: Opened, On, Today. When you select the first box as "Opened" the second will auto-populate with "On", the third must be manually selected.
1. Once you've finished this on the top-right click "Run", and if the report runs as you've anticipated then click on "Save" to have to finished and added to your dashboard.

### Second Report
Up next is building the next report to show previous day tickets by service used! Similar to the first report, follow steps 1-4 to get the report up and running, and into the editing portion of it.

1. With this next report, we are going to be following similar steps now as it's relatively similar to the first with a minor tweak to showcase the service specifically. Let's give this report a unique look and select the "Donut" option as our type.
1. Unlike our previous report, we do need to configure this one slightly as we want to make sure that our report is showcasing exactly the info we want. Look for the "Group by" dropdown menu and scroll to find "Service" and select this.
1. Now still under configure let's choose a "Max number of groups" by clicking that dropdown and selecting "Show all", and also unchecking the "Show Other" box<sup name="back2">[2](#myfootnote2)</sup>.
1. The last thing to do is build out the conditions, which we will do exactly as we did for the very first report!
1. Click "Run" and if it is to your liking, click "Save" to add it to your dashboard.

### Third Report
Two reports down and one more to go! In order to build our final report to showcase previous day tickets based on location of submitter, let's go through steps 1-4 of the 1st report to get a placeholder built out. You've now become somewhat of a pro at this, and have probably already figured out that this final report is almost identical to the second report! So with that in mind, let's quickly knock this last one out.

1. Let's choose again the "Donut", or if you are feeling adventurous you could do the "Pie" or "Semi-Donut", and move onto configuring.
1. Similar to last time, we need to search for the configuration item that will allow our report to display the location of the individuals placing the ticket! In our case we have one more step to do this as the location data is often empty in a ticket. Scroll down the list to find the "Opened By" item and click on the arrow to the right of it to open a submenu.
1. Within this submenu we must scroll down to the "Location" option as this will allow us to find the location that has been attributed to the individual who has been listed as the "Opened By".
1. Again, following the same steps as the last two reports build out the "Conditions" and hit "Run" to see if the report is to your liking!
1. Does the report look good? Click save! This will finalize this report and allow us to move onto the final part of your dashboard - making it look nice.

### Dashboard styling
You've just now completed your three reports and they are all just stacked on top of each other! Not so attractive, right? Well thankfully ServiceNow has full design capabilities with dashboards so you can style it however you like. Since this is mostly personal preference I'll only provide some basic guidance here - feel free to stray from my path as often as you wish.

1. First things first let's get some color on the background - on the top right there's three icons with the furthest right one being three lines stacked, click that and inside there's an option for "Dashboard Background" and input a color of your choice (ex: #a5a5a5 for a grey background).
1. Now to make things easy, still within there's a "Apply Quick Layout" option and we are going to click the top left one to just stack all of our reports into a single row.
1. Hovering over the top of each report, click on the gear cog icon second from the right of the five available to edit the widget itself.
1. Now let's set a color for the top banner of the report (ex: #375292 for dark blue) and a title color (ex: #ffffff for white).

Congratulations! You've successfully built a dashboard, three reports to showcase data for previous day in 3 different formats, and then styled the dashboard to be more visually appealing! While this is a rather easy step you've now opened the door to many possibilities of report building and dashboard styling! More complicated things like filters, nested reports with multiple table sources, instant report recalculation based on real-time data are just some possibilities down the road.

##
<a name="myfootnote1">1</a>: https://www.servicenow.com/now-platform.html [↩](#back1)

<a name="myfootnote2">2</a>: By unchecking the box to "show other" we've removed the ability for ServiceNow to group together our data. Occasionally ServiceNow will decide to group together the data shown in reports if it deems the number displayed as too numerous - we have now removed it's ability to do that and therefore taken control of our data. [↩](#back2)