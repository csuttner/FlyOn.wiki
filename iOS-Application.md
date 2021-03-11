The MainTrack iOS application has two main roles and associated permissions:
- **Technician:** can CREATE, READ, and UPDATE defect records associated with their Employee ID
- **Analyst:** can READ, DELETE, and RESOLVE (UPDATE) all defect records

Both roles incorporate the same main three views:
- A login view to either log in or sign up to the app
- A defect table view to review defects en-masse
- A detail view to perform role-specific operations on an individual record

## Screenflow

<img src="https://github.com/csuttner/maintrack/blob/main/Documentation/screenflow.PNG">

## Screens

### Signup Routine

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