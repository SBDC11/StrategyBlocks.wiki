# Release History

Reverse chronological release history. 
## Version 4.2.6.6
### September 5, 2018
* **Custom Dashboards** - Major changes to the editing process on dashboards. Buttons are now at the top of the page, and layering has been significantly improved. Also adding in-app and external linking to most dashboard objects. Now you can link to any page in StrategyBlocks, and even link to specific dashboard pages. Some printing improvements as well. 
* **Custom Dashboard Sharing** - We now support publish / sharing of custom dashboards. You can create a dashboard and share with publicly, or to a specific group of users. You can also reassign the ownership to a different user. 
* ** Metric Sparkline** - The default metric sparkline is now a smaller version of the normal chart. The sparkline in the custom dashboard supports both normal chart and a variance chart. 
* ** Tables ** - The *Quick Find* and sort-order is no longer reset after switching pages.
* ** Search** - Searching for blocks now includes searching any attached custom fields.   


## Version 4.2.5
### February 14, 2018
* **Gantt Chart** - Added a Gantt version of the blocks descendant chart on the custom dashboard. Also added other sorting options like start date, end date, and hierarchy. Fix bugs with linked blocks / sub-company blocks not showing up.

* **Progress Bar Edit** - Editing the progress of a block in the blocks tree wasn't working correctly when the view was zoomed. This has been fixed and the bar-drag-icon has been simplified as well. 

* **Find Blocks** - Blocks Tree / Network now has a new option pane on the right-hand options menu. You can now do a quick search to find blocks in the tree/network and selecting the result with focus the view on that block. 

* **UTF8 Characters** - Custom dashboard labels were being corrupted if there were non-ascii characters in it. This was traced to an server library problem where it was being converted to ASCII before saving to the database. This problem has bee worked around.

 

## Version 4.2.4
### January 18, 2018

* **Linked Blocks** - Better display in network and table. Dropdown lists now sort linked blocks properly.
* **IE Edge** - Better printing on MS IE Edge.
* **Dashboard Widgets** - Easier to use and fixed some container issues. 
* **Blocks Descendants** - Dashboard block widget now includes an option to show the status of descendant blocks. 
 

## Version 4.2
### September 15, 2017
* **Calculated Cascading Metrics** - Now you can create calculations against cascading metrics. For example, if you have Revenue and Cost metrics which roll up the blocks tree. Now you can create a third metric called Profit which is simply (Revenue - Cost) which will be calculated at each level of the tree automatically.     

## Version 4.1
### August 25, 2017
* **Custom fields** - Administrators can now create custom fields for blocks, risks, and metrics. These fields can be text, numeric, dates, or selection lists. You can add as many of these as you like. 
* **User Bubble Chart** - On the custom dashboard, you can now choose the x-axis, y-axis, and bubble size for the user bubble chart from one of the block's numeric properties. This includes any numeric custom fields. 
* **Milestone Reporting** - A new column was added to the blocks table to show the milestone steps status. Also, the custom dashboard block widget now supports a milestone view. 
 

## Version 4.0.2.5
### May 14, 2017
* **Cascading Metrics** - Fixed a rollup bug where future values would be interpolated into the past on rollup to parent block. 
* **Dashboard Widgets** - Added a new dashboard widget option for metrics to show just today's actual, and an optional title.
* **Dashboard Widgets** - Metric line chart and sparkline widgets can now have their historic and future data truncated. Historic data can be restricted to previous months / quarters / years. Future data can be restricted to the end of month, quarter, or year. 
* **Dashboard Widgets** - Custom labels could not handle special characters like ampersand or HTML codes. Now labels support writing HTML directly into the label for more flexibility with styles.     

## Version 4.0.2.4
### April 28, 2017
* **Block & Metric Locking** - In *Company Settings -> Capabilities* you can enable block locking and metric locking. The details of locked objects can only be changed by administrators. Block owners are still able to update progress, and metric owners are still able to add actuals.
* **Block Owner can Manage** - In *Company Settings -> Capabilities* you can enabled this feature which allows block owners the same edit privileges  as the block manager. 

 

## Version 4.0.2.3
### April 21, 2017
There have been a few small versions since the last update, so here's a list of some of the new features:
* **Blocks Table** now contains columns for metrics. There's a "single metric" column which will either show the default metric for each block in the table, or show the current status of the selected cascading metric for each block in the table. The second column is "all metrics" which shows an embedded table of statuses for all the metrics attached to each block.
* **Blocks table** also has a new "Indented Title" column that can be used to show relative hierarchical depth for each row. This was added to help mimic the behavior of the block timeline in the version 3. 
* **Metrics Table** - If you select a cascading metric from the bottom-left dropdown while viewing the metric table, the rows will become blocks and the data will be block-level metric data for the selected cascading metric. 
* **Private Blocks** - all private blocks are now visible to administrators. 
* **Blocks Clone** - There's a new page in the Blocks section called "Blocks Clone". This page will allow you to select any block in the company that you can see, and clone it. Every selected block can have some properties edited before clone, including: Title, focus area, owner, start date, end date, number of levels below to clone, and the groups. A cloned block will appear under the same parent as the original block. If you select a block and one of its children to clone, the child will appear on the properties-edit screen. Otherwise children will preserve their existing properties when cloned.  
 * **Risk Impacts Triggers** - you can now override a risk's status on individual blocks. Risk have manual override buttons for trigger / warning / pause. Now each impact block on a risk also has these buttons individually. 
 * **Bookmarks** - Now capture the table columns for blocks, risks, metrics, as well as users, groups, and documents. Bookmarks can now be accessed from a drop-up control on  the control bar (bottom right of the screen). 
* **Metric Charts** - Fixed some issues with cascading metrics' data. Added a today line to sparklines. Added future data to sparklines. 


## Version 4.01
### September 20, 2016
* Minor bug fixes.

## Version 4.0
### July 15, 2016
* New HTML5 client released. The StrategyBlocks new client can now be used in a browser on your Ipad/Android tablet without having to install an app.
* Added new type of Metric called Cascading Metrics. This type of Metric will allow you to set actuals/target against every block and roll the values up through your Blocks Tree hierarchy.
* Added the ability to create custom dashboard reports.
* Added the ability to download an SQLite database of your entire StrategyBlocks company. 
* Added the ability to upload a Profile Picture for your account.
* Added comments support for Risks and Metrics.


## Version 3.9.2
### May 26, 2015
* Added the ability to filter by groups.
* Added the ability to filter by multiple tags. 
* Fixed an issue with the progress update popup not rendering properly.  


## Version 3.9.1
### May 26, 2015
* Added a filter option to include the children of tagged blocks. 


## Version 3.9
### May 23, 2015
* Pre-release version for the HTML5 version. Includes server support for many new features that will be rolled out progressively.   
* Company registration process has been simplified. 
* [StrategyBlocks Builder](https://app.strategyblocks.com/html/builder.html) released in conjunction with the new registration process.  


## Version 3.4.3
### January 27, 2014
* Added ability to apply groups to risks.
* Bug fixes



## Version 3.4.1
### July 12, 2013
* Added ability to log into StrategyBlocks using Google Single Sign-On.
* Added Google Drive integration to files.
* Added ability to log into StrategyBlocks using SalesForce Single Sign-On.
* Bug fixes



## Version 3.3.6
### April 17, 2013
* Added lots of usability enhancements and bug fixing. 
* Added a "block distance" display option. This limits, in most views, the amount of blocks you can see at one time. That is, it only shows blocks within the specified distance from the currently selected block (e.g., Current Block -> Parent -> GrandParent is 2 steps). This means the timeline / table strategy views now have a selected block listed at the top of the page so you can tell the context of the current data slice. 
* Added paging to the blocks-to-manage table on the Home page. 
* Added several time periods to the timeline bubble chart on Home page. 
* Changed chart colors for Output & Progress charts.
* Added the ability to change the currently viewed Output chart on a block, when there's more than one. 



## Version 3.3.4
### Dec 17, 2012
* Bug fixes



## Version 3.3.3
### December 11, 2012
* Enabled groups in the outputs (KPIs). 
* Reorganization of the output edit screens. Tolerance is now on the details tab, and blocks/groups have their own "Attach" tab. 



## Version 3.3.2
### December 7, 2012
* Fixed a bug with the blocks tables


## Version 3.3.1
### December 4, 2012
* Fixed bugs with the payment system. 



## Version 3.3
### Nov 13, 2012
* Bug fixes
* Added ability to delete users from a company.
* Much better server performance.
* Enhanced library(export/import) to include more block properties. Duration of imported blocks is now applied proportionality within the lifespan of the new parent.
* The amount of seats available for a trial company will increase to the same amount of seats in a license purchase, if, the amount of seats purchased is more than 5.



## Version 3.2.2
### Sept 7, 2012
* Bug fixes



## Version 3.2.1.4
### May 3, 2012
* Upgraded required flash version to 10.1


## Version 3.2.1
### April 26, 2012
* Fixed bugs with the payment system. 

## Version 3.2
### April 20, 2012
* Added a new blocks table view. 
* Added payment.
* General bug fixes. 

## Version 3.1.2
### March 07, 2012
* Added a display option to show level colors on the timeline map. 
* Bug fixes with axis labels and scrolling. 

## Version 3.1.1
### Feb 27, 2012
* Added expand/collapse all to map. Unified it with the timeline expand/collapse, which now can be bookmarked in the url.
* Small bugs fixed. 


## Version 3.1.0
### Feb 20, 2012
* Introduced "enabling" or "linked" blocks in which you can have the same block appear multiple times in different parts of the strategy tree. The introduces a number of different complexities, such as how to rollup progress, how groups are handled, delete issues, etc... [Linked Blocks](http://docs.strategyblocks.com/doku.php/userguide/features/blocks/links).
* Introduced a new block map engine. This new engine is faster and more flexible than the old engine. Features introduced in this new map include: 3 types of nodes (simple, text, block), pinned blocks, and node-specific overrides, and expand/collapse of nodes. The new tree-layout of the map is now organized more hierarchical for readability. (Expand/Collapse all items will soon be added to the map as well)
* Capabilities -- A new button next to the company-administration button. On this screen you can now, as an administrator, enable/disable risk, outputs, and values (cashflows) throughout the product to minimize confusion for users in companies where these features are not used. For instance, when risk is disabled, no risk icons or pages will be visible to users.
* Created a webservices API for creating/updating Outputs (kpis) from external systems (such as ETLs). 
* Word/PDF/ODT exports have been disabled in this release because they're not used, they're clunky, and linked blocks makes them quite a bit more complicated. Investment into reporting will continue down other avenues. 



## Version 3.0.5
### Jan 30, 2012
* Added the ability to collapse/expand all items in the timeline.
* Closed blocks are now filtered by default. 


## Version 3.0.4
### Dec 13, 2011
* Added owner/manager slicers to the filters. 
* Registration enhancements and bug fixes.


## Version 3.0.3
### Nov 29, 2011
* Added a support page. Select the question-mark (?) on the bottom-right of the toolbar. This now links to our online [documentation](http://docs.strategyblocks.com).
* Changes to the new registration. 
* Fixed some issues with Focus Area admin.


## Version 3.0.2
### Nov 18, 2011
* New registration system
* Bug fixing.



## Version 3.0.1
### Sept 29, 2011
* Reorganized the layout so that blocks/map/timeline are all in the same section.
* New header area and new icons throughout.
* Risk module allowing the definition of risks and the ability to link them to blocks
* New user/groups management screen.
* Timeline changes - all options now appear in the display options button.
* Blocks buttons simplified. Edit/save/cancel/close/public now all appear on the main button bar. 
* Removed level colors from the background of the blocks layout
* New version of the personal timeline on the homepage (removal of 3rd party chart, reducing program size)
* Much better performance updating blocks in large systems


## Version 2.9.1.1
### July 07, 2011
* Patch to add resized title column in the timeline chart. 

## Version 2.9.1
###  May 13, 2011
* After this version we are moving our forums and bug tracking into GitHub. 