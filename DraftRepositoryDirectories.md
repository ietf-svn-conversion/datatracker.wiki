This is a draft - all information here should be considered to be potentially very incorrect.

Internet-Drafts are stored on the ietf server in several directories.

## The Internet-Draft Repository
 /a/www/ietf-ftp/internet-drafts/::
   This is the active ID repository. The id submission tool places drafts in this directory and a cron job moves drafts out of this directory when they expire

## The Internet-Draft Archive

### Files that have always been controlled through official processes
 /a/www/www6s/draft-archive/::
  This is the ID archive.

  In normal circumstances, this directory is the *only* archive directory that regularly receives new files. 
  The one exception is documented below with unknown-ids.
  Files are moved into this directory by 4 different mechanisms:
   * A cron job moves drafts into this directory from the repository above as they expire.
     (by the [expire-ids](https://github.com/ietf-svn-conversion/datatracker/blob/main/ietf/bin/expire-ids) script)
   * When an active draft is marked as replaced by another draft by the secretariat toolset, it is moved
     into this directory as part of the replacement update.
   * When a new revision of an active draft is added with the secretariat toolset, the previous version is
     moved into this directory.
   * When a draft is marked as published as RFC by the secretariat toolset, the corresponding draft is
     moved into this directory.
  

  Additionally, there are other mechanisms that should be in place, but aren't:
   * When a new revision of an active draft is submitted, the previous version should be moved into this
     directory as part of the submission process.
   * When a draft is marked as replaced by another draft through the draft's document view, in
     [doc.views_draft.replaces()](https://github.com/ietf-svn-conversion/datatracker/blob/ec1db884fa523d39bd52e11d144681deba80df2d/ietf/doc/views_draft.py#L341), the replaced draft
     should be moved to this directory.
  

  There are several subdirectories in this directory. They each have a fixed set of files, described below, 
  that augment the archive. It is expected that these subdirectories would *never* have new files added to
  them.



  **Files in this directory and its subdirectories have always been controlled through our official processes.**


 /a/www/www6s/draft-archive/internet-drafts/::
  This is a snapshot of a previous toolchain's copy of the active ID repository. It has 5544 files in it with dates that range from Apr 26, 2000 to Oct 28, 2005. 

 /a/www/www6s/draft-archive/unknown-ids/::
   This directory contains files that were found in the repository, but the processing toolchain had no record of the draft
   associated with the filename. It is primarily a historic snapshot, but will still get new files if a file somehow ends up
   in the repository with an out-of-sync version, or a name that does not match any existing Document object.

   There are bugs in the code that grooms the repository that are being removed now that have been regularly placing files
   particularly xml files) in this directory. As of this writing, it contains 
   43288 files.
   The oldest is from Mar 1, 2000. The most recent .txt file is from Feb 5, 2014. There are *many* draft xml files,
   here up to Jun 12, 2014. Many of these will be moved to the ID archive proper, where they should have been placed,
   as the bug-fix work progresses and these stats will be updated. See for example changeset:7922.

 /a/www/www6s/draft-archive/expired_without_tombstone::
  This is a snapshot of a previous toolchain's directory of drafts that expired without being replaced by a tombstone.
  It contains 4158 drafts with dates ranging from Oct 29, 2002 to Aug 30, 2013.

### Files that have been out of our official process control

 /a/www/www6s/tool-id-archive::
  This is a static snapshot of the archive from the volunteer maintained tools server with files ranging from Sep 10, 1992
  to Jan 9, 2012. There are more than drafts here - files like all_id2.txt appear as well.

  While confidence in the validity of these files is very high, files in this directory have **NOT** always been controlled through our official processes.

New subdirectories may be added in the future if new fixed sets of files are found to augment the archive further.

## Accessing the Archive

Tools placing drafts in the archive should only add files to /a/www/www6s/draft-archive/internet-drafts.

Tools reading from the archive should never access the above directories directly. Instead, there is a composite view, created using symlinks, at /a/www/www6s/archive/id. This view is maintained by ghostlinkd (see /usr/local/sbin/ghostlinkd and /etc/ghostlinkd.conf). This view is exposed over http at **http://www.ietf.org/archive/id**.

It is possible for a file to appear in more than one of the archive directories above. It is even possible for the contents of files with the same name in different directories to not be identical. The combined view will present the file of a given name using the version that is in the earliest appearing directory in the order listed above.



  

