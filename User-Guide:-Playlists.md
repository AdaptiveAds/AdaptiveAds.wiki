# User Guide: Playlists
This document outlines how to create, edit, delete a playlist. Refers to the Adaptive Adverts system as from here on.

## Overview
A playlist much like the adverts acts as a container within the AA system. Adverts can be assigned to a playlist. To use a playlist, it should be assigned to a screen to be displayed via the serve page.

## Create
1.	Navigate to the ‘Playlist’ page on the AA system.
2.	Click on the add button on the page, to open the create modal.
3.	Fill in the fields.
4.	Click save when complete.

Note: The isGlobal field is only shown to the super user and is only an indicator. Showing which playlist is the global playlist i.e. this checkbox is always disabled.
Note: There is only ONE global playlist available on the system, no more can be created. This is partly due to the requirements and due to a limitation with the serve page. The serve page will include any playlists that are marked global alongside the default assigned playlist.
 
## Updating
1.	Navigate to the ‘Playlist’ page, see figure 1.
2.	Find the playlist you wish to edit, and click the edit button to show the edit modal.
3.	Update the required fields
4.	Click save. 

## Deleting
1.	Navigate to the ‘Playlist’ page, see figure 1.
2.	Find the required playlist.
3.	Click the delete button
4.	Confirm you want to delete the selected playlist.

Note: The playlist must not be assigned to any screens to be deleted.
Note: The playlist marked global CANNOT be deleted.

## Filtering
1.	Navigate to the ‘Playlists’ page, see figure 1.
2.	Enter a search value in one or more inputs on the page.
3.	Click filter to apply the filter.
4.	Click the ‘clear filter’ button when the filter is no longer required.
 
## Assign Adverts
Pages can be managed and assigned in the playlist editor page, please see below.
1.	Navigate to the ‘Playlist’ page, see figure 1.
2.	Click on the design button of the selected playlist.
 
### Add Mode
Adverts can be added using the ‘add mode’ feature, which allows a user to select from a list of adverts to assign to the selected playlist.
 
1.	Select the advert schedule, see section ‘Advert Schedules’ for more information.
2.	Select the required adverts
3.	Click add to assign the adverts.

Note: a maximum of 4 adverts can be assigned to a playlist at any, one time.
Note: a maximum of 3 adverts can be assigned to the global playlist at any, one time.

### Remove Mode
Remove mode work in the same way as add mode. The adverts listed are the assigned adverts to the selected playlist.
 
### Index/Order
Much like the pages within the adverts, adverts have indexes within the playlist. This determines the order of display on the serve screen. To update the indexes, navigate to the ‘playlist editor’ page.

The advert selected can then be moved up or down the index by using the ‘Up’ and ‘Down’ buttons respectively. This will update the database with the new index and reflect it on screen, see figure 1- for result.
 
## Advert Schedule
When adding adverts to a playlist an advert schedule needs to be selected. This tells the serve page when the advert can be displayed.
 
WARNING: The selected advert schedule gets applied to the adverts being added. So adverts with different schedules MUST be added independently from each other to ensure that they have the correct schedule applied.

### Updating Advert schedules
The only way to update advert schedules is to remove an advert from the playlist using the ‘remove mode’ tool. Then re-adding it with the ‘add mode’ tool selecting the new schedule in the process.
 
## Assign to Screen
Please see the screen documentation to see how the playlist can be assigned to a screen.

