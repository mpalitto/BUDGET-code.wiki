When the user opens the APP will need to login if not already.

email, password will need to be entered.

## TOP BAR
When the user logs-in, the default group will be selected and shown on the TOP BAR as the selected one from dorp down list.
Switching group will be as easy as select an existing one from the drop down list.

At the other end of the TOP BAR will be the user name with a drop down list which will give the option to log-out.

## USER SETTINGS PAGE
User nick name, email, password and default group can be edited from this page

## USERs SETTINGS TABLE
|email|nick name|default groupID|default groupName|password|
|-----|---------|---------------|-----------------|--------|
|m@a.c|  Marco  | m@a.c-White-Family |White Family | 123 |
|w@b.c|  Wife   | m@a.c-White-Family |White Family | 456 |
## INVITATION PAGE 
When the user logs in, he can create a new GROUP and/or send INVITATIONs to others within the INVITATION PAGE.

He will need to select a group from the drop down list or select a ADD NEW for creating a new one. NOTE: only the groups where he is ADMIN will show in the list.

He will able to enter the emails of ppl to invite and by pressing the SEND button and INVITATION EMAIL will be sent as well as an invitation to the HUB.

NOTE: the INVITATION EMAIL is sent to inform the recipient of the invitation in case he/she doesn't have the APP installed yet. Once the user install the APP and logs-in, the APP request for any invitation to the HUB.

By selecting the group the list of the current members is shown and members can also be removed from group.

When a member is removed should be given an explanation (a pop up which ask to enter the motivation).
## GROUPs/MEMBERs TABLE
|GROUP ID(Primary Key)|GROUP NAME|EMAIL|MEMBER NICK NAME|PRIVILEGE|SCORE|
|---------------------|----------|-----|----------------|---------|-----|
| marco.email@domainX.com-White-Family|White Family|marco.email@domainX.com|Marco White|admin|8|
| marco.email@domainX.com-White-Family|White Family|julie.email@domainY.com|Julie White|member|6|
| john.email@domainXYZ.com-Soccer-Team|Soccer Team|john.email@domainXYZ.com|John Kennedy|admin|9|
| john.email@domainXYZ.com-Soccer-Team|Soccer Team|marco.email@domainX.com|Marco White|admin|7|

NOTE: GROUP ID is derived EMAIL of group creator + GROUP-NAME where GROUP-NAME is GROUP NAME with the spaces " " replaced by the minus sign "-"

In the table above it shows MARCO WHITE GROUPs/MEMBERs TABLE:
* Marco is part of 2 groups (**White Family** and **Soccer Team**)
* Marco is the creator of the **White Family** group
* Marco is **Admin** in both groups