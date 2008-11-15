# Legacy Scripts Documentation

Legacy scripts in size order, starting from the smallest to the largest. 

## update-web-pages-export-minutes

This script takes items not yet exported from the minutes and saves telechat minutes to iesg.<telechat_date> (for example: http://www.ietf.org/iesg/iesg.2008-10-09)

The information is found from **telechat_minutes** table by searching all rows not having **exported** == 0, and getting **id**, **telechat_data**, and **telechat_minute**. After that it updates **exported** of those **id**s it processed to 1.


```
# Pseudo-code:
  SQL SELECT id,telechat_date,telechat_minute 
      FROM telechat_minutes
      WHERE exported=0;
  for each id:
    write the telechat_minutes to ietf-ftp/iesg/iesg.telechat_data file
    SQL UPDATE telechat_minutes SET exported=1 WHERE id=<id>
```


## update-web-pages-wgdescriptions

This script generates list of working group names, either in by acronym (if -byacronym option is given to script) order, or in the area name, working group name order. After it has generated the list of working groups, it calls **update-web-pages-wginfo** with the group acronym and with **-description -id** options to get the group description.

The output file is either ietf-ftp/ietf/1wg-charters.txt (http://www.ietf.org/ietf/1wg-charters.txt) or ietf-ftp/ietf/1wg-charters-by-acronym.txt (http://www.ietf.org/ietf/1wg-charters-by-acronym.txt) depeding whether the groups were printed in the acronym order or in name order.

To get the active working groups in the acronym order is quite simple, get all groups from **groups_ietf** which have **group_type_id** ## 1 and **status_id** 1 and then find a matching entry from **acronym** table so that **group_acronym_id** from the **groups_ietf** matches the **acronym_id** in the **acronym** table.

```
# Pseudo-code:
  SQL SELECT a.acronym
      FROM acronym a, group_ietf g
      WHERE g.group_acronym_id = a.acronym_id
        AND g.group_type_id = 1
        AND g.status_id = 1
      ORDER BY a.acronum;
  write acronym list out
  for each acronym:
    call update-web-pages-wginfo acronum -description -id and append
    its output to the final output
```


To get the active working groups in the area name, group name order is bit more complicated, becase you need to find the group name from the same **acronym** table but this time matching the **acronym_id** in the **acronym** table to the **area_acronym_id** in the **area_group** table, and in addition you need to match **group_acronym_id** if the **area_group** with the **group_acronym_id** in the **group_table**, and then you need to sort the result by sorting first the **name** field of the **acronym** table with matching **area_acronym_id** in the **area_groups** table (i.e. the area name), and secondly sort it with the **name** field in the **acronym** table matching the **acronym_id** of the **group_acronym_id** in the **groups_ietf** table.

It might be easier to just find the list of areas first and sort them by name, and then for each area find the group acronyms sorted by group name.

```
# Pseudo-code:
  SQL SELECT a.acronym
      FROM acronym a, acronym a2, group_ietf g, area_group c
      WHERE g.group_acronym_id = a.acronym_id
        AND g.group_type_id = 1
        AND g.status_id = 1
        AND g.group_acronym_id = c.group_acronym_id
        AND c.area_acronym_id = a2.acronym_id
      ORDER BY a2.name, a.name;
  write acronym list out
  for each acronym:
    call update-web-pages-wginfo acronum -description -id and append
    its output to the final output
```

## update-web-pages-wgwebmail

This script generates this page:
  http://www.ietf.org/WG-WEB-Mail.html
which is a list of current and past WG web-based mailing list archives.

```
# db code from script:
 select email_archive,acronym,name from groups_ietf, acronym where group_acronym_id=acronym_id
    and email_archive is not null and email_archive <> '' and
    (email_archive like 'www%' or email_archive like 'http%') and
    acronym <> '2000' and acronym <> '822ext' order by acronym
```

## update-web-pages-charters
## update-web-pages-allid
## update-web-pages-nomcom
## update-web-pages-pwg
## update-web-pages-wgsummary

This script is used to generate two pages:
  http://www.ietf.org/ietf/1wg-summary.txt 

  http://www.ietf.org/ietf/1wg-summary-by-acronym.txt

This is a text summary list of WGs sorted either by area or acronym, including:
WG title, WG acronym, WG area, WG chair(s), WG mail list, "To join" and "archive"

A few blobs of SQL are used to collect this information.

## update-web-pages-abstracts.orig
## update-web-pages-abstracts

(being looked at by Jelte)

## update-web-pages-meetingagenda
## update-web-pages-soi
## update-web-pages-wginfo

This script is used by **update-web-pages-wgdescriptions** script to generate the actual working group info page. It has following options: -id (show the current internet drafts) -rfc (show the RFCs produced by the group) -gm (show the current goals and milestones) -charter (Generate a text charter for the WG (includes -descdription and -gm) -description (show the working group description). The **update-web-pages-wgdescriptions** only uses -id and -description so only those are documented here. 

XXX intermediate save, continuing shortly.

## update-web-pages-abstracts-html
## update-web-pages-agenda-public
## update-web-pages-agenda
