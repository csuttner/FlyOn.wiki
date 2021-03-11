## NoSQL Database
<img src="https://github.com/csuttner/maintrack/blob/main/Documentation/nosql_model.png">

## Tables
<table>
  <tr>
    <td colspan="4"><h3>Employee</h3></td>
  <tr>
  <tr>
    <th>Attribute</th>
    <th>Data Type</th>
    <th>Description</th>
    <th>Example</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>unique identifier representing this employee</td>
    <td>19827322</td>
  </tr>
  <tr>
    <td>email</td>
    <td>string</td>
    <td>this employee's email address</td>
    <td>"jdoe@airline.com"</td>
  </tr>
  <tr>
    <td>password</td>
    <td>string</td>
    <td>8+ long, numbers, capital and lowercase letters</td>
    <td>"Ei31HSsjd"</td>
  </tr>
  <tr>
    <td>first_name</td>
    <td>string</td>
    <td>this employee's first name</td>
    <td>"John"</td>
  </tr>
  <tr>
    <td>last_name</td>
    <td>string</td>
    <td>this employee's last name</td>
    <td>"Doe"</td>
  </tr>
  <tr>
    <td colspan="4"><h3>Permission</h3></td>
  <tr>
  <tr>
    <th>Attribute</th>
    <th>Data Type</th>
    <th>Description</th>
    <th>Example</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>unique identifier representing this permission</td>
    <td>1</td>
  </tr>
  <tr>
    <td>description</td>
    <td>string</td>
    <td>human-readable description of this permission</td>
    <td>"Analyst"</td>
  </tr>
  <tr>
    <td colspan="4"><h3>Defect</h3></td>
  <tr>
  <tr>
    <th>Attribute</th>
    <th>Data Type</th>
    <th>Description</th>
    <th>Example</th>
  </tr>
  <tr>
    <td>id</td>
    <td>string</td>
    <td>unique identifier representing specific defect</td>
    <td>"0F4688F7"</td>
  </tr>
  <tr>
    <td>resolved</td>
    <td>boolean</td>
    <td>indicates whether this defect is or is not resolved</td>
    <td>False</td>
  </tr>
  <tr>
    <td>defect_date</td>
    <td>date</td>
    <td>the date this defect was posted</td>
    <td>"2021-03-22"</td>
  </tr>
  <tr>
    <td>resolved_date</td>
    <td>date</td>
    <td>the date this defect was resolved - null otherwise</td>
    <td>"2021-04-30"</td>
  </tr>
  <tr>
    <td>defect_description</td>
    <td>string</td>
    <td>long description of this defect written by a technician</td>
    <td>"The soap dispenser in lavatory 4 is completely broken and needs replacing"</td>
  </tr>
  <tr>
    <td>resolution_description</td>
    <td>string</td>
    <td>long description of the resolution to this defect</td>
    <td>"The old soap dispenser was removed and a new one was installed"</td>
  </tr>
  <tr>
    <td colspan="4"><h3>Ata Chapter</h3></td>
  <tr>
  <tr>
    <th>Attribute</th>
    <th>Data Type</th>
    <th>Description</th>
    <th>Example</th>
  </tr>
  <tr>
    <td>ata2</td>
    <td>integer</td>
    <td>ATA sanctioned identifier representing this general aircraft area class</td>
    <td>21</td>
  </tr>
  <tr>
    <td>description</td>
    <td>string</td>
    <td>brief description of this general aircraft area class</td>
    <td>"AIR CONDITIONING"</td>
  </tr>
  <tr>
    <td colspan="4"><h3>Ata Subchapter</h3></td>
  <tr>
  <tr>
    <th>Attribute</th>
    <th>Data Type</th>
    <th>Description</th>
    <th>Example</th>
  </tr>
  <tr>
    <td>ata4</td>
    <td>integer</td>
    <td>ATA sanctioned identifier representing this specific aircraft component class</td>
    <td>2120</td>
  </tr>
  <tr>
    <td>description</td>
    <td>string</td>
    <td>brief description of this specific aircraft component class</td>
    <td>AIR CONDITIONING - DISTRIBUTION</td>
  </tr>
  <tr>
    <td colspan="4"><h3>Station<h3></td>
  <tr>
  <tr>
    <th>Attribute</th>
    <th>Data Type</th>
    <th>Description</th>
    <th>Example</th>
  </tr>
  <tr>
    <td>sta</td>
    <td>string</td>
    <td>the three-letter symbol associated with this airport</td>
    <td>"SFO"</td>
  </tr>
  <tr>
    <td>description</td>
    <td>string</td>
    <td>a long-form description of this airport</td>
    <td>"San Francisco International Airport"</td>
  </tr>
  <tr>
    <td colspan="4"><h3>Aircraft</h3></td>
  <tr>
  <tr>
    <th>Attribute</th>
    <th>Data Type</th>
    <th>Description</th>
    <th>Example</th>
  </tr>
  <tr>
    <td>ac</td>
    <td>string</td>
    <td>the unique tail number for this aircraft</td>
    <td>"855VA"</td>
  </tr>
</table>
