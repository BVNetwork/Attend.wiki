The global navigation in EPiServer will contain an Attend menu item when Attend is installed. The navigation will display four sub items:
* Events
    * List of all events with date filter.
* Participants
    * List of all participants. Date, status, e-mail and event filter.
* Import
    * Import events and participants from EventX or comma separated text.
* Invoicing
    * List of participants for invoicing export.

#Events
The event list will display all upcoming events (one year ahead by default).
![Event list](https://raw.githubusercontent.com/BVNetwork/Attend/master/doc/img/20_Admin01.png)

Add dates to the sidebar to select a different time period for the event list, or select a time period from the drop down menu.

![Event list](https://raw.githubusercontent.com/BVNetwork/Attend/master/doc/img/21_AdminDates.png)

Each event is displayed with a participant progress bar showing the number of participants versus the number of seats. Cancelled events are displayed in red, and full events are displayed with bright blue. 

The “Participants” button gives easy access to the list of participants for the event. It is also possible to export the participant list by clicking “Export”.

To access edit view for a participant, click the “Edit” button.
![Event list](https://raw.githubusercontent.com/BVNetwork/Attend/master/doc/img/22_AdminDetails.png)

# Participants
The participants filter will show all participant for future events (one year ahead by default). 

![Event list](https://raw.githubusercontent.com/BVNetwork/Attend/master/doc/img/23_AdminParticipantFilter.png)

Use date filter in the sidebar to select different time periods. Select a time period (This year, last year, next year, this month, last month, next month), or manually add your preferred date interval. Click Search to update the participant list. 

It is possible to select what form fields (XForms) to show in the list. All available fields from selected participants can be selected. The form fields will be added as columns to the right on the participant list. 

![Event list](https://raw.githubusercontent.com/BVNetwork/Attend/master/doc/img/24_AdminParticipantFilterDates.png)


## Export participants
Click the “Export list of participants” button to create a comma separated file showing the same selection as the participant list. 

Selected fields will also show up in the comma separated export file. 
