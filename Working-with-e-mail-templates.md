
**E-mail templates are used for communicating to participants about the event. The content of the e-mail can be personalized by extracting content from the form and the event page and more.**

![Event list](https://raw.githubusercontent.com/BVNetwork/Attend/master/doc/img/05_EmailTemplates.png)

The templates can be set up to be sent upon actions, such as participants registering for the event, cancelling the participation etc, or they can be scheduled to be sent at a specific time, or at a point in time relative to the event:

![Event list](https://raw.githubusercontent.com/BVNetwork/Attend/master/doc/img/06_EmailEdit.png)

# Editing templates
There are two ways of editing the e-mail templates. The template could be local to the event, fully editable just for this event. It could also be global, created as a shared block reused on multiple events. 

Each e-mail template consists of seven properties:
* From
    * E-mail sender. 
    * Must be a valid e-mail. This property is required.
    * E.g. training@alloy.no
* To
    * E-mail recipient.
    * Should refer to the selected form for the event.
* E.g. [CurrentRegistration.Email]
* CC
    * E-mail recipient (Carbon Copy)
    * Could refer to the form if the user has added multiple e-mail addresses, or refer to a specific recipient.
    * E.g. [CurrentRegistration.InvoiceEmail]
    * E.g. trainingteam@alloy.no
* BCC
    * E-mail recipient (Blind Carbon Copy)
    * If the e-mail should be sent to other recipients, for notification about the new registration, for archiving
    * E.g. archive@alloy.no
* Main body
    * The rich text content of the e-mail.
* Plain text body
    * The content of the e-mail if rich text is not visible. 
    * This property is optional.

## Local template
If the e-mail template should be custom to this event, it must be created as a local template. Simply click on the template to edit it. All properties for the e-mail will be shown side by side with the edit view:

![Event list](https://raw.githubusercontent.com/BVNetwork/Attend/master/doc/img/07_LocalTemplate.png)

## Global templates
If the template does not have to be customized for the current event, select a global template:

![Event list](https://raw.githubusercontent.com/BVNetwork/Attend/master/doc/img/08_UseGlobalTemplate.png)
 
To be able to select a global template, it must be created by adding a new shared block. The block could be put anywhere in the assets pane folder structure.

![Event list](https://raw.githubusercontent.com/BVNetwork/Attend/master/doc/img/09_GlobalTemplate.png)

In the shared Email Template Block, add the e-mail content, and publish the template.

![Event list](https://raw.githubusercontent.com/BVNetwork/Attend/master/doc/img/10_PublishGlobalTemplate.png)

When the shared block template is published, it can be selected by using global template:

![Event list](https://raw.githubusercontent.com/BVNetwork/Attend/master/doc/img/11_SelectGlobalTemplate.png)

When the global template is selected, it will be previewed on the event. The template is read only in this context, but the global template can be changed by clicking the Edit template button. Changes to the global template will affect all events using this template. 

> Tips! It is also possible to create a custom e-mail based on a global template, by simply clicking “Make editable copy of template”. All the properties from the global e-mail are added to the local e-mail template.


## Fetching user data in e-mail
When working with the content, you can access form- and event properties by using brackets: []

![Event list](https://raw.githubusercontent.com/BVNetwork/Attend/master/doc/img/12_Fetch01.png)

![Event list](https://raw.githubusercontent.com/BVNetwork/Attend/master/doc/img/13_Fetch02.png)


Examples of use of brackets: 
* CurrentRegistration
    * The form field firstname: [CurrentRegistration.FirstName]
    * The form field e-mail: [CurrentRegistration.Email]
* CurrentPage
    * The event property name: [CurrentPage.PageName]
    * The event details property location: [CurrentPage.Location]

For the CurrentRegistration there are also some “secret” properties that can be added:
* [CurrentRegistration.EditUrl] -> Url to the event page with e-mail and code included. Will work if the template supports participant editing.
* [CurrentRegistration.UserName] -> User name of the authenticated user. Nice feature e.g. on an intranet.
* [CurrentRegistration.RegistrationCode] -> The ID of the current registration.
* [CurrentRegistration.Price] -> The price given to the participant. If e-mail is sent out after initial registration it will reflect any discounts given to the participant.
* [CurrentRegistration.EventName] -> The name of the event.
* [CurrentRegistration.Submitted] -> Time of registration. (yy-mm-dd hh:mm)
* [CurrentRegistration.Status] -> Current status of participation.
* [CurrentRegistration.FullName] -> Combination of firstname and lastname (if used in registration form)
* [CurrentRegistration.DateString] -> Dates for the event. E.g. “July 3rd – July 4th 2016”.
