
If you need to extend the event page, you can create your own event page type. Inherit  `BVNetwork.Attend.Models.Pages.EventPageBase`, and the page will use the correct preview template for editors. Edit your own properties from All properties mode, or make sure they are populated programmatically.

    [ContentType(DisplayName = "CustomEventPage", GUID = "096c3a9f-f549-4527-8819-8766e29b25c5", Description = "")]
    public class CustomEventPage : EventPageBase
    {
        [CultureSpecific]
        [Display(
            Name = "CRM Event",
            Description = "User name in CRM system.",
            GroupName = SystemTabNames.Content,
            Order = 1)]
        public virtual string CRMEventID  { get; set; }
    }

In this example, we are adding a reference to the event in the CRM system.
