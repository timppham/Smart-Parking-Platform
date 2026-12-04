Software Requirements Specification (SRS)
Project: Smart Parking Platform
Version: 0.6 
Date: 10.15.2026

1. Introduction

1.1 Purpose
This SRS outlines the requirements for the Smart Parking Platform, which enables drivers to search, reserve, pay for parking, and navigate to their chosen parking spot. The operator can manage occupancy, price, and listing of his facility.

1.2 Scope
The platform comprises a web application and mobile applications (parking spot search, booking and payment, user profile, notification, and navigation handoff to the third party), an operator's dashboard (price management, occupancy monitoring, report generation, and listing management), and admin tools for account and refund management. It does not include any hardware integration for sensors or cameras to be installed in garages, construction and/or renovation of parking places, or even internal workings of the payment and mapping service providers. Only the integration of the platform with these services falls under the scope.

2. Overall Description

Actors: Car drivers, parking operators, system administrators, the payment provider, and the mapping/navigation service.
Environment: Web application and native mobile application (iOS and Android).
Constraints: Needs to interface with a third-party payment processing tool and a map/navigation API. Needs to be compliant with the city's parking guidelines and the PCI-DSS standards for payment transactions. Delivery must fit within the semester time-frame.
Assumptions: The actors have internet connection either via WiFi or mobile data. The garages will provide an occupation feed to the platform using a sensor, camera, or manual input from the operator.

3. Functional and Nonfunctional Requirements

Functional requirements

| ID | Requirement | Use case |
|---|---|---|
| FR1 | Users can securely register and authenticate within the system. | UC-01, UC-02 |
| FR2 | Users can click a reset password link that is emailed to them in order to reset their password. | UC-03 |
| FR3 | Users can search for parking locations by address or ZIP code. | UC-04 |
| FR4 | Users can view a map that displays surrounding parking facilities together with real-time parking information. | UC-05 |
| FR5 | Users can book parking for a specified period of time. | UC-06 |
| FR6 | Users can cancel a future booking within the allowed time frame. | UC-07 |
| FR7 | Users can use an embedded payment method to pay for a parking booking. | UC-08 |
| FR8 | Users can access and print or email booking receipts. | UC-09 |
| FR9 | Users receive notification messages about booking confirmations, expiry dates and updates. | UC-10 |
| FR10 | Users are provided with step-by-step directions to a pre-booked parking facility using the mapping functionality. | UC-11 |
| FR11 | Operators can define and amend pricing rates for hourly, daily and event periods. | UC-12 |
| FR12 | Operators can see real-time information about parking occupancy. | UC-13 |
| FR13 | Operators can analyze historical data to generate parking and usage statistics for a defined period. | UC-14 |
| FR14 | Operators can add, amend and disable parking facility information, including opening times and facilities. | UC-15 |
| FR15 | Admins can issue refunds for cancelled or challenged bookings through the payment method. | UC-16 |
| FR16 | A System Administrator can disable, enable and amend user accounts. | UC-17 |
| FR17 | A Parking Operator can manually input parking occupancy information where there is no real-time data source. These counts are labeled as manual on both the operator and user dashboards. | UC-18 |

Non-functional requirements

| ID | Requirement |
|---|---|
| NFR1 | Search and login functionality must operate in less than 2 seconds. |
| NFR2 | Card information must be processed by the payment processor in accordance with PCI-DSS standards. Full card details must not be stored. |
| NFR3 | Information must be securely encrypted. Access must be restricted according to user type (driver, operator and admin). |
| NFR4 | The platform must be available for 99.5% of each month, excluding scheduled periods of maintenance. |
| NFR5 | Live availability statistics must be updated every 30 seconds. |
| NFR6 | The web application should function on current browsers. The mobile application must be compatible with iOS and Android. |

4. User Case
UC-01: Registration of User Account
Actor: Driver
Preconditions: User has a valid email address
Steps: The user clicks on "Create Account" and enters the details regarding the email address, password and basic profile information. The system validates the above information by sending out an email for validation purposes.
Postconditions: An active account is created.

UC-02: Login
Actor: Driver / Operator / Admin
Preconditions: User has a valid account
Steps: The user enters his email and password. The credentials are verified, and he gets access to his dashboard.
Postconditions: The user is verified and gets access to the homepage.

UC-03: Password Reset
Actor: Driver / Operator / Admin
Preconditions: User forgot his password
Steps: The user clicks on "Forgot Password", enters his email associated with the account, and the link for changing password is sent by the system.
Postconditions: The password gets updated, and he can log in using the password.

UC-04: Search for Parking
Actor: Driver
Preconditions: User is logged in
Steps: Entering the address to the search field leads to the query among the nearest facilities, which results in returning the list.
Postconditions: Driver gets a list of nearby parking spots.

UC-05: See Live Availability
Actor: Driver
Preconditions: Driver has found a destination
Steps: Map shows destination and available facilities with their live availability numbers. Tapping on facility displays details.
Postconditions: Live availability of each nearby facility is shown.

UC-06: Reserve Parking Spot
Actor: Driver
Preconditions: Driver is logged in and has chosen a facility
Steps: Driver chooses a date and time slot; system verifies availability of a space and reserves it after confirmation from user until payment.
Postconditions: Reservation is made.

UC-07: Cancel Parking Spot Reservation
Actor: Driver
Preconditions: Driver has an active reservation within cancellation period
Steps: Driver opens the reservation and taps "Cancel" button. System confirms cancellation and frees the space.
Postconditions: Reservation is cancelled; space is released.

UC-08: Pay for Parking Spot Reservation
Actor: Driver, Payment Provider
Preconditions: Driver has an active parking spot reservation
Steps: Driver selects payment method, whether it's saved in app before or not. Request is sent to payment provider. After confirmation of charge, reservation is confirmed.
Postconditions: Parking spot reservation is paid and confirmed.

UC-09: View Reservation History and Receipts
Actor: Driver
Preconditions: Driver has at least one past reservation
Steps: Driver opens "My Reservations." System lists past bookings. Driver taps one to view or download the receipt.
Postconditions: Driver can view or export a receipt.

UC-10: Receive Notifications and Alerts
Actor: Driver
Preconditions: Driver has notifications enabled
Steps: Triggering event occurs, confirmation, expiration warning, or cancellation. System generates a notification and sends it by push alert or email.
Postconditions: Driver is informed of the relevant event.

UC-11: Get Navigation to Garage
Actor: Driver, Mapping Service
Preconditions: Driver has a confirmed reservation
Steps: Driver taps "Navigate." Facility address is sent to the mapping service, which returns turn-by-turn directions.
Postconditions: Driver is routed to the facility.

UC-12: Manage Parking Rates
Actor: Parking Operator
Preconditions: Operator is logged in and manages a facility
Steps: Operator opens facility settings and updates hourly, daily, or event pricing. System saves the change and applies new rates going forward.
Postconditions: Updated pricing is live for new reservations.

UC-13: Monitor Real-Time Occupancy
Actor: Parking Operator
Preconditions: Facility is reporting live occupancy data
Steps: Operator opens the dashboard. Current occupied and available counts display, with the option to drill into specific zones or levels.
Postconditions: Operator has current visibility into facility occupancy.

UC-14: View Occupancy Reports and Analytics
Actor: Parking Operator
Preconditions: Facility has historical occupancy and reservation data
Steps: Operator selects a date range. System aggregates utilization data into trends and exportable reports.
Postconditions: Operator has a utilization report for the selected period.

UC-15: Manage Facility Listing
Actor: Parking Operator
Preconditions: Operator is signed in
Steps: Operator accesses "My Facility" and makes changes to hours, amenities, or capacity or deactivates the listing.
Postconditions: The listing will be updated to reflect those changes.

UC-16: Initiate Refund
Actor: System Administrator, Payment Provider
Preconditions: There is a disputed or cancelled reservation
Steps: Admin views the reservation and clicks "Issue Refund". The request is then sent to the payment provider. After the payment provider confirms, the driver gets his refund.
Postconditions: Driver is issued the refund; status of reservation is updated.

UC-17: Manage User Accounts
 Actor: System Administrator 
 Preconditions: Admin is signed in 
 Steps: Admin locates a user either through their email or name and opens their account. Admin makes changes to the account, suspending or restoring an account where necessary. System acknowledges the change and logs who made it.
 Postconditions: The account shows its new status. A suspended user cannot sign in until restored.

UC-18: Enter Occupancy Manually 
Actor: Parking Operator 
Preconditions: Operator is signed in and the live occupancy feed for the facility is down Steps: Operator opens the occupancy screen and sees a feed-down notice. Operator enters the current occupied count for the facility or a zone. System saves the count and labels it as manual. 
Postconditions: Drivers and the dashboard see the manual count until the live feed returns.