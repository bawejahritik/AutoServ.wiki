
# API 1: Inserting a new client in the clientdetails Table
## POST Request

This API takes in the signup details of the users, stores them in the database, and returns back a tracking ID Unique for every user.

## URL: http://localhost:8080/stars

### Sample request Body:
![WhatsApp Image 2022-03-04 at 9 36 04 PM](https://user-images.githubusercontent.com/42436978/156865317-13bd07aa-3e82-46d8-874a-cca2e7ddafbd.jpeg)
### Sample Response Body:
![WhatsApp Image 2022-03-04 at 9 36 32 PM](https://user-images.githubusercontent.com/42436978/156865341-f2218f3e-d866-410b-a020-af3ea3a1da64.jpeg)

# API 2: Fetching an existing client in the clientdetails table 
## GET Request

This API takes in the tracking ID of a user and returns back the user details.

## URL: http://localhost:8080/getClient?trackingID=654052185

### Sample Query Params:
![image](https://user-images.githubusercontent.com/53797247/163731186-d5a21287-6520-441e-8f99-9d19bca71be0.png)

### Sample Response Body:
![image](https://user-images.githubusercontent.com/53797247/163731232-7df550e5-b2d8-4666-85a3-4a895a837813.png)

# API 3: Cancelling a scheduled appointment
## DELETE Request

This API takes in the tracking ID of a user and deletes the appointment.

## URL: http://localhost:8080/deleteClient?trackingID=4567446831

### Sample Query Params:
![image](https://user-images.githubusercontent.com/53797247/163731350-01e92f0d-c78a-4c95-b29b-833966e108bf.png)

### Sample Response Body:
![image](https://user-images.githubusercontent.com/53797247/163731379-4daf8f36-ba9c-4876-b07a-0734a6d6e11f.png)

# API 4: Updating a scheduled appointment
## PUT Request

This API takes in the tracking ID and a new appointment date and updates in clientdetails table

## URL: http://localhost:8080/updateClient?trackingID=4567446831&appointmentDate=11thNovemeber

### Sample Request Body:
![image](https://user-images.githubusercontent.com/53797247/163731528-e6c8790a-8801-4ff7-89a7-968d66bffea2.png)

### Sample Response Body:
![image](https://user-images.githubusercontent.com/53797247/163731614-428e50e8-06e5-49f4-888c-2edf9ac0b749.png)

# API 5: Registering a new user
## POST Request

This API takes in the user details of a new user and stores the user details in userdetails table

## URL: http://localhost:8080/registerUser

### Sample Request Body:
![image](https://user-images.githubusercontent.com/53797247/164340928-bbd0b91e-1a65-48c7-bb17-54ae0fb07d66.png)

### Sample Response Body: 
![image](https://user-images.githubusercontent.com/53797247/164341010-3960f8bb-bfb5-4bf3-98b4-b93778cef677.png)

# API 6: Checking a user
## GET Request

This API takes the firstname and the password of the user and checks it.

## URL: http://localhost:8080/checkUser?firstname=firstname&password=temp

### Sample Query Params:
![image](https://user-images.githubusercontent.com/53797247/164341204-155d7a30-d636-40a2-bcad-5a266de20dbc.png)

### Sample Response Body:
![image](https://user-images.githubusercontent.com/53797247/164341253-d4cb41e9-0e37-4cd0-8207-46ae73902b00.png)











