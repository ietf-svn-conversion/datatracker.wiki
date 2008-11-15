# Legacy Scripts Documentation

Legacy scripts in size order, starting from the smallest to the largest. 

## update-web-pages-export-minutes

This script takes items not yet exported from the minutes and saves telechat minutes to /a/www/ietf-ftp/iesg/iesg.<telechat_date>.

The information is found from **telechat_minutes** table by searching all rows not having **exported** == 0, and getting **id**, **telechat_data**, and **telechat_minute**. After that it updates **exported** of those **id**s it processed to 1.


```
# Pseudo-code:
  SQL SELECT id,telechat_date,telechat_minute 
      FROM telechat_minutes
      WHERE exported=0;
  for each id:
    write the telechat_minutes to /a/www/ietf-ftp/iesg/iesg.telechat_data file
    SQL UPDATE telechat_minutes SET exported=1 WHERE id=<id>
```


## update-web-pages-wgdescriptions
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
## update-web-pages-meetingagenda
## update-web-pages-soi
## update-web-pages-wginfo
## update-web-pages-abstracts-html
## update-web-pages-agenda-public
## update-web-pages-agenda
