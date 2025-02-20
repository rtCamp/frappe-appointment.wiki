# System Setup

## 1. Google Calendar Setup

### Create a Google Project (If Not Already Created)
1. Visit [Google Cloud Project Creation](https://console.cloud.google.com/).
2. Create a project with a suitable name and location.

![image](https://github.com/user-attachments/assets/7f7bf31b-f44a-4048-b6a0-917aaa7c6319)

### Set Up Consent Screen
1. Navigate to **Consent Screen Setup**.
2. Choose **User Type**:
   - **Internal**: For organizational use (requires Google Workspace).
   - **External**: Requires app verification due to sensitive scopes.
3. Fill out the following:
   - **App Name**: Enter a name for your app.
   - **Support Email**: Add your contact email.
   - **Authorized Domain**: Provide your app's domain or skip to auto-generate.

![image](https://github.com/user-attachments/assets/2721844d-5bef-4562-b6ca-303ab2713502)

### Add Required Scopes
1. Click **Add or Remove Scopes**.
2. Either include the full `https://www.googleapis.com/auth/calendar` scope or add the following fine-grained scopes:

| API                   | Scope                                      |
|-----------------------|------------------------------------------|
| Google Calendar API   | `.../auth/calendar.calendarlist.readonly` |
| Google Calendar API   | `.../auth/calendar.events.freebusy` |
| Google Calendar API   | `.../auth/calendar.events.public.readonly` |
| Google Calendar API   | `.../auth/calendar.calendarlist` |
| Google Calendar API   | `.../auth/calendar.calendars` |
| Google Calendar API   | `.../auth/calendar.calendars.readonly` |
| Google Calendar API   | `.../auth/calendar.events` |
| Google Calendar API   | `.../auth/calendar.events.owned` |
| Google Calendar API   | `.../auth/calendar.events.owned.readonly` |
| Google Calendar API   | `.../auth/calendar.events.readonly` |

### Enable Calendar API
1. Visit [Calendar API Marketplace](https://console.cloud.google.com/marketplace/product/google/calendar-json.googleapis.com).
2. Click **Enable**.

![image](https://github.com/user-attachments/assets/041a4ba8-8cf3-4e7d-9c20-af2a58a00f14)


### Create OAuth Credentials
1. Navigate to [Google API Credentials](https://console.cloud.google.com/apis/credentials).
2. Select **Create Credentials > OAuth Client ID**.

![image](https://github.com/user-attachments/assets/648d1d3b-d81c-43fc-950d-84fba44de2d9)

3. Configure:
   - **Application Type**: Web application.
   - **Authorized JavaScript Origins**: Add your Frappe app’s base URL (must use HTTPS).
   - **Authorized Redirect URIs**:  

```
   <BASE_URL>?cmd=frappe.integrations.doctype.google_calendar.google_calendar.google_callback
```
Replace `<BASE_URL>` with your Frappe installation URL, e.g., `https://erp-dev.rt.gw`.

![image](https://github.com/user-attachments/assets/1853336d-e54a-4c24-a64a-571ae7c90cde)


4. Save the generated **Client ID** and **Client Secret**.

> **Note**: Use the same OAuth credentials for other Frappe integrations like Gmail Threads or Drive.

---

## 2. Frappe Scheduler Setup

### Install the App (using bench)
```sh
bench get-app git@github.com:rtCamp/frappe-scheduler.git
bench --site {sitename} install-app frappe-scheduler
```

### Configure Google Settings

### Steps:
1. Log in as **Administrator** in Frappe.
2. Navigate to **Google Settings**:
   - Enable **Google API**.
   - Enter the saved **Client ID** and **Client Secret**.

![image](https://github.com/user-attachments/assets/02ed9f2b-cbdd-4a8d-9d68-41a64a7481a6)

---

## Google Calendar Setup

> **Note:** These steps must be performed by each user with their own account (not the administrator account).

### Steps:
1. Navigate to **Google Calendar List** from the **Awesomebar**.

![image](https://github.com/user-attachments/assets/c853a92d-bb25-4c26-ac4b-16dc87365e03)

2. Click on **Add Google Calendar** button.
3. Fill in the required details:
   - **Calendar Name**  
   - **User**
4. Click **Save**.
5. Once the document is saved, authorize your calendar by clicking **Authorize Google Calendar Access**.
6. Verify that **Is Google Calendar Authorized** is checked.
7. Check **Ignore All Day Events** if you want to allow scheduling during event days.

![image](https://github.com/user-attachments/assets/4ea72f02-9038-4ac4-a8a9-53eb85af862b)

![image](https://github.com/user-attachments/assets/572ad404-c9ec-4554-aeaa-e97e0da88644)

---

## Existing Calendar

If a calendar is already linked, ensure that:
- It is **Enabled**.
- It is **Authorized**.
- Zoom User Email
  - Ensure that the **Zoom User Email** matches the email address you want to use with Zoom.  
If incorrect, update and save the changes.


