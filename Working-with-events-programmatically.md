
# Registering a new participant from from a custom controller

            var model = CreateEventRegistrationModel(currentPage, contentLink);

Depending on how your view is set up, the e-mail of the participant could be fetched through the XForm, or directly from an input in the view. If the e-mail is in the XForm, it is necessary to extract it, by iterating through the XForm fields:

            string participantEmail = "";
            foreach (var fragment in xFormPostedData.Fragments)
            {
                if (fragment as EPiServer.XForms.Parsing.InputFragment != null && (fragment as EPiServer.XForms.Parsing.InputFragment).Reference.ToLower() == "epost")
                {
                    participantEmail = (fragment as EPiServer.XForms.Parsing.InputFragment).Value;
                }
            }

## Loading the form

            string xformdata = new EPiServer.Web.Mvc.XForms.XFormPageHelper().GetXFormData(this, xFormPostedData).Data.InnerXml;

## Creating a new participant
            ParticipantBlock participant = AttendRegistrationEngine.GenerateParticipation(model.EventPage.ContentLink, participantEmail, true, xformdata, "Participant submitted form");
            participant.XForm = xformdata;

## Add sessions to participant

            participant.Sessions = new ContentArea();
            foreach (var key in Request.Form.AllKeys)
            {
                if (key.StartsWith("Session"))
                {
                    var sessionContentReference = new ContentReference(Request[key]);
                    participant.Sessions.Items.Add(new ContentAreaItem() { ContentLink = sessionContentReference });
                }
            }

## Saving the participant

            _contentRepository.Save(participant as IContent, SaveAction.Publish, AccessLevel.NoAccess);

            ViewBag.Participant = participant;

            return View("Success", model);


