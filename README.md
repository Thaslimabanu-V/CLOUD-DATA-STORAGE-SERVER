# CLOUD-DATA-STORAGE-SERVER

### NAME: THASLIMA BANU V
### REG NO: 26018475

## Aim

To create and configure an Amazon Relational Database Service (Amazon RDS) instance as a cloud data storage server, configure the required security settings, connect it to a web application, and perform database operations using the application.

## Algorithm / Steps

1. Create a Security Group for the RDS database.
2. Add an inbound rule to allow MySQL (Port 3306) access from the Web Security Group.
3. Create a DB Subnet Group using two Availability Zones.
4. Launch an Amazon RDS MySQL database instance.
5. Configure the database with the required identifier, username, password, storage, and instance class.
6. Associate the database with the created Security Group and Subnet Group.
7. Wait until the database status becomes **Available**.
8. Copy the RDS endpoint.
9. Open the web application using the provided Web Server IP address.
10. Enter the RDS endpoint, database name, username, and password.
11. Connect the application to the database.
12. Verify the connection by adding, editing, and deleting records in the Address Book application.


## Program

### Security Group Configuration

* Security Group Name: **DB Security Group**
* Inbound Rule: **MySQL/Aurora (3306)**
* Source: **Web Security Group**

### DB Subnet Group

* Name: **DB-Subnet-Group**
* VPC: **Lab VPC**

### Amazon RDS Configuration

* Engine: **MySQL**
* Template: **Dev/Test**
* Availability: **Multi-AZ**
* DB Instance Identifier: **lab-db**
* Username: **main**
* Password: **lab-password**
* Instance Class: **db.t3.micro**
* Storage: **20 GB (General Purpose SSD)**

### Connect the Application

```text
Endpoint : <RDS Endpoint>
Database : lab
Username : main
Password : lab-password
```

After submitting the above details, perform Add, Edit, and Delete operations on the Address Book application.

## Output
<img width="1920" height="1080" alt="Screenshot (465)" src="https://github.com/user-attachments/assets/5222a9ad-8bc4-45d9-843e-576a98d14938" />
<img width="1920" height="1080" alt="Screenshot (466)" src="https://github.com/user-attachments/assets/a7513d3b-543b-4ed7-8d52-f71f8badd079" />
<img width="1920" height="1080" alt="Screenshot (468)" src="https://github.com/user-attachments/assets/6204c145-be78-4233-b1d8-4bd3bfaea27a" />
<img width="1920" height="1080" alt="Screenshot (469)" src="https://github.com/user-attachments/assets/033ea387-6e6e-46d5-bf67-ebe4beb57c52" />
<img width="1920" height="1080" alt="Screenshot (474)" src="https://github.com/user-attachments/assets/ead58aaf-3d30-40a3-8178-13a55515c5ea" />
<img width="1920" height="1080" alt="Screenshot (476)" src="https://github.com/user-attachments/assets/ec891bdb-ddae-4b3e-9e8c-877cd9c51e28" />
<img width="1917" height="1078" alt="Screenshot 2026-11-14 221959" src="https://github.com/user-attachments/assets/1ce99f68-47a3-4ab6-9d92-00a776de6c7d" />
<img width="1917" height="1078" alt="Screenshot 2026-11-14 222101" src="https://github.com/user-attachments/assets/c928e5b6-2cc7-4ac5-9bab-bce2edff83a0" />


## Result

Thus, an Amazon RDS database instance was successfully created and configured as a cloud data storage server. The database was securely connected to a web application, and data operations such as inserting, updating, and deleting records were successfully performed through the application.

