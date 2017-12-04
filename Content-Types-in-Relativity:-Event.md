Relativity is a data model that focuses on relationships between content types - improving the Drupal UI for end-users and reducing query times from the database are just a few of the benefits.

One of the key concepts of Relativity is the use of entity reference. Using entity reference, we build relationships between content types. 

A requirement in Relativity when creating content types and setting up relationships is proper name spacing for machine names and fields.

Let's use an "Event" content type as an example:
![](https://user-images.githubusercontent.com/25870994/32757070-8a56b656-c8ab-11e7-8814-9f594d0167c8.png)

First, we must use consistent name-spacing when we create any content type. 

To start, when we create the content type for an *Event*, we will edit the *machine name* to *even* - sine we are using four characters for the content type, we will need to use four characters for every other content type created in our Relativity data model.

Next, let's look at two common fields:
* **Title**
* **Body**

The *Title* machine name will remain as is. However, we will rename the machine name of the **Body** field to:
**even_body**

Note that we edited the machine name by adding "even" before "body" - this does away with the Drupal core body field name.

From the screenshot, you will notice several tabbed options:
* Days/Times
* Time Slots
* Venue
* Hero
* Webform
* Event Sponsors
* Featured Speakers
* Image Gallery

The items in the tabbed options are separate content types built in to the event as entity references.

What follows is the naming convention based on the "even" machine name:

**Event Content Type Machine Name**: even


Fields | Field Type | Field Name
-- | -- | --
Title | Default |  |
Body | Long text, formatted | even_body
Event Day | Entity reference to eday | even_eday_ref
Featured Speaker | Entity reference to fspk | even_fspk_ref
Schedule Item | Entity reference to sitm | even_sitm_ref
Sponsor | Entity reference to spon | even_spon_ref
Time Slot | Entity reference to tslo | even_tslo_ref
Venue | Entity reference to venu | even_venu_ref
Image Gallery | Entity reference to igal | even_igal_ref