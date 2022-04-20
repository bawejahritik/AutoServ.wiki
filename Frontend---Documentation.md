# User Stories

1.	As a user, I want to look back at my service purchase history and also have the functionality to rebook or buy again.
2.	As a user, I want to get email notifications for my service updates
3.	As a user, I want an online payment method with multiple payment options
4.	As a user, I want to track my service progress and status.
5.	As a user, I want a car pickup and drop facility
6.	As a user, I should be able to cancel a scheduled service appointment
7.	As a user, I should be able to reschedule an appointment
8.	As a user, I want to schedule a service(Appointment Booking)

### UI Design
Link to Jamboard: https://jamboard.google.com/d/16C0-aCpWdahX1h78SHSJIZL9Dw5H1KbxJU_rImTVPSg/edit?usp=sharing

## Components

### Navigation Bar
<p><em>Angular material toolbar that acts as header and contains logo and material buttons - Home, Services, Schedule, Track, Contact Us, Login with routing to corresponding components</em><p>
<p><em><img src="https://user-images.githubusercontent.com/42437530/152621862-f2a88983-adf6-42cf-b772-f374b5ecc9b3.png" alt="Navbar"></em><p>

### Home Component
<p><em>Home button on navbar routes to Home component. Consists of LeftDisplay and Gallery components and acts as default route</em><p>
<p><em><img src="https://user-images.githubusercontent.com/42437530/152622955-ba67de4d-fddf-47e7-a1cd-90f45ef5c119.png" alt="HomePage"></em><p>

### LeftDisplay Component
<p><em>Displays heading, headline and two buttons - Schedule (Routes to Schedule component) and Track (Routes to Track component)</em><p>
<p><em><img src="https://user-images.githubusercontent.com/42437530/152623089-8efeaad3-de0a-4214-aef8-226ef064a2e0.png" alt="LeftDisplay" style="width:600px;height:450px;"></em><p>

### Gallery Component
<p><em>Gallery display carousel with timer based automatic slider</em><p>
<p><img src="https://user-images.githubusercontent.com/42437530/152623476-c86bb886-9f87-4365-a683-06e043cc9fc4.png" alt="gallery" style="width:600px;height:450px;"></p>

### Schedule Component
<p><em>Angular material form that takes input from user for fields - first name, last name, phone number, email, car registration number, service type and service date. Contains submit (to be configured in further sprints) and clear button.</em> 
<p><img src="https://user-images.githubusercontent.com/42437530/152623775-4c76d481-a31d-4c6d-a136-1501a268b763.png" alt="appointment-form"></p>

### Service Tracking
<p><em>Tracking page shows service details and Progress bar created to track status of service.</em><p>
<p><em><img src="https://user-images.githubusercontent.com/42437530/163660685-f22aef28-a24d-43ac-8e0b-0761aa3249d7.png"></em></p>

### Successful Appointment Response
<p><em>User gets response for successful appointment booking. User also receives 'Tracking ID' for scheduled appointment.</em></p>
<p><img src="https://user-images.githubusercontent.com/42437530/163661051-7a359a5e-9e79-48a9-8d89-ad814a6b0237.png"></p>

### Service Component
<p><em>Service component shows details of services offered. Book Now button navigates to Schedule component allowing user to book prefered service after learning about what all is offered in that service.</em></p>
<p><em><img src="https://user-images.githubusercontent.com/42437530/163660772-c2b66238-9c08-4e81-a265-e03654f7c2a3.png"></em></p>

### Reschedule and Cancel Buttons
<p><em>Reschedule and Cancel Buttons on Service Tracking component route to respective components for rescheduling and canceling scheduled service.</em></p>
<p><em><img src="https://user-images.githubusercontent.com/42437530/163660985-21c410ff-1f91-4286-a9bc-7de2a6aff306.png"></em></p>
