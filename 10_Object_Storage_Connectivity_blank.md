# FastConnect to ExpressRoute

Here we will work on to create a network between OCI using Fast Connect service and Azure using Express Route.

## Create a compartment

### In OCI

![image](https://github.com/user-attachments/assets/83e805b2-efbb-4877-8aec-492c6439d53d)

### In Azure

In azure we call it as ‘Resource Group’, Click on create and enter resource group name 

![image](https://github.com/user-attachments/assets/3e2a0d8f-1d7a-46b6-a985-445dc3583417)

Click on Review and Create and it will be created.

## Create a Virtual Network

### In OCI

![image](https://github.com/user-attachments/assets/0c901a51-f140-4361-9ca1-a2e95dda7525)

### In Azure

In Azure we call it as Virtual Network, Click on create and select resource group which we created above. and enter virtual network name and next.

![image](https://github.com/user-attachments/assets/dacf22c3-2ab7-4498-81b0-62788bd66df7)

Go into the IP address section and we have to create subnet in this.

Here we can see one subnet is created but in the above diagram we can see that we have to create a Virtual Network Gateway in Azure to setup the network, we require one more subnet. So we have to create one more dedicated subnet here

![image](https://github.com/user-attachments/assets/1e11aae0-c154-46db-a9a8-c3673e80b521)

Click on Add a subnet

![image](https://github.com/user-attachments/assets/55663c1e-7aba-48f4-aa5b-838cc715d134)

Now we can see both subnets are added, click on review and create.

![image](https://github.com/user-attachments/assets/2527aefa-7cab-4889-acdb-6e7f253abbc6)

## Create a Instance

### In OCI

![image](https://github.com/user-attachments/assets/2335bb9c-1dfc-451a-9990-4d01ca22eca7)

## In Azure

In Azure we call it as Virtual Machine, click on create

We have to select the resource group which we created above and select other details.

![image](https://github.com/user-attachments/assets/dde4537b-83ae-4fbd-84ea-b700dc2a957a)

Now In the authentication type , we can select SSH or password, we will select password here and create username and password and click on next, select the disk as required.

![image](https://github.com/user-attachments/assets/09cdd589-ae4f-4179-a4bf-a022b4b121c9)

Go to networking section, click on review and create.

![image](https://github.com/user-attachments/assets/b8ce503f-55e7-43a9-b285-b7fac4a758e0)

Note : In the last we have to test the connection between OCI and Azure by pinging them , but in security list , ping is disabled by default so we have to enable it now ,
Go to the subnet on which the instance in hosted in OCI and go to its security list.
In the ingress rule, we have to add type as 8 , change the IP Protocol to ICMP and enter the CIDR of Virtual network of Azure, It will be created and show as echo which means ping is enabled.

![image](https://github.com/user-attachments/assets/5f9303ba-2d47-4612-92d7-409fb1824af2)

## Creating Dynamic Routing Gateway(DRG)

### In OCI

Go inside VCN  Customer Connectivity  Dynamic Routing Gateway  Create DRG

![image](https://github.com/user-attachments/assets/23fe7b2f-13e7-4e72-b070-ffcf09c5a6b5)

The source to this Dynamic Routing Gateway(DRG) is the VCN so we have to attach the VCN from where we have to send the network.

Inside DRG  VCN Attachment  Create Virtual Cloud Network Attachment 

![image](https://github.com/user-attachments/assets/96ec0c8d-0986-416b-9252-4f1220a00992)


![image](https://github.com/user-attachments/assets/f7cb0ed4-9be4-40e1-aeda-46850cb47e36)


## Virtual Network Gateway

### In Azure

Here, we have to create ‘Virtual Network Gateway’, Click on create.

![image](https://github.com/user-attachments/assets/4ecc5cac-68a7-416c-9fcf-97b861fa2f04)


Click on review and create, it will take 45 mins to complete.

Now we have to go into OCI VCN’s Subnet  Route table

Here we have to add DRG in the route rules.

![image](https://github.com/user-attachments/assets/8c9c04e2-1a53-4ca3-84e9-64b52b63c9df)

![image](https://github.com/user-attachments/assets/567c5dc5-0e78-42d0-87cf-f6c169e5c8ae)

## Creating ExpressRoute

### In Azure

Go to ExpressRoute  Create ExpressRoute

![image](https://github.com/user-attachments/assets/e662c961-1032-4f0d-8967-2dc299d05d97)

Click on Next and fill below details,

![image](https://github.com/user-attachments/assets/dc627664-690e-4af5-9d9b-788c50ccdddc)

Click on Review and Create.

After the ExpressRoute is created, we have to go inside and there we will get a service key, we have to copy it and save in notepad.

![image](https://github.com/user-attachments/assets/3026736b-8b91-44ca-a441-8eac91fc14cf)

## Creating FastConnect

### In OCI

The destination of this DRG is FastConnect, so we have to go Inside DRG  VCN Attachment  Virtual circuit attachments.

Click on Go to FastConnect.

![image](https://github.com/user-attachments/assets/a5cbb81b-76da-4875-9466-58f10c4a5ce9)

Create FastConnect, select connection type as FastConnect Partner and Partner as Ms Azure Express Route.

![image](https://github.com/user-attachments/assets/7493e509-eda0-4ada-b281-73a16963b8c4)

Click on next, Here in the Configuration we require partner service key

![image](https://github.com/user-attachments/assets/54b152be-4210-4fc0-9217-8c71d06ed4ec)

We have to paste the Partner Service Key which we copied from Azure above and click on create.
 
![image](https://github.com/user-attachments/assets/79b103b5-0fe2-4e6b-8d0c-490956a664d5)

Now after that we have to go inside the DRG  Virtual Circuit Attachment

Here we can see that FastConnect is attached.

Now after that we have to go inside the DRG  Virtual Circuit Attachment

Here we can see that FastConnect is attached.

![image](https://github.com/user-attachments/assets/073a19a0-7703-4cce-a0e6-b3f715209754)

So the DRG will send the network from source(OCI VCN) to FastConnect  FastConnect will send the network to ExpressRoute  ExpressRoute will send the network to azure Virtual Network  Virtual Network gateway will send the network to its subnet  Subnet will send the network to the azure server.

Now we will check in Azure ExpressRoute Details , we can see the primary and secondary IP will also be created,

![image](https://github.com/user-attachments/assets/ae8984cb-53d9-4736-ad54-3589297eb75e)

## Verifying the Connection

Now the configuration is completed, we have to verify the connection between both the servers(OCI and Azure) by pinging them, 

Go to Compute  Instance  Copy the public IP and login into the server

Also for Azure(ToOCIVM)   Copy the public IP and login into the server

## In OCI

We have to ping the private IP of the Azure VM, here we can 

![image](https://github.com/user-attachments/assets/90816fca-c9a6-4525-9ee3-033021486e60)

## In Azure

We have to ping the private IP of the OCI Compute, here we can see it’s not pinging.

![image](https://github.com/user-attachments/assets/6fd1b3ed-2fd6-4995-82e9-71742933127d)

Both the servers are not pinging, we can also verify that the FastConnect is Up

![image](https://github.com/user-attachments/assets/9323fb31-3cb1-4f75-aae0-70d7a0f1d307)

Here we have to add the route in Azure also for the end to end flow of traffic.

Go to Connections in Azure  Create Connection.
 
![image](https://github.com/user-attachments/assets/9467e040-d796-450d-b99d-83dbb8772192)

Click on Next,

Here we have to select the virtual network gateway

![image](https://github.com/user-attachments/assets/6248d9e1-a07b-46bd-9807-abd785515630)

We can see that the connection is created and status is succeeded.

![image](https://github.com/user-attachments/assets/937cd452-3ea5-4404-b414-070d358d0f9e)

Now again we have to ping and verify the connection between both the servers(OCI and Azure) by pinging them, 

In OCI –

![image](https://github.com/user-attachments/assets/449002d4-9171-4c2c-9866-55421e1bdb25)

In Azure – 

![image](https://github.com/user-attachments/assets/bdee547e-1695-4198-bed3-dac0b7f7bdb6)

We can see both the servers are pinging now, so the connection is created between both the servers(OCI and Azure).








































