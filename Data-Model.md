## NoSQL Database
<img src="https://github.com/csuttner/maintrack/blob/main/Documentation/nosql_model.png">

## Tables
<table>
  <tr>
    <td colspan="3"><h3>Employee</h3></td>
  <tr>
  <tr>
    <th>Attribute</th>
    <th>Data Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>unique identifier representing this employee</td>
  </tr>
  <tr>
    <td>email</td>
    <td>string</td>
    <td>this employee's email address</td>
  </tr>
  <tr>
    <td>password</td>
    <td>string</td>
    <td>the password associated with this employee's account</td>
  </tr>
  <tr>
    <td>first_name</td>
    <td>string</td>
    <td>this employee's first name</td>
  </tr>
  <tr>
    <td>last_name</td>
    <td>string</td>
    <td>this employee's last name</td>
  </tr>
  <tr>
    <td colspan="3"><h3>Permission</h3></td>
  <tr>
  <tr>
    <th>Attribute</th>
    <th>Data Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>unique identifier representing this permission</td>
  </tr>
  <tr>
    <td>description</td>
    <td>string</td>
    <td>human-readable description of this permission</td>
  </tr>
  <tr>
    <td colspan="3"><h3>Defect</h3></td>
  <tr>
  <tr>
    <th>Attribute</th>
    <th>Data Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>unique identifier representing specific defect</td>
  </tr>
  <tr>
    <td>resolved</td>
    <td>boolean</td>
    <td>indicates whether this defect is or is not resolved</td>
  </tr>
  <tr>
    <td>defect_date</td>
    <td>date</td>
    <td>the date this defect was posted</td>
  </tr>
  <tr>
    <td>resolved_date</td>
    <td>date</td>
    <td>the date this defect was resolved - null otherwise</td>
  </tr>
  <tr>
    <td>defect_description</td>
    <td>string</td>
    <td>long description of this defect written by a technician</td>
  </tr>
  <tr>
    <td>resolution_description</td>
    <td>string</td>
    <td>long description of the resolution to this defect</td>
  </tr>
  <tr>
    <td colspan="3"><h3>Ata Chapter</h3></td>
  <tr>
  <tr>
    <th>Attribute</th>
    <th>Data Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>ata2</td>
    <td>integer</td>
    <td>ATA sanctioned identifier representing this general aircraft area class</td>
  </tr>
  <tr>
    <td>description</td>
    <td>string</td>
    <td>brief description of this general aircraft area class</td>
  </tr>
  <tr>
    <td colspan="3"><h3>Ata Subchapter</h3></td>
  <tr>
  <tr>
    <th>Attribute</th>
    <th>Data Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>ata4</td>
    <td>integer</td>
    <td>ATA sanctioned identifier representing this specific aircraft component class</td>
  </tr>
  <tr>
    <td>description</td>
    <td>string</td>
    <td>brief description of this specific aircraft component class</td>
  </tr>
  <tr>
    <td colspan="3"><h3>Station<h3></td>
  <tr>
  <tr>
    <th>Attribute</th>
    <th>Data Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>sta</td>
    <td>string</td>
    <td>the three-letter symbol associated with this airport</td>
  </tr>
  <tr>
    <td>description</td>
    <td>string</td>
    <td>a long-form description of this airport</td>
  </tr>
  <tr>
    <td colspan="3"><h3>Aircraft</h3></td>
  <tr>
  <tr>
    <th>Attribute</th>
    <th>Data Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>ac</td>
    <td>string</td>
    <td>the unique tail number for this aircraft</td>
  </tr>
</table>
