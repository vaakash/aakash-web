---
title: Advanced Scheduling
menu_order: 8
taxonomy:
    doc_category: wordpress-plugins
---

With Announcer PRO you can schedule one announcement to appear during several separate windows instead of creating a separate announcement for each event or promotion. Set each date range once, and the announcement will appear whenever one of those ranges is active.

Use multiple date ranges when an announcement should appear during several separate periods, such as a set of event dates or promotional windows.

![Selecting multiple schedules in Announcer PRO](/_images/ancrp-advanced-scheduling.png)

## Set up the schedule

1. In your WordPress dashboard, go to **Announcer** and add an announcement or edit an existing one.
2. In **Display the announcement**, select **Schedule**.
3. Under **Schedule duration**, set the **From** and **To** date and time for the first period.
4. To add another period, click **Add date range**, then enter its **From** and **To** date and time. Repeat for each period you need.
5. Choose the **Timezone** to use for all the date ranges.
6. Save or publish the announcement.

The announcement appears when the current date and time falls within **any** of its configured ranges. It stays hidden outside those periods. The ranges are separate one-time periods; they do not repeat automatically.

You can leave **From** blank for a range with no start limit, or **To** blank for a range with no end limit. If both are blank, that range does not restrict when the announcement appears.

To remove a period, click **Remove** beside its date range.