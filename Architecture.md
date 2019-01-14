When a user opens the APP will need to login by entering email and password.

## APP LAYOUT
The screen will have a navigation TOP BAR and APP page for the rest of the screen.


## TOP BAR
There are 2 drop down list: GROUP and NAV
After the user logs-in, the TOP BAR will show the GROUP drop down list with the default group already selected, and the NAV to the SUMMERY PAGE selected.

Selecting from the GROUP drop down list will select the group data to be shown.

Selecting the logout from NAV drop-down list will logout the user from app.

## SUMMERY PAGE
Wants to give an overall status of the GROUP.
* health rating (1 - 10 with 10 good)
* activity list since last time
* spent/budget

## TRANSACTION PAGE
transactions' list ordered by date with expenses amont, category, %budget, who did the expense.

## BUDGET PAGE
create/edit budget tree

## USER PROFILE PAGE
User nick name, email, password and default group can be edited from this page.
It shows the group list
It will be possible to remove itself from groups where he is not ADMIN or where he is ADMIN but there is at least another ADMIN for the group or there are no other members.


## USERs SETTINGS TABLE
|email|nick name|--default groupID---|default grpName| pwd |
|-----|---------|--------------------|---------------|-----|
|m@a.c|  Marco  | m@a.c-White-Family |  White Family | 123 |
|w@b.c|  Wife   | m@a.c-White-Family |  White Family | 456 |

## GROUP ADMIN PAGE 
When the user logs in, he can create a new GROUP and/or send INVITATIONs to others using the INVITATION PAGE.

He will need to select an existing group from the drop down list OR select a ADD NEW for creating a new group. NOTE: only the groups where the user is ADMIN will show in the list.

The user will be able to enter emails of ppl to invite, and by pressing the SEND button, INVITATION EMAILs will be sent as well as invitation messages to the HUB.

NOTE: the INVITATION EMAIL is sent to inform the recipient of the invitation in case he/she doesn't have the APP installed yet. Every time the user logs-in, the APP requests for any invitation to the HUB and warns the user if any are available.

When the group is selected the list of the current members is shown, members can also be removed from group.

When a member is removed should be given a motivation (a pop up which ask to enter the motivation).

## GROUPs/MEMBERs TABLE
|GROUP ID(Primary Key)|GROUP NAME|EMAIL|MEMBER NICK NAME|PRIVILEGE|SCORE|
|---------------------|----------|-----|----------------|---------|-----|
| marco.email@domainX.com-White-Family|White Family|marco.email@domainX.com|Marco White|admin|8|
| marco.email@domainX.com-White-Family|White Family|julie.email@domainY.com|Julie White|member|6|
| john.email@domainXYZ.com-Soccer-Team|Soccer Team|john.email@domainXYZ.com|John Kennedy|admin|9|
| john.email@domainXYZ.com-Soccer-Team|Soccer Team|marco.email@domainX.com|Marco White|admin|7|

NOTE: GROUP ID is derived from the EMAIL of the group creator + GROUP-NAME where GROUP-NAME is GROUP NAME with the spaces " " replaced by the minus sign "-"

In the table above it shows MARCO WHITE GROUPs/MEMBERs TABLE:
* Marco is part of 2 groups (**White Family** and **Soccer Team**)
* Marco is the creator of the **White Family** group
* Marco is **Admin** in both groups