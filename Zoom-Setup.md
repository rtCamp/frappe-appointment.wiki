# Setting up Zoom

### Steps:
1. Go to https://marketplace.zoom.us/, and Sign In with your Workspace Admin Account.
2. From the Top-Right, click on Develop, And create a `Server to Server OAuth App`  <!--<img width="192" alt="image" src="https://github.com/user-attachments/assets/070e295d-c742-4145-9c4c-9b7a34f3bfac" />--><!-- <img width="638" alt="image" src="https://github.com/user-attachments/assets/29715f47-50fc-4e46-bba1-ecf4a32b86b0" /> -->
3. Name your App Something. For Example: `Frappe Connect` and create.
4. Copy the App Credentials (Account ID, Client ID and Client Secret) for later use.
5. Click on Continue, and fill out Basic Information and Developer Contact Information.
6. Click on Continue, We don't need Secret Token, Refresh Token or General Features as of now, so skip this section and click on Continue.
7. Add the following scopes:
    - `meeting:update:meeting:admin`
    - `meeting:delete:meeting:admin`
    - `meeting:write:meeting:admin`
    - `meeting:update:meeting:master`
    - `meeting:write:meeting:master`
    - `meeting:delete:meeting:master`
8. Now save it.
9. Open your Frappe App, Navigate to `Appointment Settings` DocType, and Enable Zoom. In the Respective fields add your Zoom Credentials copied in Step 4. 
10. You're good to go. Ensure that your Zoom Email is set correctly in `Google Account` DocType, and you've a zoom licence that allows you to create and host meetings.
