# How to Display Microsoft Power BI Dashboards & Reports with OptiSigns
**Source:** https://support.optisigns.com/hc/en-us/articles/360024859713-How-to-Display-Microsoft-Power-BI-Dashboards-Reports-with-OptiSigns

### In this article, we'll show you how to display Microsoft Power BI reports and dashboards on your OptiSigns screens.
 
- [What You'll Need and How It Works](#WhatYoullNeed) 
- [Prepare Your Report in Power BI](#PrepareYourReportInPowerBI) 
- [Create a Power BI App in OptiSigns](#CreateAPowerBIAppInOptiSigns) 
- [Filter a Report](#FilterAReport) 
- [Troubleshooting and Frequently Asked Questions](#Troubleshooting) 
With the Power BI app, you can show a Power BI report or dashboard on any OptiSigns screen. You can rotate through the pages of a report, turn a report into a touch dashboard, or filter one report so each screen shows its own data.

---

## What You'll Need
 
- An OptiSigns account on the [Pro Plus plan or higher](https://www.optisigns.com/pricing)  
- An [OptiSigns-enabled device](https://support.optisigns.com/hc/en-us/articles/360021855653), set up and paired with a screen ([see our Getting Started guide](https://support.optisigns.com/hc/en-us/articles/18823504383891)) 
- A report or dashboard in the Power BI service (app.powerbi.com or Microsoft Fabric) 
- A way to connect to Microsoft, either **Direct Login** or a **Service Principal**  
**Direct Login** uses a Microsoft account that can open the report in Power BI. A **Service Principal** is an app registration in Microsoft Azure, set up for Power BI. See [How to Set Up a Power BI Service Principal for Use in OptiSigns](https://support.optisigns.com/hc/en-us/articles/32860569148819).

---

## How It Works
You create a Power BI app in OptiSigns, connect it to Microsoft, and choose a report or dashboard. Your screens then show it and check for updated data on the interval you set.

A report can play in one of three ways:

 
-  **One page** - The screen shows a single page of the report. 
-  **Rotating pages** - The screen cycles through the pages you select, and you set how long each one stays up. 
-  **Kiosk Mode** - The report becomes a touch dashboard. Viewers tap to filter it and switch pages themselves. 
A dashboard has no pages, so it always shows as a single view.

---

## Prepare Your Report in Power BI
If your report is already in the Power BI service, you can skip this section and pick it with **Browse** when you create the app. If you would rather paste a link, copy it as shown below.

### Copy the Link to a Report
Open the report in your browser and copy the URL from the address bar. Do not use a **Share** link.

### Publish a Report from Power BI Desktop
A report that exists only on your computer has to be published first. In Power BI Desktop, click **Publish** on the **Home** ribbon.

Choose the workspace to publish to and click **Select**.

When publishing finishes, click the **Open** link to open the report in Power BI. You can then copy its URL from the address bar.

For more, see Microsoft's guide [Publish and share in Power BI](https://docs.microsoft.com/en-us/power-bi/guided-learning/publishingandsharing?tutorial-step=11).

---

## Create a Power BI App in OptiSigns
In the OptiSigns portal, go to **Files/Assets** and click **Apps**.

Search for **Power BI** and select it.

The app opens with four sections: **Connect**, **Dashboard**, **Filters**, and **Display**. Under **Choose Authentication Method**, select **Direct Login** or **Service Principal**.

### Connect with Direct Login
Click **Sign in with Microsoft** and sign in with an account that can open the report. When it works, the button reads **Authorized with Microsoft as**, followed by your name.

### Connect with a Service Principal
A service principal is not tied to one person's Microsoft account, so your screens keep working when someone leaves or changes their password.

Select **Service Principal**, then choose your connection under **Select Service Principal Integration**.

If you have not added a connection yet, open the dropdown and click **New Power BI connection**.

You can also add one from the Integrations page. Click your avatar at the top right, then **More**, then **Integrations**, and click **Add Connection**.

Search for **Power BI** and select it.

Either way, you will see the **Add Azure Service Principal** form. Fill it in with the details from your Azure app registration:

 
-  **Name** - Anything that helps you recognize this connection. 
-  **Application (client) ID** - The ID of the app registration. 
-  **Application (client) Secret** - The secret you created for it. 
-  **Directory (tenant) ID** - The ID of your Microsoft organization. 
Click **Add**.

Your service principal also needs access to the workspace your report is in, and that workspace needs to be on a dedicated capacity (Microsoft Fabric or Premium).

### Choose Your Report or Dashboard
In the **Dashboard** section, click **Browse** and pick a workspace.

Choose the report or dashboard and click **Select**.

OptiSigns fills in the URL. It also fills in **Name** if you left it blank. The name is what you will see in your Files/Assets list, and you can change it.

You can also paste a link into **Select report or Enter URL**. Links from app.powerbi.com and Microsoft Fabric both work.

### Rotate Through Report Pages
Under **Select Pages**, select each page you want to show and enter how many seconds it stays on screen. A page starts at 120 seconds, and the minimum is 30. You can select up to 20 pages, and they play in the order they have in the report.

To show one page only, leave every page unselected. The screen shows the page your link points to, or the report's default page.

Turn on **Enable Kiosk Mode** to let viewers tap the report to filter it and switch pages. Under **Page Tabs**, choose whether the page tabs appear at the **Bottom** or on the **Left**.

### Set the Update Interval
Click **Display** and set **Update Interval**, which is how often the app checks for updated data. The default is 600 seconds (10 minutes), which is also the fastest setting.

If you selected any pages, **Update Interval** is greyed out. Each page updates on its own page time instead.

### Save and Assign the App to a Screen
Click **Save**. The app stays open, and the preview appears after the first save.

Then go to **Screens** and click **Edit** on the screen you want to use. Set **Content Type** to **Asset**, choose your Power BI app, and click **Save**.

You can also add the app to a [Playlist](https://support.optisigns.com/hc/en-us/articles/28295104605843) or [Schedule](https://support.optisigns.com/hc/en-us/articles/360016981853). A Kiosk Mode report cannot go in a playlist, so assign it to the screen directly.

---

## Filter a Report
Filters let a report show only the data a screen needs. For example, a sales report can show only the Central region. Filters work with reports, not dashboards.

### Find the Table, Column, and Value
Each filter needs a **Table**, a **Column**, and a **Value** from your report. To find them, open the report in Power BI and click **Edit** (the pencil icon).

In the **Data** pane, each group is a table, and each field inside it is a column. Select a column to see its values in the **Filters** pane. In this example, **Manufacturer** is the table, the **Manufacturer** field inside it is the column, and names such as **Abbas** are the values.

### Create a Filter
In the Power BI app, click **Filters**, then **Add Your First Filter**.

Enter the table, column, and value exactly as they appear in Power BI. Here, the report shows only rows where **Region** in the **Account** table is **Central**.

To match values another way, change **Is** to a different operator, such as **Contains**, **Starts With**, or **Greater Than**. **Is Blank** and **Is Not Blank** do not need a value.

To check the same column for more than one thing, click **+** to add a condition. Then choose **AND** or **OR** next to **Condition Logic**.

To filter on a different column, click **Add New Filter**. Each filter is numbered in order.

Click **Save** when you are done. OptiSigns leaves out any filter that is missing a table, a column, or a value, so check that each one is complete.

### Show Different Data on Each Screen
One Power BI app can show different data on different screens. You give each screen an attribute, such as its location, and use that attribute as the filter value.

Go to **Screens** and click **Edit** on the screen. Open **Advanced**, then **More**, and click the wrench icon (**Device Additional Attributes**).

Click **New Attribute**.

Enter a key and a value, such as **Location** and **Central**. Keys cannot contain spaces, and each screen can have up to 10 attributes.

Click **Update**, then click **Save** on the **Edit Screen** dialog. The attribute is not stored until you save the screen. Repeat this for each screen, with its own value.

In the Power BI app, enter the key in double curly braces as the filter **Value**, such as `{{Location}}`. Each screen then fills in its own value.

For more about attributes, see [Edit Screen Options](https://support.optisigns.com/hc/en-us/articles/360048914673#attributes).

### Save and Reuse Filters
To use the same filters in another Power BI app, click **Save Filter**.

Enter a **Filter Name** and, if you like, a **Description**. Then click **Save My Filters**. Everyone who builds Power BI apps in your account can use the saved filter.

In the other app, click **Load Filter** and choose the filter from the list. This replaces any filters already in that app.

To change a saved filter, click the pencil icon next to it, make your changes, and click **Update Filter**. To delete it, click the trash icon.

---

## Troubleshooting
Here are a few of the more common issues our customers may face when using the Power BI app, and how to solve them.

#### "Please enter a valid Power BI or Fabric URL"
The link must start with `https://app.powerbi.com/` or `https://app.fabric.microsoft.com/`. Copy it from your browser's address bar, or use **Browse** instead.

#### "This link doesn't point to a report or dashboard."
The link is from Power BI but opens something else, such as a workspace. Open the report itself and copy that URL. You can still save the app with this message showing, but it will have nothing to display.

#### Browse Is Greyed Out
Connect to Microsoft first. In the **Connect** section, sign in with **Direct Login** or choose a Service Principal connection.

#### "Could not load workspaces."
With **Direct Login**, sign in to Microsoft again. With a **Service Principal**, check in Power BI that it has access to the workspace.

#### "No pages found for this report."
Check that the report opens in Power BI, then click **Reload** next to **Select Pages**.

#### "These pages are no longer in this report:"
A page you selected has been deleted from the report in Power BI. To clear the message, create a new Power BI app for the report and select the pages you want to show.

#### Enable Kiosk Mode Is Greyed Out
Kiosk Mode is not available for dashboards, or while two or more pages are selected. Clear the extra pages under **Select Pages** and try again. If you already saved the app with two or more pages, create a new Power BI app for Kiosk Mode.

#### "Ask a team admin to add a Power BI connection"
Your role cannot add connections. Ask an account admin or Teamspace admin to add one, as shown in [Connect with a Service Principal](#ConnectWithAServicePrincipal).

#### My Screen Says My Power BI Access or Sign-In Has Expired
Microsoft has ended the sign-in, often because of a password change or a new security policy. Open the Power BI app in OptiSigns, click **Authorized with Microsoft as**, sign in again, and click **Save**. To avoid this in future, connect with a Service Principal.

#### My Screen Says the Workspace Is on Shared Capacity
A Service Principal can only show reports from a workspace on a dedicated capacity. Ask your Power BI admin to move the workspace to Microsoft Fabric or Premium, or change the app to **Direct Login**.

#### My Report Shows in the Portal but Not on My Screen
This is usually a network issue. Check that the screen's network allows Microsoft's Power BI sites. An older smart TV may also have a browser that is too old for Power BI. In that case, connect an [OptiSigns Android Player](https://www.optisigns.com/product/hardware/android-player) to the TV.

#### My Report Is Slow or Crashes
Large reports need more memory and processing power than many built-in TV players have. We recommend the [OptiSigns Pro Player](https://www.optisigns.com/product/hardware/pro-digital-signage-player) or [ProMax Player](https://www.optisigns.com/product/hardware/promax-digital-signage-player) for them.

---

## Frequently Asked Questions

#### Should I Use Direct Login or a Service Principal?
**Direct Login** is quicker to set up. Your screens depend on that person's Microsoft account, so the report stops if the account is disabled or its password changes.

A **Service Principal** takes more setup in Azure, but it does not depend on one person. It suits organizations with many screens.

#### How Do I Make a Report Fit My Screen?
In Power BI, open the report and click **Edit**. Then click **View**, choose **Fit to page**, and save the report.

#### Is My Microsoft Account Safe?
Yes. You sign in on Microsoft's own page, so OptiSigns never sees your password. OptiSigns asks only for read access, and the access tokens it keeps are encrypted. Your Microsoft admin can review or remove that access at any time. See [How to Approve OptiSigns as an Enterprise App on Microsoft Azure](https://support.optisigns.com/hc/en-us/articles/4403616315539).

#### Does This Work with Power BI for US Government?
No. The Power BI app does not accept links from Power BI for US Government (GCC or GCC High). As a workaround, you can show the report through the [SharePoint app](https://support.optisigns.com/hc/en-us/articles/4414539282067).

---

## Contact Support
Visit the [OptiSigns Help Center](https://support.optisigns.com/hc/en-us) or contact [support@optisigns.com](mailto:support@optisigns.com) for additional help with the Power BI app.

---

## Related Articles
 
- [How to Set Up a Power BI Service Principal for Use in OptiSigns](https://support.optisigns.com/hc/en-us/articles/32860569148819?ref=related) 
- [How to approve OptiSigns as Enterprise App on Microsoft Azure (for Power BI, Calendar, etc. access)](https://support.optisigns.com/hc/en-us/articles/4403616315539?ref=related) 
- [Displaying SharePoint Sites on OptiSigns](https://support.optisigns.com/hc/en-us/articles/4414539282067?ref=related) 
- [How to Use Microsoft PowerPoint with OptiSigns](https://support.optisigns.com/hc/en-us/articles/4414355658899?ref=related) 
- [Broadcast: Send Scheduled Snapshots of Your Dashboards](https://support.optisigns.com/hc/en-us/articles/55416185869331?ref=related)