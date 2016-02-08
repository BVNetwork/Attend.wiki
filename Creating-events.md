# Creating events


Events are created as pages in EPiServer. One page represents one event. You are free to place and organize event pages wherever you want in the page structure.

## Add an event page
In this example we will create the page under Events on a standard Alloy demosite.
![Create event](https://raw.githubusercontent.com/BVNetwork/Attend/master/doc/img/01_CreateNew.png)
When installing Attend, a new page type called Event Page will be available. 

If you don’t see it in the list of page types, it is probably not available as a subpage for the parent page you have chosen. Choose another parent page, or see the EPiServer Administrator manual for more information.

When event is created, it will require a name and a registration form:

![Select Form](https://raw.githubusercontent.com/BVNetwork/Attend/master/doc/img/02_SelectForm.png)
 
## Select or create form
Attend is using the build in XForm functionality in EPiServer, making it possible to design your own form. The form is used to store information about participants, such as name, contact information, etc.

Click the button  [...]  to select form.

In form selector you can use an existing form, adapt an existing form, or create a new one.

* Select form by clicking select button  
* Edit form by clicking edit button  
* Create a new form by clicking create button  

Important!
To be able to create participants, a form field with the Name “email” or “epost” is required! This field will be used to fetch the participant e-mail address when registering the participant with Attend. If e-mail is missing, the participants cannot be created!



***
>Tips! More information: Guidelines for building forms can be found in the EPiServer 7 CMS Editor User Guide: http://world.episerver.com/documentation/Items/user-guides/
***

## The Event Editor

When form is selected and event page is created, the Event Editor will show. 
The editor consists of six main tabs:

1. Participants
    * Participant overview
    * Filter participants
    * Search participants
    * Select participants
    * Moving or deleting participants
    * Export participant list
    * Create new participants
2. Event details
    * Event dates
    * Registration dates
    * All event details
    * Number of seats, price etc
    * Registration status
3. Form
    * XForm selection
4. Content
    * Content to show when registration is
        * Open
        * Closed
        * Full (no seats available)
    * Content to show when form is submitted:
        * When registration is confirmed
        * When registration is registered without available seats
5. Sessions
    * Session list
    * Edit sessions
    * Create new sessions
6. E-mail templates
    * E-mail templates to use when registration is
        * Confirmed
        * Submitted
        * Cancelled
    * Notification e-mail template
    * Send notification e-mail
    * Global templates can be selected

## Viewing participants
The first tab of the event editor will display all participants associated to the event. Colored rows makes it easy to distinguish between participants of different statuses. Cancelled are red, and submitted (no seat reserved yet) are orange

![Event editor](https://raw.githubusercontent.com/BVNetwork/Attend/master/doc/img/EventEditor.png)

In the editor it is possible to filter the participants on status, e-mail-address and sessions by using the drop down lists in the participant table header. It is also possible to search for participants using the free text search box.