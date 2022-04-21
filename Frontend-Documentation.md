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

# Components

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

### Successful Appointment Response
<p><em>User gets response for successful appointment booking. User also receives 'Tracking ID' for scheduled appointment.</em></p>
<p><img src="https://user-images.githubusercontent.com/42437530/163661051-7a359a5e-9e79-48a9-8d89-ad814a6b0237.png"></p>

### Service Tracking
<p><em>Tracking page shows service details and Progress bar created to track status of service.</em><p>
<p><em><img src="https://user-images.githubusercontent.com/42437530/163660685-f22aef28-a24d-43ac-8e0b-0761aa3249d7.png"></em></p>
<p><em>User can enter Tracking ID to see service details and status of service. Entered Tracking ID gets details for that service entry from server and displays.</em><p>
<p><img src="https://user-images.githubusercontent.com/42437530/163661240-1a68b834-08f2-4453-bc9d-87905f6a8b55.png"></p>
<p><img src="https://user-images.githubusercontent.com/42437530/163661294-0cd54f0e-5cb3-4bce-b5cd-22e1a48d0a2d.png"></p>

### Service Component
<p><em>Service component shows details of services offered. Book Now button navigates to Schedule component allowing user to book prefered service after learning about what all is offered in that service.</em></p>
<p><em><img src="https://user-images.githubusercontent.com/42437530/163660772-c2b66238-9c08-4e81-a265-e03654f7c2a3.png"></em></p>

### Vehicle Pickup and Drop 
<p><em>User can request vehicle pickup and drop in Service Tracking component by paying a fee. Payment gateway used is Stripe. Choosing to pay for the service opens a Stripe dialog allowing to make payment.</em></p>
<p><img src="https://user-images.githubusercontent.com/42437530/163661373-3e34da4e-a4ab-43b7-883c-45e5e351a4b9.png"></p>
<p><img src="https://user-images.githubusercontent.com/42437530/163661437-0d384b42-d706-4bee-a97d-2e1757b5d89b.png"></p>

### Reschedule Service Functionality
<p><em>User can enter Tracking ID to reschedule service appointment to new prefered date. New date for service appointment is also updated in server.</em><p>
<p><img src="https://user-images.githubusercontent.com/42437530/164335333-04c04ff3-27ce-49c4-9dde-d4bc972dee70.png"></p>
<p><img src="https://user-images.githubusercontent.com/42437530/164335693-35574b65-347d-4acf-986c-32f9d649a745.png"></p>

### Cancel Service Functionality
<p><em>User can enter Tracking ID to cancel a scheduled service appointment. Cancelation date and time for service appointment is also updated in server.</em></p>
<p><img src="https://user-images.githubusercontent.com/42437530/164335560-54c0cc82-dabe-454b-bc17-9ada2520931c.png"></p>
<p><img src="https://user-images.githubusercontent.com/42437530/164335622-d20dee7d-91ab-47b7-a33a-2b1352e387cc.png"></p>

### Login Component
<p><em>User can login using Username and Password, landing on UserPage component where user can schedule and track services. User can also jump to SignUp component to sign up if new user.</em><p>
<p><img src="https://user-images.githubusercontent.com/42437530/164335922-c33de26c-3a9d-472f-a99d-11f899981cba.png"></p>
<p><em>UserPage Component (Login Landing Page):</em></p>
<p><img src="https://user-images.githubusercontent.com/42437530/164335982-042511cf-a173-4624-af90-ebec82607d36.png"></p>

### SignUp Component
<p><em>New users can sign up into system by providing user details and setting Username and Password, allowing user login.</em></p>
<p><img src="https://user-images.githubusercontent.com/42437530/164336299-50dd3bc1-4cdb-4d23-b3a6-12a260d17b0f.png"></p>

### Service Tracking Functionality
<p><em>User can enter Tracking ID to see service details and status of service. Entered Tracking ID gets details for that service entry from server and displays.</em><p>
<p><img src="https://user-images.githubusercontent.com/42437530/163661240-1a68b834-08f2-4453-bc9d-87905f6a8b55.png"></p>
<p><img src="https://user-images.githubusercontent.com/42437530/163661294-0cd54f0e-5cb3-4bce-b5cd-22e1a48d0a2d.png"></p>

### Vehicle Pickup and Drop 
<p><em>User can request vehicle pickup and drop in Service Tracking component by paying a fee. Payment gateway used is Stripe. Choosing to pay for the service opens a Stripe dialog allowing to make payment.</em></p>
<p><img src="https://user-images.githubusercontent.com/42437530/163661373-3e34da4e-a4ab-43b7-883c-45e5e351a4b9.png"></p>
<p><img src="https://user-images.githubusercontent.com/42437530/163661437-0d384b42-d706-4bee-a97d-2e1757b5d89b.png"></p>

### Reschedule Service Functionality
<p><em>User can enter Tracking ID to reschedule service appointment to new prefered date. New date for service appointment is also updated in server.</em><p>
<p><img src="https://user-images.githubusercontent.com/42437530/164335333-04c04ff3-27ce-49c4-9dde-d4bc972dee70.png"></p>
<p><img src="https://user-images.githubusercontent.com/42437530/164335693-35574b65-347d-4acf-986c-32f9d649a745.png"></p>

### Cancel Service Functionality
<p><em>User can enter Tracking ID to cancel a scheduled service appointment. Cancelation date and time for service appointment is also updated in server.</em></p>
<p><img src="https://user-images.githubusercontent.com/42437530/164335560-54c0cc82-dabe-454b-bc17-9ada2520931c.png"></p>
<p><img src="https://user-images.githubusercontent.com/42437530/164335622-d20dee7d-91ab-47b7-a33a-2b1352e387cc.png"></p>

### Login Component
<p><em>User can login using Username and Password, landing on UserPage component where user can schedule and track services. User can also jump to SignUp component to sign up if new user.</em><p>
<p><img src="https://user-images.githubusercontent.com/42437530/164335922-c33de26c-3a9d-472f-a99d-11f899981cba.png"></p>
<p><em>UserPage Component (Login Landing Page):</em></p>
<p><img src="https://user-images.githubusercontent.com/42437530/164335982-042511cf-a173-4624-af90-ebec82607d36.png"></p>

### SignUp Component
<p><em>New users can sign up into system by providing user details and setting Username and Password, allowing user login.</em></p>
<p><img src="https://user-images.githubusercontent.com/42437530/164336299-50dd3bc1-4cdb-4d23-b3a6-12a260d17b0f.png"></p>

