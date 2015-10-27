####new events page

1. Open the "events/_posts" folder.
2. (Using Prose) Click "New File". 
3. Name the page.
4. Add content and save & commit the page. 
5. Go back into the file and add the metadata in the metadata tab:

Format:

`---`

`permalink: "events/selectusa-bio-2015.html"`

`layout: sidebar`

`title: SelectUSA at BIO 2015`

`date-display-start: June 15`   - Required

`date-display-end: 18, 2015`   - If event is one day only, duplicate date-display-start here

`calendar-start: 2015-06-15`

`calendar-end: 2015-06-18`

`location-value: Philadelphia, PA`   - Required - Additional cities can be added using a comma.

`location-type: Domestic`   - Choose from International, Domestic, and Online

`section: events`

`published: true`

`---`

example:
`---`
`permalink: "events/selectusa-hannover-messe-2016.html"`
`layout: sidebar`
`title: SelectUSA at Hannover Messe 2016`
`date-display-start: April 25`
`date-display-end: 29, 2016`
`calendar-start: 2016-04-25`
`calendar-end: 2016-04-29`
`location-value: Hannover, Germany`
`location-type: International`
`section: events`
`published: true`
`---`

Add content to the file, preferably in markdown (html also accepted). 

**Icon list:**

![Date](https://google.github.io/material-design-icons/action/svg/design/ic_event_24px.svg "Date")

`![Date](https://google.github.io/material-design-icons/action/svg/design/ic_event_24px.svg "Date") {{ page.date-display-start}} – {{ page.date-display-end}}`

![Location](http://google.github.io/material-design-icons/social/svg/design/ic_location_city_24px.svg "Location")

`![Location](http://google.github.io/material-design-icons/social/svg/design/ic_location_city_24px.svg "Location") {{ page.location-value }}`

![Contact](https://google.github.io/material-design-icons/action/svg/design/ic_question_answer_24px.svg "Contact")

`![Contact](https://google.github.io/material-design-icons/action/svg/design/ic_question_answer_24px.svg "Contact") Please contact [First Last](mailto:first.last@trade.gov) for more information on the event`

![Time](http://google.github.io/material-design-icons/action/svg/design/ic_schedule_24px.svg "Time")

`![Time](http://google.github.io/material-design-icons/action/svg/design/ic_schedule_24px.svg "Time") Time & Date`

![Room](http://google.github.io/material-design-icons/action/svg/design/ic_room_24px.svg "Room")

`![Room](http://google.github.io/material-design-icons/action/svg/design/ic_room_24px.svg "Room") Room #`

![RSVP](https://google.github.io/material-design-icons/content/svg/design/ic_send_24px.svg "RSVP")

`![RSVP](https://google.github.io/material-design-icons/content/svg/design/ic_send_24px.svg "RSVP") To RSVP for the seminar, [submit this form](URL) by X date`