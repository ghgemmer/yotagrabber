Readme.txt updated 12/3/2026  (version history for Readme.txt at https://github.com/ghgemmer/yotagrabber/blob/main/output/Readme.txt)
No Current Alerts -  Last Alert on 10-19-2026 -  Toyota has changed the interface to the graphql API again, and luckily program was quickly fixed same day to account for that.
Last update -  12/3/2026 Added statement about Google drive Phishing warnings showing up.  Possibly it is some dealer URL causing the warning.

TABLE OF CONTENTS
Section 1 Overview
Section 1.1 Toyota Specific Details
Section 1.2 Lexus Specific Details
Section 2 Files
Section 2.1 Current Inventory Files
Section 2.2 Sold Files
Section 2.3 Change History Files
Section 2.4 Other Files
Section 3 Spreadsheet Column Definitions
Section 4 Higher Level Automated Search Feature
Section 5 Program Source Code
Section 6 Contacts
Section 7 Acknowledgements
-------------------------------------------------------------------------------------

Section 1 Overview


This folder/subfolders contains the daily updated new/allocated inventory for the following vehicle Makes:

    1) All Toyota vehicle models in the US, including Alaska, but currently excluding Hawaii.  This is contained in the Vehicle_Inventory
google drive folder.

    2)  All Lexus vehicle models in the US, including Alaska, but currently excluding Hawaii.  This is contained in the Vehicle_Inventory/lexus
google drive sub folder.

The folder/subfolders also contains the sold inventory 
(defined as inventory that was obtained from the website by a program run at some point, 
but no longer appears in the inventory obtained from the website), as well as Change History 
event files for the last 14 days which contain added VINs, modified contents of existing VINs, or removed VINs between runs of the inventory 
collection over that time period.
Note that as of 11/30/2036, Google apparently is now applying Phishing warnings when the files are accessed on the google drive. I have
requested these be reviewed and they have removed the warning for that file for that day but since the files are updated each day I get 
the warning the next day.  Note sure what is triggering this, possibly some dealer URL is causing it..

The spreadsheets allow a person to see vehicles when they are allocated, with exceptions for Lexus, so they can maximize their ability to get 
the car they want, and hopefully get it earlier than it would normally take.
They also allow a person to easily compare prices between dealers (local or not), with exceptions, for the exact car they want or close matches.

See section 2. Files for typical ways to use the spreadsheets.
-------------------------------------------------------------------------------------

Section 1.1 Toyota Specific Details

Toyota Inventory Folder updates typically show up each day by 6am CDT. The inventory run for that starts 
at 9pm CDT the previous day and typically runs through the night and into the very early morning to
collect the inventory for all the models.
Inventory for all models are collected first then all of them are uploaded in one shot to the google drive
at the end.  The first models inventory is obtained from the website starting at 9pm CDT, then the second models
inventory is obtained after that, and so forth and so on through the night and early morning, and then once all modesl 
are obtained they are all uploaded to the google drive.  The infoDateTime column in the spreadsheet indicates when 
that inventory was obtained.

The Toyota inventory is obtained from the same place the national Toyota Inventory search website (https://www.toyota.com/search-inventory/)
gets its data from (which is https://api.search-inventory.toyota.com/graphql ).  

See https://www.youtube.com/watch?v=dT1BWDsf90U for a detailed explanation of the Toyota allocation process.
Generally, per the video, Toyota allocates vehicles to dealers/regions based on expected demand, historical purchases, and the types of cars/colors they 
can produce in the factory at that point in time. Allocations are in mixed model/colors format.
A customer, with rare exceptions, does not order a car.
The customer makes their desire known to the dealer and the dealer either waits for an allocation from Toyota that matches that, 
or the dealer swaps (generally the allocation before the car is delivered) with other dealers to get that car.
Now there are cases, per the allocation video, where a customer might pay upfront for a vehicle and the dealer can then make a request 
to Toyota to put that in their allocation process and Toyota will attempt to fit that in, but those are not common.

Note that some dealers may actually hide cars from the national Search Inventory website, even when they are NOT
considered sold or reserved or spoken for, and only show them on the dealers website.  Thus they would not
appear on the spreadsheets.
Per the Google AI summary, Possible reasons for why they hide these cars, are:
"Dealers often hide or delay listing new Toyota allocations on Toyota.com to manage local market demand and customer waitlists. 
This allows them to avoid hundreds of unwanted calls, save vehicles for in-person buyers, 
and maintain local pricing advantages or markups without showing nationwide availability.
The most common reasons for this inventory discrepancy include:

- Preventing Out-of-State Competition: High-demand models (like RAV4 Hybrids or the Grand Highlander) see massive nationwide searches. 
Dealers often hide allocated cars on the national site to deter out-of-state buyers, preferring to sell to locals or nearby customers.

- Protecting Waitlists: Dealerships operate on waitlists. When they get a new allocation, they call the next customer in line. 
Hiding the car from the public site prevents people from trying to "jump the line" or place a deposit on an already spoken-for vehicle.

- Controlling Markups: If a highly coveted car is listed on Toyota.com with a base MSRP, 
the dealer faces a flood of inquiries and must deal with angry buyers when they add market adjustments. 
Stashing the inventory lets them negotiate markups directly with in-person leads."

Stevinson Toyota East of Aurora Colorado has been observed (on 5/22/2026) to hide approx half of their large Rav4 allocation like this. 
There are probably other dealers that do this but only Stevinson Toyota East has been brought to my attention.
Because of this you should also do a cursory check of some local/regional dealer websites when looking for a vehicle,
after you have looked through the spreadsheet.

-------------------------------------------------------------------------------------

Section 1.2 Lexus Specific Details

Lexus Inventory Folder updates typically show up each day by 8am CDT. The inventory run for that starts after the
Toyota inventory run has completed and has been uploaded.

The Lexus inventory is obtained from the same place the national Lexus Inventory search website (https://www.lexus.com/search-inventory/)
gets its data from (which is the same as what Toyota uses, https://api.search-inventory.toyota.com/graphql, but with the brand parameter
being Lexus instead of Toyota ).

!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

  Lexus inventory obtained from the above website DOES NOT INCLUDE vehicles that are in the build phase (ie. have not been built yet) 

!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

Thus the spreadsheets would not show these vehicles.
Only the dealers website would include showing such vehicles and only for dealers that are Monogram Lexus dealers, 
so if want to see these you would need to look at the dealers website.
Possible reasons for this per the AI summary answer to 
"why does the lexus corporate search inventory website not return any vehicles in the In build phase, but the toyota corporate search inventory website does?"
are as follows:
Lexus restricts early-stage vehicle tracking on its corporate website to protect the dealership experience, ensure pricing accuracy, and manage customer expectations for high-end buyers. While Toyota operates a high-volume, self-service model, Lexus relies on private dealer pipelines for vehicles that are not yet fully built.
Data Visibility and Dealer Control
Dealer Allocations: Lexus corporate pushes "In Build" allocations directly to dealer-specific internal management systems, not the public site.
Pricing Fluctuations: Luxury vehicles have complex, high-cost options and packages that can change mid-build, making early public pricing risky.
Custom Ordering: Many Lexus vehicles in the early build phase are already spoken for via dealership waitlists and are intentionally hidden online.

In addition to the above, just like for Toyota vehicles, some Lexus dealers may actually hide cars from the national Search Inventory website, 
even when not in the build phase, and they are NOT
considered sold or reserved or spoken for, and only show them on the dealers website.  Thus they would not
appear on the spreadsheets.  See Section 1.1 Toyota Specific Details for these reasons.
Because of this you should also do a cursory check of some local/regional dealer websites when looking for a vehicle,
after you have looked through the spreadsheet.


-------------------------------------------------------------------------------------

Section 2 Files

All files are read only view on my google drive.  Thus if you wish to do filtering, sorting, etc, you need 
download the file and open it with Excel, or save it to your own google drive.
On a downloaded file you can use Excel to open it and then use the Sorting or Data -> Filter operation.
Data -> Filter allows you to filter any desired column to only see rows that contain the indicated values.

-------------------------------------------------------------------------------------

Section 2.1 Current Inventory Files

Each model's current inventory is placed in a <model>.csv file.  A raw  (filename <model>_Lastraw.parquet)
python pandas parquet file is also created which is the raw inventory obtained from the Toyota website for the model
before various filtering/modification is applied for the csv file, such as removal of many fields we don't use or 
want to show in the .csv file, some field names and content are modified for readability,  etc. 
There is also a <model>_LastStatusInfo.json file  associated
with the raw parquet file that indicates status details of the obtained raw inventory which are: 
did the inventory get complete ok ,  
how many vehicles found, how many vehicles were missing, date and time of the get,
was the get lossy (i.e if we did not get all the vehicles, and we had page request failures, were we finally able to re request a failed page 
and not get a failure),
Note that the .parquet and .csv file also include an infoDateTime column which indicates when the information for
that row was updated from the toyota website, as well as a FirstAddedDate for the date the VIN first appeared in 
the inventory (or reappeared after disappearing), and a LastChangedDateTime which indicates the last date and time 
any information for that VIN changed.

When searching for a vehicle of interest to purchase, you would typically download the 
appropriate current inventory model file of interest  (for example 4runner.csv for the current 4runner new/allocated inventory),
and open it with Excel.  Then you would select the whole datasheet and click on Data --> Filter.  At this point the column headers
have drop down lists so you can select only the attributes you want your vehicle to have (say certain trims, colors, price or markup range, 
options, distance from you, etc).
Also in the drop down list you can use more advanced filtering by using the Text Filter or Number Filter selection. 
You can also sort up to one column using the drop down list,  and if you need to sort more than one column then use Data ---> Sort.
You could sort on Selling Price ascending to first prioritize contacting dealers with less costly vehicles meeting your criteria, or possibly distance if you have
already specified say a maximum Selling Price using the Number filter on the Selling Price column and want to prioritize by distance, or
sort by whatever column(s) you want to prioritize on as desired.
You then would typically first want to look for vehicles with Pre-Sold = False and Hold Status of None or blank or Available.
Then go to the dealer website shown for each vehicle, in the prioritized order, and verify the car is there and matches the spreadsheet. 
Then contact the dealer to determine if it is actually available and has the expected attributes.
Once you have done all that then if you still need/want to keep looking you can expand the search to include Hold Status = DealerHold.

-------------------------------------------------------------------------------------

Section 2.2 Sold Files


The sold inventory files are for VINs that no longer appear in the current inventory (were seen at one time 
by the inventory run but have since disappered from the Toyota inventory search website).
These files are named  <model>_<year>_Sold.csv with the associated raw parquet in <model>_<year>_Sold_raw.parquet
Also note that currently if a temp VIN is turned into a real VIN, and thus the temp VIN disappears, 
the temp VIN is treated as Sold, because it disappeared from current inventory, and is placed in the associated Sold file. 
This currently allows temp VINs to still be seen for a period of time and a user to
know when it was turned into a real VIN by the infoDateTime field (not necessarily what the real VIN is).
A user can determine the real VIN that has replaced a temp VIN by using the Change History file (see below).
Once a temp VIN in the sold file is older than 16 weeks it is assumed it has been replaced with a real VIN 
and/or the user no longer needs use of the temp VIN, and it is removed from the sold files.  This period of
time also allows some statistics to be run on the day of the month allocations appear.
Also VINs can move from the Sold file back to the current inventory file (non sold) if they disappeared from the
Toyota search inventory website then reappear there.  This is rare but can sometime happen if a car sale falls through
or someone who the car was reserved for, and considered sold, decides they don't want it.  It can also sometimes happen when a  
quality control hold on the car at the port of entry occurs for a long time.  It also sometimes happens due to the inventory actually changing
, on the fly, as it is being requested from the inventory website, and the program thinking it has gotten all the inventory when it has not.

Older model year sold files will be archived at some point, when it appears there is no longer any inventory of that year left.

Note that the contents of the VIN entries in the sold inventory files do not update after being placed in that file because there is no data 
to update them with from the Toyota search inventory website anymore. I.E, the website no longer returns that VIN and contents for it,
and that is the only website that the vehicle information is obtained from by the program.

Also a dealer may have the vehicle removed from the search inventory website results (thus showing up in the Sold files)
if they consider it sold for all practical purposes and/or don't want to get calls about it from other potential buyers.
The vehicle may still appear on the dealer website in this case as well.
Likewise, some dealers may not use the Pre-Sold field.

-------------------------------------------------------------------------------------

Section 2.3 Change History Files

Change History events are in the  <model>_ChangeHistory.csv and .parquet files.
They contains all changes between runs of the inventory collection,
which are any added (new or reappeared) VINs, modified contents of existing VINs, or removed VINs. 
This allows a user to see the changes that occurred from run to run.
Changes are only kept for the last 14 days.
A typical use of this file is to watch for changes to the column values of a specific VIN  (sort by VIN and find the specific
VIN).  The user can visually scan for changes between values in the rows for that VIN or look at the
List of Changes column (for change types of MODED) to see a concise list of only the changes that occured between the current row
and the previous row.

A user would typically note the last time they viewed that VIN info in this file and then be sure to 
view the file at least every 14 days to see all changes to the column values for that VIN after the last time it
was viewed.

Additional columns in these Change History files, which are described later on below, are as follows:
RowChangeType, 
Event DateTime,
List of Changes

A user can determine, with reasonable certainty, the real VIN that has replaced a temp VIN by using the Change History file,
assuming this is done before 14 days after the temp VIN disappeared from the inventory.
Open the Change History .csv file in Excel  select the entire spreadsheet, 
and select Data ---> Sort ascending and enter levels "Dealer Website", then "Model", then "Options", then "Color", then "Int Color", then "Selling Price", then "Event DateTime"
Now add a new column to the right of the "isTempVin" column and in the second row (the one below the headers column names)
place the following formula  (the formula is comparing the sort by values in the row to those in the row above it)
=AND(U1=U2, B1=B2, I1=I2, D1=D2, E1=E2, F1=F2, AS1=AS2)
Then copy and paste that cell to all the cells below it in that column
Now find the temp VIN you are looking for where the row has "RowChangeType" = "REMOVED" and the newely added column has the value TRUE
(if no such row exists then a real VIN has not been assigned yet)
Now starting from that row go up one row and if the "RowChangeType" = "ADDED", and isTempVIN = FALSE,  then 
that is, assuming there are not multiple vehicles for that dealer that have those exact same sort by values,  
the row with the real VIN that is associated  with that temp VIN.
If not, then on the current row , verify the row has the newly added column value of TRUE and repeat the steps (if the current row does not have
the newly added column value of TRUE then you are at the end of the set of possible real VINs that could be for that temp VIN).
Once you have found a real VIN using the above, continue the steps to see if there are multiple real VINs that could be for that temp VIN.
If there are not then you have found the real VIN for that temp VIN otherwise there are multiple VINS and you can't tell which one is the
actual real VIN for that temp VIN.   

-------------------------------------------------------------------------------------

Section 2.4 Other Files

This Readme.txt file is provided in the Vehicle_Inventory folder.

Also the models.json and models_raw.json which contain the models for the specific Make are stored in each Vehicle Make folder 

A log file InventoryRunlog.txt is also provided, but only in the Vehicle_Inventory folder , and is the run log for all get Make inventories performed.
This file includes output on the progress and status of the run, and includes, but is not limited to, such items as
 
- When the inventory search started,

- Getting the models for a given Make
 
- Log of progress on getting each model (graphql inventory page number on , number of pages, number of records, i.e. vehicles, 
any error messages or page failure retries),

- If the program could not find all the inventory for a given model and how many 
vehicles were missing for that model in that case, and if the run was lossy.

- Progress and completion status of the google drive file upload 

Note that as each page of vehicle inventory is gotten for a given
model, the total records (total number of vehicles for that model that will be returned over the total number
of pages indicated for that model ) the website returns can change on the fly.  So sometimes when we get close
to the end of the inventory pages for a model, we may miss a few just newly added vehicles.  These will then
show up the next time the inventory search is run. The InventoryRunlog may also contain several days runs so
the latest is at the bottom of the file.   In the case of Lexus inventory collection,  
the total vehicles records count can be unreliable for various reasons as described in the 
https://github.com/ghgemmer/yotagrabber/tree/main/src  Invocation.txt file.  However the code handles this
to determine if all the vehicles have been obtained.

-------------------------------------------------------------------------------------

Section 3 Spreadsheet Column Definitions

Column definitions that are not obvious or to remove any ambiguity are as follows.  Note that all prices exclude
state sales tax, title/registration fees, doc fees, and any other mandatory fees the dealer charges, 
and thus are NOT Out The Door prices.  Also sometimes a discount will be shown on the Toyota Inventory Search Website but
the dealer shows a higher price (usually TSRP with no discount) for some reason.  Sometimes this is because the dealer has
tacked on other items not shown in the options (Paint protection, etc) and to get the discount shown on the toyota website
you would be charged full price for those tacked on items bringing the price back up to TSRP in the end.  And it may not be
possible to remove those items.

"Model" -  This actually contains just the Trim + Drivetrain code (for example XLE FWD, TRD Sport RWD, SR5 4WD).
           The top level model name is left off (Camry, 4Runner, etc) as the file name implies it.
"Color" - Exterior color
"Int Color" - Interior color
"Base MSRP" -  Is as shown on the cars window sticker and is the Base Manufacturer Suggested Retail price 
"Total MSRP" -  Also referred to as the Total SRP (Suggested Retail Price) as shown on the cars window sticker is the 
                Base MSRP + all the factory and Port installed options/packages + delivery/handling fees  
                (excludes taxes and other fees like Doc fee, title/registration fees, etc)
"Selling Price" -  is the total dealer price (excluding taxes, title/reg, etc fees) = Total MSRP + Dealer installed options + Dealer Markup/Discount/adjustments
                   It is the bottom line final price the Toyota Search Inventory website shows with the exeptions indicated below.
                   Note that this value in general matches the dealer website value but can be different if the dealer website 
                   has additional adjustments it does not reflect back to the Toyota Search Inventory database or has not correctly updated those
                   values in the database. 
                   This is calculated logically equivalent to what the Toyota Search Inventory website Java Script code does with the noted exceptions. 
                   The logic used for calculating the Selling Price is as follows:
                   sellingPriceIncomplete = False
                   if sellingPrice is present and (sellingPrice >= 10000):
                       # selling price ok as is
                   else:
                       if isSmartPathPresentAndTrue:
                           if advertizedPrice is present:
                               sellingPrice = advertizedPrice
                           else:
                               sellingPrice = 0
                       else:
                           if nonSpAdvertizedPrice is present:
                               sellingPrice = nonSpAdvertizedPrice
                           else:
                               sellingPrice = 0
                       if sellingPrice is present and (sellingPrice >= 10000):
                           # selling price ok as is
                       else:
                           if tMsrpPlusDio is present and (tMsrpPlusDio >= 10000): # (!!!!The actual website java script code uses the Total MSRP column instead.  Decided to use the TMSRP plus DIO to show worst case price)
                               sellingPriceIncomplete = True
                               sellingPrice = tMsrpPlusDio
                           else:
                               sellingPriceIncomplete = True
                               sellingPrice = totalMsrp
                               
"Selling Price Incomplete" - Indicates if the Selling Price is incomplete. When incomplete the price 
                             does not include the Dealer Markup/Discount as it was unknown.
"Markup" - Dealer installed options plus Dealer Markup/Discount/adjustments (i.e everything above the Total MSRP to get to the Selling Price)
"TMSRP plus DIO" -  Total MSRP plus Dealer installed options.  This is calculated as "Total MSRP" + price.dioTotalDealerSellingPrice if present 
                otherwise just "Total MSRP".  This is based on observation from dealer websites so may not be exactly correct in all cases.
"Hold Status" - There is uncertainty as to what exactly this field indicates. One opinion is it 
                indicates the degree to which that vehicle is available/spoken for.  Generally, when looking for a vehicle,
                you want to first contact dealers where PreSold is False and the hold status is blank or None , then those where it is "Available",  
                then lastly where it is "Dealer hold".
                In this interpretation "Dealer hold" means the vehicle is spoken for already, and Available or blank or None means it is not.
                Another opinion is hold status indicates whether a dealer would offer the vehicle to another dealer for a swap or sale.
                In this intepretation "Dealer hold" indicates the vehicle will not be offered to other dealers
                for swapping or sale, which, among other reasons, might possibly be because it is in high demand/rare or being held for someone or there is a waiting list for it,
                ,  and blank or None or Available indicates they would.
                
"Pre-Sold" - The vehicle sale is pending or considered sold for all practical purposes.  
             Some dealers may not use this field and thus it would always show FALSE.
                .
"Shipping Status" - "Factory to port" -  Allocated, or in production, or on the ship, or sitting at the port
                    "Port to dealer" -  Checked in at the port and in the process of moving from the port to the dealership lot.
                    Usually From and To Date will now appear.
                    "At dealer" - The car is at the dealer
                    The above "Shipping Status" defintions were copied and pasted from another developers spreadsheet
"eta.currFromDate" - Estimate To Arrival at dealer earliest date estimate.
"eta.currToDate" -   Estimate To Arrival at dealer latest date estimate.
"FirstAddedDate" - Date and time the VIN first appeared in inventory retrieved from the website (or reappeared after disappearing).
"LastChangedDateTime" -  Indicates the last date and time any column information for that VIN changed. Note that when a new VIN
                         is added the LastChangedDateTime is set to the FirstAddedDate.
                         LastChangedDateTime can be used to know if anything has changed in the row for that VIN since a certain date.
                         Thus a user can simply remember the last time the VIN row info was viewed and then just look at the 
                         LastChangedDateTime to know if anything has changed since then.  At that point the user can then scan the
                         row visually to see what changed or go to the Change History file, assuming the change
                         occurred in the last 14 days,  to get an exact list of what changed.
"infoDateTime" -  Date and time that the row was updated from the inventory website.
"Dealer Lat" -  Dealer Latitude
"Dealer Long" - Dealer Longitude.  
"CenterLat" -  Latitude of a user desired Center location. User manually fills in this desired location in the spreadsheet
               opened in Excel and uses the same value for each cell in this column.  Only needed if user want to do distance
               calculations.  Latitude and longitude for a location can be found by using google maps and right clicking on the
               location on the map, and then left clicking on the latitude and longitude coordinates shown to copy them.
               Then paste to the cell and delete text to only leave the appropriate value (Latitutde for the CenterLat cell and Longitude
               for the CenterLong cell)
"CenterLong" - Longitude of a user desired Center location. User manually fills in this desired location in the spreadsheet
               opened in Excel and uses the same value for each cell in this column. Only needed if user want to do distance
               calculations.
"DistanceFromCenter" -  The distance from the Center location to the Dealer location in miles (straight line).
                        Only the first cell in this column is filled in with the Excel formula that calculates this distance
                        using the Dealer Lat, Long, and Center Lat, Long values in the row.  The following is only needed
                        if the user desires to calculate this distance for all rows in the spreadsheet.
                        The user must then Excel copy and paste this cell to all the other cells in this column in Excel
                        to get the calculated distance from Center location to Dealer location for each row.
                        Only the first cell formula is supplied so that the .csv file size remains reasonably small.
                        The Excel spreadsheet can be saved to a .xlsx file if desired to retain this.
                        The CenterLat and CenterLong columns can be updated as desired and the calculated distance automatically
                        shows up then.
                        The formula for the distance is the Haversine formula which is as follows:
                        =ACOS(COS(RADIANS(90-DealerLat))*COS(RADIANS(90-CenterLat))+SIN(RADIANS(90-DealerLat))*SIN(RADIANS(90-CenterLat))*COS(RADIANS(DealerLong-CenterLong)))*6371*0.621371


Additional columns in the Change History files are:
"RowChangeType"  - Indicates if this VIN row was an ADDED, MODED, or REMOVED row from the prior inventory run.
                   For MODED rows any changes between the old data and the new data of any column for that row
                   are in the "List of Changes" column.
                    
"Event DateTime" - The datetime that the Change was determined on.  For a given inventory run for a given model
                   these are all the same date and time for all the events added during that inventory run.
                   
"List of Changes" - A list of the names of only the columns for that row that changed value and the old and new value.  
                    Options are handled by showing all the options which were added, followed by all those removed, followed by
                    all those that stayed the same.  Column names and Options are sorted, case insensitive , ascending order
                    to make it easier to find out if a given column or option changed.

Note that sometimes a "Dealer State" column cell may be blank.  I will automatically be alerted of this and this will be 
corrected typically within a day or two. This is because the dealer state information is currently maintained in a separate
database and changes only infrequently, so is not dynamically extracted from the website when the inventory is extracted
to reduce the time it takes to get the inventory.


-------------------------------------------------------------------------------------

Section 4 Higher Level Automated Search Feature

Beyond the updating of inventory spreadsheets on the google drive, there is the capability to run a higher
level search program, searchForVehicles.py, that can notify the user via any combination of sound, email, text
whenever changes in the inventory data occur that then match a specified criteria (trim, color, price,etc).
This allows a user to be alerted whenever what they are looking for has matched (trim, color, price,etc) and
then look at the attached log file to view the results.  That program uses a config YAML file that can specify
how often to search, the match filter criteria filename, sound file options, texting options, email options,
how changes are reported, log file options, etc. See SearchVehicles-Example_config.yaml on github for all the
configuration items that can be set. As long as I'm not inundated with requests, I can generally run this
search for you so you don't have to install
configure and continuously run the program yourself.  Just contact me via email. 

searchForVehicles.py runs the vehicles.py update_vehicles() method to collect an inventory of all vehicles in
the US for a desired model , or all vehicles within a specified distance from a specified zip code for that
model (limited to 10,000 vehicles at most when specify zipcode), and then runs a specified user match criteria against that 
looking for specific vehicles.  Whenever any inventory changes occur for that match criteria the program notifies the user via 
any user specified combination of sound, email, text.

-------------------------------------------------------------------------------------

Section 5 Program Source Code

See github repository https://github.com/ghgemmer/yotagrabber for the source code for this forked project.

-------------------------------------------------------------------------------------

Section 6 Contacts

For issues or questions contact ghgemmer@gmail.com

-------------------------------------------------------------------------------------

Section 7 Acknowledgements

Thanks to Major Hayden, Senior Principal Software Engineer at Red Hat, for the project major/yotagrabber that the code was forked from.
Thanks to 4minh for the 4minh/yotagrabber github project (forked from my ghgemmer/yotagrabber) for taking my initial rough modifications 
for adding Lexus support and multi Make support and moving them along as well as correcting Panda warning messages, 
and further investigating the known issues with collecting Lexus inventory.
Thanks to alantweir for the alantweir/yotagrabber fork of 4minh,  for further investigation of the Lexus inventory issues, 
determining why they occur, and modifying the code to handle those issues.  This includes observations of how failed pages can be re-requested,
and what the record counts and number of missing vehicles could mean when getting Lexus inventory, as well as providing additional status information on failed pages, and
whether the results had too many page failures to the point that vehicles that no longer appeared in the inventorty website, 
should still be left in the current inventory files and not treated as sold for that run.
Also thanks to smarty pants Claude Code. 
