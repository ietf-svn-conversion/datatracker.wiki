# Filters

django templates use filters to convert data from database format to presentation format.

Here are the filters and tools that need them:

 * higlight email (GEN_UTIL.pm/parse_email_list() + optionally make_one_per_line())
  * liaisondetail_detail.html
 * wrap text intelligently (GEN_UTIL.pm/format_comment_text() )
  * liaisondetail_detail.html
 * add <br> and <p> tags to plain text to render in html
  * this is the text_to_html in GEN_UTIL.pm and can be done with |escape|linebreaks

Documentation on writing filters:

 * http://www.djangoproject.com/documentation/templates_python/#writing-custom-template-filters

Documentation on existing filters, since Bill has already duplicated some effort:

 * http://www.djangoproject.com/documentation/templates/#built-in-filter-reference

Some initial filter code is in ietf/idtracker/templatetags/ietf_filter.py
