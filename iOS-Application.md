Both Analyst and Technician roles utilize variants of the following views:
- A login view to either log in or sign up to the app
- A defect table view to review defects en-masse
- A detail view to perform role-specific operations on an individual record

## Screenflow

<img src="https://github.com/csuttner/maintrack/blob/main/Documentation/screenflow.PNG">

## Screens

### Signup Routine
The following routine represents what a new user would see as they open the app, go to sign up, and do not provide all required information.
<table>
  <tr>
    <th>Login</th>
    <th>Signup (empty)</th>
    <th>Signup (filled out)</th>
    <th>Signup (validated)</th>
  </tr>
  <tr>
    <td><img src="https://github.com/csuttner/maintrack/blob/main/Documentation/ui_login.PNG" width="250"></td>
    <td><img src="https://github.com/csuttner/maintrack/blob/main/Documentation/ui_signup_1.PNG" width="250"></td>
    <td><img src="https://github.com/csuttner/maintrack/blob/main/Documentation/ui_signup_2.PNG" width="250"></td>
    <td><img src="https://github.com/csuttner/maintrack/blob/main/Documentation/ui_signup_fail.PNG" width="250"></td>
  </tr>
</table>

### Browse Defects Routine
The defects table is the main home screen for the app once users are logged in. They are then able to tap on a specific defect to view all information about it and edit fields that are not auto-generated.
<table>
  <tr>
    <th>Defects Table (home)</th>
    <th>Defect Detail</th>
  </tr>
  <tr>
    <td><img src="https://github.com/csuttner/maintrack/blob/main/Documentation/ui_defects_all.PNG" width="250"></td>
    <td><img src="https://github.com/csuttner/maintrack/blob/main/Documentation/ui_defect_detail.PNG" width="250"></td>
  </tr>
</table>

### Create New Defect Routine
Users can create new defects by tapping the "New Defect" button on the main table of defects. The subsequent screen allows them to fill out details of the defect that are not auto-generated, and tap the submit button to create a new defect. On creation of a new defect, the user is notified of the ID generated via alert, and returned to the main defects table upon dismissal.
<table>
  <tr>
    <th>New Defect (empty)</th>
    <th>New Defect (filled)</th>
    <th>Defect Created</th>
  </tr>
  <tr>
    <td><img src="https://github.com/csuttner/maintrack/blob/main/Documentation/ui_defect_new_empty.PNG" width="250"></td>
    <td><img src="https://github.com/csuttner/maintrack/blob/main/Documentation/ui_defect_new_filled.PNG" width="250"></td>
    <td><img src="https://github.com/csuttner/maintrack/blob/main/Documentation/ui_defect_new_submit.PNG" width="250"></td>
  </tr>
</table>

### Edit Existing Defect Routine
From the defect detail view, users have the option to edit an existing defect by tapping the "Edit Defect" button. They are then able to edit fields of the defect that are not auto-generated and confirm their changes by tapping "submit". Upon completion of this process the user is redirected to the detail page for that defect, where they can see their changes. 
<table>
  <tr>
    <th>Edit Defect</th>
    <th>Defect Edited</th>
  </tr>
  <tr>
    <td><img src="https://github.com/csuttner/maintrack/blob/main/Documentation/ui_defect_edit.PNG" width="250"></td>
    <td><img src="https://github.com/csuttner/maintrack/blob/main/Documentation/ui_defect_edit_submit.PNG" width="250"></td>
  </tr>
</table>

## Summary
The UX of this application adheres to best practices by reducing the number of clicks required to access information, ie having a flat organizational structure. Since the users of this application will likely be traversing all levels of the information hierarchy multiple times per day, this simplicity is essential. Throughout the app, colors are used in association with distinct meanings - green is used for operations that in general create new records, and blue is used for operations that read or edit existing records. Additionally, Apple's Human Interface Guidelines are considered and implemented where possible. Inspiration is taken from Apple's native apps for design cues.