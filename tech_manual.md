===== Technical Manual =====
<ifauth @admin,@editor>
  * [[new_member|Add new member.]]
</ifauth>

---- datatemplatelist ----
template: tpl_memberlist
cols    : %title%, imgname, phone, email_mail
sort    : firstname
filter  : %pageid%~members:*
and     : type=Group Leader
and     : active=yes
----