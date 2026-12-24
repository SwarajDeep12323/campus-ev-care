# Campus EV Care: Requirements (prototype, simulated data)

## Problem
The campus has only three EVs and limited charging, and their location cannot be seen. Students who fall ill late at night lack an easy way to get an ambulance or medicines.

## Users
Student/staff, driver, health centre, admin.

## Must have
- Live EV map, shared only while the driver is on duty
- Ride requests with estimated arrival time
- Charging schedule for the three EVs
- Ambulance booking (now or later), dispatched by a person
- Night medicine or callback request, approved by health centre staff
- Always-visible "Call 108" button and a fallback phone number

## AI parts
- ML: arrival time and trip energy
- DL (LSTM): ride demand
- RL: charging schedule, compared with simple rules

## Privacy and safety
Location and health details are visible only to people who need them. Not for real emergency use without college and health centre approval.
