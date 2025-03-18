Personal meetings allow you to schedule one-on-one sessions efficiently. Use the steps below to set up and share your personal scheduling link.

## Steps to Set Up a Personal Meeting

## 1. User Appointment Availability

> [!IMPORTANT]
> Before proceeding with these steps, ensure your [Google Calendar](https://github.com/rtCamp/frappe-appointment/wiki/Google-Calendar-Setup) is configured.

### Steps:
1. Navigate to **User Appointment Availability** Doctype (Search User Appointment Availability in AwesomeBar / Search Bar).

![image](https://github.com/user-attachments/assets/edc919ef-a580-4f2d-85a5-165404eda2cb)


2. Click on **Add User Appointment Availability** if not already created.

![image](https://github.com/user-attachments/assets/63311296-eb29-49fd-8b2b-940db2c41bcb)

![image](https://github.com/user-attachments/assets/5f059243-02cd-417c-9a81-61e25e75578a)

### User Selection:
- Choose your user account.

### Google Calendar:
- Select the Google Calendar you just set up.

### Appointment Time Slot:
Click **Add Rows** and enter details for each weekday you're available:
- **Weekday** (e.g., Monday)
- **Start Time**
- **End Time**

### Enable Personal Meetings:
- Check this field to enable personal meetings.

### Slug:
- Add your personal scheduling link slug if available; update if needed.

### Meeting Provider:
- Choose **Google Meet** or **Zoom** (ensure your Zoom account has a license for meeting creation).

### Response Email Template:
- Select **"Appointment Scheduled."** email template.

### Appointment Durations:
Click **Add Rows** (For a better experience, first click **Add Rows** to insert new entries, then use the **Edit** Icon to Expand Row, then make required modifications).
For each appointment type, add:
- **Title** (e.g., Quick, Standard)
- **Duration** (e.g., 15 minutes, 1 hour)
- **Minimum Buffer Time** (optional, e.g., 15 minutes to ensure gaps between events)
- **Availability Window** (optional, limits the number of future available slots)
- **Limit Booking Frequency** (currently not working; leave at `-1`)
- **Minimum Notice Before Event** (ensures first available slot is at least `x` days from the current date)
- **Save the document**


### View Personal Scheduling Page:
- Click **Copy Scheduler Link** button to copy the **Personal Scheduling** link (If the button is not visible, reload the page).

![image](https://github.com/user-attachments/assets/2ea1ce43-08f6-4130-b8b6-ab1d5baef63e)


Once copied, paste the link into your browser. A page will open where others can schedule meetings with you.  
This public page can now be shared for easy appointment booking.

![image](https://github.com/user-attachments/assets/72b45ffa-06af-406f-9f66-6474a95d738d)

---

## 2. Scheduling a One-on-One Personal Meeting

### Steps:
1. Click on the meeting type you want to schedule (e.g., Standard, Quick, etc.).

![image](https://github.com/user-attachments/assets/5400da7e-4132-4dd4-b01e-d2b1907232eb)

2. Select the desired **date** and **time slot** from the calendar UI.
3. Fill in the meeting form with:
   - Your **Name**
   - Your **Email**
   - (Optional) Add guests by entering **email addresses** (comma-separated).

![image](https://github.com/user-attachments/assets/38f6dbba-25a7-4d2a-962d-8e679a18b350)

4. Click **Schedule Meeting**.

Upon scheduling:
- A dialog box will display all meeting details (**Calendar Event, Meet link, Date & Time**).

![image](https://github.com/user-attachments/assets/492be2a1-eb7a-4528-b312-10fbc8ff10bf)

- You will receive a **calendar invitation** via Gmail.

![image](https://github.com/user-attachments/assets/6e5d7f66-1863-4395-98c7-bfd79437b786)

- Adding the event to your calendar ensures successful scheduling.

---

## 3. Rescheduling a One-on-One Personal Meeting

### Steps:
1. Navigate to **User Appointment Availability** Doctype.

![image](https://github.com/user-attachments/assets/23c33acd-4843-47f7-ac2f-e67b85b24bd3)

2. Click on **Personal Meeting** and select **View Past Meetings**.
3. Click **Copy Reschedule Link** for the desired meeting.

![image](https://github.com/user-attachments/assets/82b24ed7-3331-4dac-851a-77395724c4f2)

4. Send the copied link to the user for rescheduling.

![image](https://github.com/user-attachments/assets/1c35abd0-b6b3-4f76-ab7d-9d93ed50e484)

### User-Initiated Rescheduling:
- After scheduling, users will see a **Reschedule** button in the success dialog box.
- Clicking it allows them to re-schedule a new time slot.

![image](https://github.com/user-attachments/assets/e345dc8e-033c-45c7-8b43-508a00a3c068)

---

## Key Points To Remember:

### Google Calendar Integration:
- Ensure Google Calendar is properly **connected** and **authorized** to sync appointments.

### Appointment Availability:
- Configure your availability carefully to ensure accurate scheduling.

### Personal Scheduling Link:
- Use the generated link to share your availability.

---

## Miscellaneous

## Add 🌄 Banner to your **Personal Meetings**

Give your personal meetings a distinctive and professional touch by adding a custom banner.

### Steps to Add a Banner:

1. Click on the **Awesome Bar / Search Bar**
2. Search for **"User List"** and click on it.

![image](https://github.com/user-attachments/assets/a3259a67-e85b-4296-baa7-51a0fa132829)

3. Find your **User** from the list view and open it.

![image](https://github.com/user-attachments/assets/a490bc84-4264-4d18-9272-a9b2efd9e586)


4. Navigate to the **Settings Tab** and open **Desk Settings**.

![image](https://github.com/user-attachments/assets/a517c5b0-2238-4e1b-8c30-77aa7a916296)

5. **Attach Your Preferred Banner Image** in the Upload dialog box.
   - Ensure the image is not set to **private**; otherwise, it won’t be displayed to external users.

![image](https://github.com/user-attachments/assets/7d623d6f-1783-4182-b562-46618097f5c1)

6. **Enjoy Your Personalized Meeting Experience!** 🎉

![image](https://github.com/user-attachments/assets/1cee8497-c6d5-4ec4-b82a-0b55bd68f271)


