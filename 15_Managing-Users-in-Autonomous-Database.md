# Managing Users in Autonomous Database

## Creating a user

When we provision the autonomous database for the first time, the admin user is already pre-created for you and w provided the password when we created the database.

After that if we want to create additional users as end users to access the database, it is very easy to create the users, this can be done using a regular client utility.

![3rd sep re (2)](https://github.com/user-attachments/assets/0668a5de-ab98-484e-8ef7-cbd58bf2fcd8)

Here DWROLE includes all the necessary privileges for a DW developer/user.

But if we don’t have a client utility to connect to the database it can also be done –

a)	Using Database Actions –

We have to go to the OCI console and navigate to  Oracle Database  Autonomous Database  Go inside the ABD created  Database Actions  SQL.

![6th july (79)](https://github.com/user-attachments/assets/b0da2f7a-4610-4ad6-aa0b-8ffce126013b)

![Untitled design (27)](https://github.com/user-attachments/assets/3056d92e-f6c2-4d85-a553-b17e29fd9c5b)

b)	Using SQL Developer.

## Changing Password of Admin User

If we want to change password for the Database admin user , we can do it using the regular client tool or we can also change it using the OCI console under “More Actions”  Administrator Password

![Untitled design (28)](https://github.com/user-attachments/assets/c31ea0b7-a80b-4b85-9ed1-7035c3ebe6d0)


## Connecting Autonomous Database to SQL Developer

For connecting to Oracle SQL Developer, first we have to login into OCI console and navigate to  Oracle Database  Autonomous Database  Go inside the ABD created  Database Connection  Select the wallet type  Download Wallet.

![image](https://github.com/user-attachments/assets/98b8de74-c875-4e2a-94f5-25dcf5397f6f)


After that we have to enter password for the wallet  Download

![image](https://github.com/user-attachments/assets/ec87d2fc-633e-4681-8f44-934db2ca95c5)


After downloading the wallet, we have to open the SQL Developer  New Connection(+ sign)  Fill the below details  Name  Username  Password.

Select Connection Type as Cloud Wallet  Select the wallet we downloaded  Test.

After that we will get the status as success  Click on Connect.

![image](https://github.com/user-attachments/assets/30c4953c-dcaa-44e2-b266-9c0689c214fd)


Now, we can create any table in the SQL developer and test it.

![image](https://github.com/user-attachments/assets/0e18f79d-de93-4e41-82ba-3c4bd7e1dd54)

## Using Connection String for Connection

Here we have 5 types of connection strings –

![image](https://github.com/user-attachments/assets/81825793-fd78-4954-9966-afccb58af9be)

### High (High Performance)

•	**Description**: The "High" service level prioritizes maximum throughput and performance for intensive workloads.

•	**Use Case**: Ideal for applications requiring high performance, such as large-scale data processing, complex queries, and heavy transactional operations.

•	**Example**: "For instance, we used the 'High' service level for our monthly financial reporting, which involves processing large datasets with complex calculations, ensuring the process completes efficiently and quickly."


### Medium (Medium Performance)

•	**Description**: The "Medium" service level provides a balanced performance suitable for mixed workloads.

•	**Use Case**: Suitable for applications that need a balance between performance and resource utilization, such as regular business operations with moderate data processing needs.

•	**Example**: "We configured our customer management system to use the 'Medium' service level to balance performance and cost, handling daily operations with moderate transaction loads effectively."



