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
## update-web-pages-charters
## update-web-pages-allid
## update-web-pages-nomcom
## update-web-pages-pwg
## update-web-pages-wgsummary
## update-web-pages-abstracts.orig
## update-web-pages-abstracts
## update-web-pages-meetingagenda
## update-web-pages-soi
## update-web-pages-wginfo
## update-web-pages-abstracts-html
## update-web-pages-agenda-public
## update-web-pages-agenda
