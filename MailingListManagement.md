# mailing list request

- [ ] request_list.cgi
    - [ ] gets domain, type of request
        - [ ] -> request_list.cgi
    - [ ] validates initial request
        - [ ] "new/move wg mailing list" can't be processed if the list
              already exists, "delete wg mailing list" can't be
              processed if the list doesn't exist
    - [ ] (optionally) gets disclosure that  I claim to be allowed to
          do irtf/iab lists
        - [ ] -> request_list.cgi
    - [ ] gets form (add, edit or delete)
        - [ ] -> request_confirm.cgi
- [ ] request_confirm.cgi
    - [ ] validates form
    - [ ] figure out approver, based on domain and type of list
        - [ ] @ietf.org:
            - [ ] all ADs "Bill Fenner (rtg AD)"
            - [ ] Non-WG:
                - [ ] all ADs "Bill Fenner (rtg AD)"
                - [ ] all Chairs from "chairs" table except 'IAB
                      Executive Director' "Olaf Kolkman (IAB Chair)"
                - [ ] "Ray Pelletier (IAD)"   (( note: this should be
                      in a database table, perhaps "chairs" or a new
                      "roles" table? ))
            - [ ] Move Existing WG List to ietf.org: WG Chairs
        - [ ] @irtf.org:
            - [ ] IRTF chair
        - [ ] @iab.org:
            - [ ] IAB chair
            - [ ] IAB Executive Director
    - [ ] requests confirmation with summary info, and asks for
          approver.
        - [ ] unless the submitter's email address is the same as one
              of the approvers, in which case it knows who the approver
              will be and this page just has the summary info and says
              "confirm"
    - [ ] -> request_mail.cgi
- [ ] request_mail.cgi
    - [ ] send email with url, display confirmation
        - [ ] if you are the approver, special confirmation
    - [ ] inserts row into table
        - [ ] my $mailing_list_sql = ($mail_type==5 or $mail_type==6)?
              "insert into mailing_list
              (mailing_list_id,request_date,mlist_name,requestor,request
              or_email,mail_type,auth_person_or_org_tag,reason_to_delete
              ,domain_name) values
              ('$mailing_list_id',current_date,$mlist_name_q,$requestor_
              q,$requestor_email_q,$mail_type,$auth_person_or_org_tag,$r
              eason_to_delete_q,'$domain_name')"
              :
              "insert into mailing_list
              (mailing_list_id,request_date,mlist_name,short_desc,long_d
              esc,requestor,requestor_email,admins,archive_remote,archiv
              e_private,initial,welcome_message,welcome_new,subscription
              ,post_who,post_admin,mail_type,auth_person_or_org_tag,doma
              in_name) values
              ('$mailing_list_id',current_date,$mlist_name_q,$short_desc
              _q,$long_desc_q,$requestor_q,$requestor_email_q,$admins_q,
              $archive_remote_q,$archive_private,$initial_q,$welcome_mes
              sage_q,$welcome_new_q,$subscription,$post_who,$post_admin,
              $mail_type,$auth_person_or_org_tag,'$domain_name')";


----

- [ ] request_area_confirm.cgi
    - [ ] Display details, give approve/deny actions
    - [ ] -> request_approve_mail.cgi
- [ ] request_approve_mail.cgi
    - [ ] send email to ietf-action, cc: requestor (or to tester)
    - [ ] if approved
        - [ ] update mailing_list row, approved=1, approved_date=today
        - [ ] update none_wg_mailing_list row, status = -1, where
              list_url ends with list_name or list_name@domain_name (is
              this part actually used?)
    - [ ] if not approved
        - [ ] update mailing_list row, approved # -1, approved_date
              today
    - [ ] update mailing_list row with add_comments


----

 - [+] nwg_list.cgi

 - [ ] nwg_list_submit.cgi
