Entity reference is a central component of Relativity. Thankfully, it is now part of Drupal 8 core.

In the "Event" example, entity reference is used extensively to pull in fields from other content types. One of those content types is "Event Day."

"Event Day" is a spartan content type - there will be a default title and a date field ***for later**, note the fields in screenshot below . . . are the time slots from the "Time Slot" content type (entity reference)?*:
![](https://user-images.githubusercontent.com/25870994/32612539-8abd68ba-c536-11e7-8166-35bff03b2707.png)

**Event Day Machine Name**: eday

Fields | Field Type | Field Name
-- | -- | --
Title | Default | |
Date | Date only | eday_date
