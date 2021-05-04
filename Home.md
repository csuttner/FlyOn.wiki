## Business Problem Statement:

The current standard for defect recording in the airline industry involves storing aircraft defects in a physical logbook. While this data is later transcribed to an electronic record, on-site review of these items by either pilots or technicians must be done manually. This cumbersome and time-intensive procedure discourages meaningful analysis. 

FlyOn is an application designed to streamline the aircraft maintenance process by replacing this current pen-and-paper method for defect recording with a mobile version. The app provides at-a-glance assessment capability and intuitive investigative ability regarding aircraft health.

## Roles:

The FlyOn application has two main roles and associated permissions:
- **Pilot:** can READ all defect records, and by default is presented with the recent defects associated with the aircraft they are flying
- **Technician:** can CREATE, READ, and UPDATE defect records, and by default is presented with defects attached to aircraft at their current station

## User Stories:

As a pilot, I want to be able to easily see all defects currently ailing or recently addressed regarding the aircraft I'm about to fly, so I can efficiently and confidently perform any actions required to keep the flight safe and on schedule.

As a pilot, I want to have an open communication hub with technicians regarding the defects they are addressing on my aircraft, so I can. engage in tagged discussions about specific aircraft ailments.

As a technician, I want to be able to intuitively search through and comprehend the array of defects assigned to be handled at the station where I work, so I can organize my approach to addressing these defects.

As a technician, I want to have an open communication hub with pilots and other technicians regarding defects to be addressed at the station where I work, so I have the opportunity to contribute my knowledge regarding defects not assigned to me, and receive help from others on my issues.

## Product Backlog:

### High Priority:
* "Defects" option navigable from home screen -> shows all defects in a list
* "Maintenance Sign Off" option available from home screen -> shows placeholder screen
* "Aircraft" option navigable from home screen -> shows all aircraft in a list
  * Each aircraft cell shows the number of open defects on the right
  * Selecting an aircraft leads to a defect list for that aircraft
* "Stations" option navigable from home screen -> shows all stations in a list
  * Selecting a station shows a list of aircraft for that station
  * These aircraft are then filterable by inbound, outbound, and RON (remain overnight)
  * Selecting an aircraft leads to a defect list for that aircraft
### Medium Priority:
* Profile tab where users can add a photo of themselves and change other settings
* Ability to assign defects to users
### Low Priority:
* Ability to link defects
* Ability to add comments to defects