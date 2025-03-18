Group meetings help coordinate discussions involving multiple participants. Follow the steps below to create and share a group scheduling link.

## Steps to Set Up a Group Meeting

## 1. Setup Appointment Group

> [!IMPORTANT]
> Before proceeding with these steps, ensure your [Google Calendar](https://github.com/rtCamp/frappe-appointment/wiki/Google-Calendar-Setup) is configured.

### Steps:
1. Navigate to **Appointment Group** Doctype.

![image](https://github.com/user-attachments/assets/98843096-baa6-4cf6-88eb-e1652d86c649)

2. Click on **+ Add Appointment Group** Button.

![image](https://github.com/user-attachments/assets/440ae973-ab5b-467f-abaf-cfdd601f472f)

3. Fill in the fields as follows:

   - **Group Name**: A title for the appointment group.
   - **Event Creator**: Link it to the Google Calendar that should be used to create the events for this group.
   - **Members**: Add all the members who should be involved in the meeting. Mark **Is Mandatory** for required members.
   - **Publish on Website**: Enable this to allow users to schedule meetings from the scheduler page.
   - **Ignore All Day Events**: Enable this to ignore all-day events when searching for empty time slots.
   - **Duration for Event**: Enter the duration of the event.
   - **Minimum Buffer Time**: Enter the minimum buffer time between two events.
   - **Minimum Notice Before Event**: Number of days from today to show available dates.
   - **Meet Link**: Enter the meeting link if required.
   - **Event Availability Window**: Number of days from the start day to show available dates.
   - **Response Email Template**: Select the email template to send after scheduling.
   - **Limit Booking Frequency**: Limit how many times this event can be booked per day.
   - **Schedule Only Once**: Allow only one event to be scheduled using this Appointment Group.
   - **Availability Alerts**: Alerts members if slots are low.
     - **Send Email Alerts**: Enable this to track slot availability.
     - **Email Template**: Select the template to send in case of low availability.
     - **Minimum Threshold**: Emails will be sent if available slots are less than this value (-1 always sends alerts, default is 2).
     - **Email Address**: Along with mandatory members, alerts will be sent to this email.
   - **Link with Doctype**: Link Appointment Group with a doctype to easily send scheduling links from the document.

![image](https://github.com/user-attachments/assets/c679b394-c9f5-4cb0-bbcf-eb45de56f85b)


4. Click **Save**.

---

## 2. Scheduling an Appointment Group Meeting

1. Navigate to  any document of the doctype you selected, and you will see a button group related to Appointment (in our case we have linked Lead doctype).

![image](https://github.com/user-attachments/assets/fca1fddf-65ea-4cfd-9a5a-4af4918d9075)

2. You will see a **Schedule** button.
3. Click on **Schedule** to open a modal:

![image](https://github.com/user-attachments/assets/414738e7-e0ee-4a6b-8be1-4d1f2be83936)

   - Select the **Appointment Group** (auto-filled if only one is linked).
   - Set the **Event Title**.
   - Enter the email address of the **External Representative**.
4. You can either:
   - **Copy Scheduler Link** and send it manually.
   - **Send Email** to notify the representative from ERP.

![image](https://github.com/user-attachments/assets/273681ad-e42f-45e2-995c-6ccf363782dc)

5. The external user can use the link to select an available slot based on the group's availability, The page will look similar to the one shown below.

![image](https://github.com/user-attachments/assets/e473b0a4-94f0-46f5-83f1-f34581586352)

![image](https://github.com/user-attachments/assets/e5578293-5c77-4d82-adb3-fa7f25d8e634)

---

## 3. Re-scheduling an Appointment Group Meeting

1. Users can reschedule through the success dialog box after booking.

![image](https://github.com/user-attachments/assets/4c418a29-5aa9-445b-9921-b56a80fe6124)

2. Alternatively, members can provide a **Reschedule Link**:
   - Navigate to the linked doctype.
   - Click **Appointments** → **View**.

![image](https://github.com/user-attachments/assets/f91757d2-851b-46ce-a797-65083cae8105)

   - Select the required meeting.
   - Click **Copy Reschedule Link** and send it to the user.

![image](https://github.com/user-attachments/assets/734bca2c-0662-444a-8590-0b9dbcdf413c)


---

## 4. Setting Up Webhooks

### Usage

Webhooks allow you to execute custom code after an event is scheduled. Example use cases:
- Update a field in a doctype based on the booked appointment.

### Setup

1. Ensure you have an HTTP endpoint or a Frappe function to handle the webhook.
2. The function will receive a JSON object with:
   - `event`: The scheduled event.
   - `appointment_group`: The appointment group details.
   - `metadata`: Additional event details (e.g., subject, participants, email, linked doctype).
3. Add the webhook to the **Webhook** field under the **Appointment Group**.
   - You can enter an **HTTP endpoint** or the **Frappe function path**.
4. Click **Save**.

![image](https://github.com/user-attachments/assets/fbd339b5-5d10-49a4-bcbc-b44f95748a35)

### Important Notes

- Ensure your function or API endpoint returns a **JSON response**. If the response fails, the event will not be created.


