# RDS-Project
# Task 1: Create a MySQL Database with Amazon RDS
- Navigate to RDS in the AWS Management Console and choose Create Database (Standard create).
- Under Engine options, select MySQL 8.0.32 and choose the Dev/Test template.
- In Availability and durability, pick Single DB instance (no Multi-AZ).
- Configure Settings:
- DB instance identifier: inventory-db
- Master username: admin
- Master password: sim-password!
- Under Instance configuration, keep the default db.t3.micro class.
- In Storage, choose General Purpose SSD (gp2), allocate 20 GiB, and disable autoscaling.
- For Connectivity:
- Network type: IPv4
- VPC: Lab VPC
- Subnet group: rds-lab-db-subnet-group
- Public access: No
- Security group: DB-SG (remove default)
- Leave Password authentication and basic monitoring enabled; disable Enhanced Monitoring.
- Under Additional configuration, set Initial database name to inventory and disable encryption.
- Click Create database, then refresh until the Status reads Available.

# Task 2: Configure the Web Application to Connect
- Open the EC2 console, go to Instances, select App Server, and copy its Public IPv4 address.
- In a browser, navigate to the app server IP and click Settings.
- Switch to the RDS console, select inventory-db, and copy its endpoint.
- Back in the application Settings, paste the endpoint, enter:
- Database: inventory
- Username: admin
- Password: sim-password!
- Click Save to store credentials in Secrets Manager and establish the connection.
- Verify by adding a new record (e.g., Store: Atlanta, Item: Amazon Alexa, Quantity: 7) and editing an existing record.

# Task 3: Monitor the Database Instance
- In the RDS console, select inventory-db and open the Monitoring tab.
- Scroll through CloudWatch metrics such as CPU, memory, storage, and connections to assess performance and health.

# Task 4: Perform Administrative Operations
- Return to Databases, select inventory-db, and open the Actions menu.
- Choose Stop temporarily, acknowledge the prompt, and confirm.
- Note that stopping halts compute billing (storage charges remain) and the instance auto-restarts after seven days.


