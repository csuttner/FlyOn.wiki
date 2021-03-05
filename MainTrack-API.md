The MainTrack API is designed to handle all interactions the mobile application and the web server for all user roles.

## Security Controls

Since the application stores potentially sensitive information about aircraft, all API calls require security credentials. API keys used by the application are provisioned on user signup.

## Technician Role Methods

### getDefects(for employeeId: String)

**Parameters:**

emplid – the id representing the employee currently logged in

**API call:**

GET http://api.maintrack.com/defects?emplid={emplid}

**Example of API call:**

http://api.maintrack.com/defects?emplid=0000001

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
	...
]
```


### post(_ defect: Defect)

**API call:**

POST http://api.maintrack.com/defects

**Examples of API calls:**

http://api.maintrack.com/defects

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

**API response:** (note response informs defect id added)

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

### update(_ defect: Defect)

**Parameters:**

id - id for specific defect record to be updated

**API call:**

PUT http://api.maintrack.com/defects?id={id}

**Examples of API calls:**

http://api.maintrack.com/defects?id=000000002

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

## Analyst Role Methods

### getAllDefects()

**API call:**

GET http://api.maintrack.com/defects

**Example of API call:**

http://api.maintrack.com/defects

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

### resolve(_ defect: Defect)

**Parameters:**

id - id for specific defect record to be updated

**API call:**

PUT http://api.maintrack.com/defects?id={id}

**Examples of API calls:**

http://api.maintrack.com/defects?id=000000002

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
	"resolved": true,
	"description": "altitude and airspeed gauges broken"
}
```

### delete(_ defect: Defect)

**Parameters:**

id - id for specific defect record to be deleted

**API call:**

DELETE http://api.maintrack.com/defects?id={id}

**Examples of API calls:**

http://api.maintrack.com/defects?id=000000002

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