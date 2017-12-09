Entity reference is a central component of Relativity. Thankfully, it is now part of Drupal 8 core.

In the "Event" example, entity reference is used extensively to pull in fields from other content types. One of those content types is "Time Slot."

The "Time Slot" content type has the essential "time" elements - a day, a start time and an end time along with meridiems to distinguish between morning and afternoon/night hours.
![](https://user-images.githubusercontent.com/25870994/32612547-8b9e1fc2-c536-11e7-8dcf-3863e805e26a.png)

**Time Slot Machine Name**: tslo

Fields | Field Type | Field Name
-- | -- | --
Title | Default | |
Start Hour| List text (1-12) | tslo_start_hour
Start Minute | List text (0-55) by 5 | tslo_start_minute
Start Meridiem | List text AM-PM  | tslo_start_meridiem
End Hour | List text (1-12) | tslo_end_hour
End Minute | List text (0-55) by 5 | tslo_end_minute
End Meridiem | List text AM-PM | tslo_end_meridiem
