Entity reference is a central component of Relativity. Thankfully, it is now part of Drupal 8 core.

In the "Event" example, entity reference is used extensively to pull in fields from other content types. One of those content types is "Featured Speaker."

The "Featured Speaker" content type display allows for three different sets of fields to be pulled into the "Event" content type:
![](https://user-images.githubusercontent.com/25870994/32612542-8b13b2d8-c536-11e7-92af-2d5379950c34.png)

**Identity** provides the basic information - first and last name, contact info, a bio and a profile picture.

**Employer** provides the employer info of the featured speaker.

**Social** provides fields for the featured speaker's social media profiles.

**Content Type Machine Name**: fspeak

Fields | Field Type | Field Name
-- | -- | --
First Name| Plain text | fspk_first_name |
Middle Initial | Plain text  | fspk_middle_initial
Last Name | Plain text | fspk_last_name
Company | Plain text  | fspk_company
Work Title | Plain text | fspk_work_title
Email | Email | fspk_email
Drupal Profile Link | Link | fspk_drupal_profile_link
Twitter Profile Link | Link | fspk_twitter_profile_link
Website Link | Link | fspk_website_link
Portrait | Image | fspk_portrait		
Bio | Long text, formatted | fspk_bio
