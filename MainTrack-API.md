The MainTrack API is designed to handle all interactions the mobile application and the web server for all user roles.

## Security Controls

Since this database contains potentially sensitive information about aircraft, all API calls require security credentials. API keys used by the application are provisioned on user signup.

## getDefects(for employeeId: String)
**API call:**

> GET http://api.maintrack.com/defects?emplid={emplid}

**Parameters:**

emplid – the id representing the employee currently logged in. Employees can only see or edit / delete the records they have created in the first place.

**Example of API call:**

http://api.maintrack.com/defects?emplid=1

**API response:**

```
[
	{
		"id": "000000000",			// id for the individual defect
		"sta": "SFO"				// station (airport) symbol
		"ac": "855VA",				// aircraft tail number
		"ata2": "50",				// general id of aircraft area effected
		"ata4": "5011",				// specific id of aircraft component effected
		"emplid": "0000001",			// id of employee who submitted this defect
		"defect_date": "2021-02-02",		// date this defect was submitted
		"resolved": true,			// boolean to indicate defect resolved or not
		"description": "intake valve…"		// user description of defect
	},
	{
		"id": "000000001",
		"sta": "SJA",
		"ac": "432VA",
		"ata2": "20", 
		"ata4": "2034",
		"emplid": "0000002",
		"defect_date": "2021-02-02",
		"resolved": false,
		"description": "lavatory 4 soap dispenser broken"
	}
]
```


## post(_ defect: Defect)

**API call:**

POST http://api.maintrack.com/defects

**Parameters:**

Since we are creating a new record, the post method has no parameters.

**Examples of API calls:**

api.example.com/path/to/resource

**Request body:**

```
{
	"sta": "LAX",
	"ac": "432VA",
	"ata2": "10", 
	"ata4": "1012",
	"emplid": "0000003",
	"defect_date": "2021-02-18",
	"resolved": false,
	"description": "altitude gauge broken"
}
```

**API response:** (note the defect id added to response)

```
{
	"id": "000000002",
	"sta": "LAX",
	"ac": "432VA",
	"ata2": "10", 
	"ata4": "1012",
	"emplid": "0000003",
	"defect_date": "2021-02-18",
	"resolved": false,
	"description": "altitude gauge broken"
}
```

## put(_ defect: Defect)

**API call:**

PUT http://api.maintrack.com/defects?id={id}

**Parameters:**

id - ID for specific defect record to be updated

**Examples of API calls:**

api.example.com/path/to/resource?id= 000000000

**Request body:**

```
{
	"id": "000000002",
	"sta": "LAX",
	"ac": "432VA",
	"ata2": "10", 
	"ata4": "1012",
	"emplid": "0000003",
	"defect_date": "2021-02-18",
	"resolved": false,
	"description": "altitude and airspeed gauges broken"
}
```

**API response:**

```
{
	"id": "000000002",
	"sta": "LAX",
	"ac": "432VA",
	"ata2": "10", 
	"ata4": "1012",
	"emplid": "0000003",
	"defect_date": "2021-02-18",
	"resolved": false,
	"description": "altitude and airspeed gauges broken"
}
```
## delete(_ defect: Defect)

**API call:**

DELETE http://api.maintrack.com/defects?id={id}

**Parameters:**

id - ID for specific defect record to be deleted

**Examples of API calls:**

api.example.com/path/to/resource?id= 000000000

**API response:**

```
{
	"id": "000000002",
	"sta": "LAX",
	"ac": "432VA",
	"ata2": "10", 
	"ata4": "1012",
	"emplid": "0000003",
	"defect_date": "2021-02-18",
	"resolved": true,
	"description": "altitude and airspeed gauges broken"
}
```