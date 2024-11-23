# Terraform

## Installation & Setup

First we have to Download the Terraform binary –

```
 wget https://releases.hashicorp.com/terraform/1.5.5/terraform_1.5.5_linux_amd64.zip 
```

Now we have to Unzip the downloaded file –

```
unzip terraform_1.5.5_linux_amd64.zip
```
Now we have to move the binary to a directory included in our system's PATH –
```
sudo mv terraform /usr/local/bin/
```
Now the installation is done and we have to verify the installation – 
```
terraform -v
```
Creating a Provider file

Now we have to create a provider file to connect to OCI
```
 provider "oci" {
  tenancy_ocid = var.tenancy_ocid
  user_ocid = var.user_ocid
  private_key_path = var.private_key_path
  fingerprint = var.fingerprint
  region = var.region
}
```
We can pass the values directly here but we will not pass the values here, we will create variables.
```
 variable "tenancy_ocid"{
    default="ocid1.tenancy.oc1..aaaaaaaazi6l7im6cx5jlvoekgsktdwymmeq5mg7ixgckink6o72mmbouelq"
}
variable "user_ocid"{
    default="ocid1.user.oc1..aaaaaaaaoegwqkjb7hb5mgqybkvdp43kofkevic7ah3o24gaylhk6nkl6ojq"
}
variable "private_key_path"{
    default="//root//.oci//oci_api_key.pem"
```
```
}
variable "fingerprint"{
    default="74:49:93:38:b0:e7:51:6b:7c:e7:fa:13:88:fd:b3:ee"
}
variable "region"{
    default="us-ashburn-1"
}
variable "compartment_ocid"{
    default="ocid1.tenancy.oc1..aaaaaaaazi6l7im6cx5jlvoekgsktdwymmeq5mg7ixgckink6o72mmbouelq"
}
```

Note : But in real scenario we will have linux so in that case we should not create this provider file in each folder instead we have to create a common folder and paste this provider file to that folder and now we have to go in all other folders and create a soft link for this folder using ln -s command.
This soft link will refer to the main provider file and if we make any changes in the main file it will also reflect in all other places.

## Initializing the Terraform

Here we have to run “terraform init” command – 
```
terraform init
```
![image](https://github.com/user-attachments/assets/c30fca78-ac4d-440d-aa47-9f269b1ac265)

After running this command we will see a .terraform folder and lock file(.terraform.lock.hcl) is also created and terraform will be initialized.

![image](https://github.com/user-attachments/assets/366db380-a71b-47e7-a8c4-692350db4b58)

## OCI Data sources and resources link

For adding a resource or a data source we have to go to the oracle authenticated website where we have the proper documentation of what all resources and data sources we have to use in terraform.

https://docs.oracle.com/en-us/iaas/tools/terraform-provider-oci/6.0.0/docs/r/identity_compartment.html

## Creating a compartment

For creating a compartment, we have to use “oci_identity_compartment” resource and create the script –
```
# Creating a compartment
resource "oci_identity_compartment" "my_compartment" {
  name = "tf-exmaple-compartment-new"
  description = "My new Compartment for terraform"
}

output "compartments" {
  value = oci_identity_compartment.my_compartment.compartment_id
}
```
Now we have to run the “terraform plan” command to preview and validate the infrastructure changes.

![image](https://github.com/user-attachments/assets/9bb6bf40-9bda-40f8-9a90-62d4871c38f9)

Now we have to run “terraform apply” to apply the configuration.

![image](https://github.com/user-attachments/assets/2472d1bc-3c72-4e09-9ed5-280f114795e1)

And we can verify from the server and we can it is created.

![image](https://github.com/user-attachments/assets/52df718f-17c5-4476-841b-b73d46de43e1)

## Creating a user and password for that user

For creating a user we have to use “oci_identity_user” resource and create the script –
```
# Creating a user
resource "oci_identity_user" "user1" {
  name = "tf-exmaple-user1"
  description = "My new User for terraform"
  compartment_id = oci_identity_compartment.my_compartment.compartment_id
  email = "srivastav98ayush@gmail.com"
}

output "user1" {
  value = oci_identity_user.user1.name
}
```
And for creating a password for that user, we have to use “oci_identity_ui_password” resource and create the script –
```
# Creating a password for user
resource "oci_identity_ui_password" "password1" {
  user_id = oci_identity_user.user1.id
}

output "user_password" {
  sensitive = false
  value = oci_identity_ui_password.password1.password
}
```
Now we have to run “terraform plan”, we will get this output in the last line –

![image](https://github.com/user-attachments/assets/abc1cb7b-5ae1-4ff0-8279-abe59456bce6)

After that we have to run the “terraform apply”, we will get this output, in this we will also have the password of the user created.

![image](https://github.com/user-attachments/assets/7e4f8bd9-6f1b-46f0-bcf6-be26aa9f678b)

Now we can see in the cloud that the user is created,

![image](https://github.com/user-attachments/assets/9dd24193-5805-483d-96ca-78bc9a62d9c1)

## Creating a Group

For creating a group, we have to use “oci_identity_group” resource and run the command –

~~ # Creating a group
resource "oci_identity_group" "group1" {
  name = "tf-example-group1"
  description = "My new group for terraform"
}

Now we have to run “terraform plan”, we will get this output –

![image](https://github.com/user-attachments/assets/3e232a27-229f-4905-a004-388d830a5c8b)

After that we have to run “terraform apply”, we will get this output –

![image](https://github.com/user-attachments/assets/a4c970a6-b6f3-4c09-8336-9f7d85253b32)

Now we can see in the cloud that the group is created,

![image](https://github.com/user-attachments/assets/ce28dcc8-4f02-4558-a1d3-d73b33de1fcf)

~~Adding the specified user to the specified group

For adding a user to a specified group, we have to use “oci_identity_user_group_membership” resource and run the command –

~~ # Adding the specified user to the specified group
resource "oci_identity_user_group_membership" "user_group_membership" {
  group_id = oci_identity_group.group1.id
  user_id = oci_identity_user.user1.id
}

Now we have to run “terraform plan”, we will get this output –

![image](https://github.com/user-attachments/assets/373b5113-4d53-4b4f-a24e-d9001661d190)

After that we have to run “terraform apply”, we will get this output –

![image](https://github.com/user-attachments/assets/bb38ea47-940e-4e0c-9d6c-82adeef50416)

Now we can see in the cloud that the user is added in the group,

![image](https://github.com/user-attachments/assets/4184cfcf-c0ac-42d1-a9ae-afee30105ab5)

## Creating a Policy

Now for creating a policy , we have to use “oci_identity_policy” resource and run the command –

~~ # Creating a policy
resource "oci_identity_policy" "policy1" {
  #Required
  compartment_id = oci_identity_compartment.my_compartment.compartment_id
  description = "My new Policy for Terraform"
  name = "tf-example-policy1"
  statements = [
    "Allow group ${oci_identity_group.group1.name} to read instances in compartment ${oci_identity_compartment.my_compartment.name}",
    "Allow group ${oci_identity_group.group1.name} to inspect instances in compartment ${oci_identity_compartment.my_compartment.name}"
  ]
}

output "policy" {
  value = oci_identity_policy.policy1.id
}


Now we have to run “terraform plan”, we will get this output –

![image](https://github.com/user-attachments/assets/50cd372b-a1ec-46db-aa28-837a9bc67c04)

After that we have to run “terraform apply”, we will get this output –

![image](https://github.com/user-attachments/assets/fa865217-e4ec-4560-b62e-e26ff9c52d24)

Now we can see in the cloud that the policy is created and it’s statement also –

![image](https://github.com/user-attachments/assets/f591811a-69f1-40c2-b0a9-2f9565c0de65)


## Creating a VCN
##### Note : All the commands below should be in a single file together, because we have to run all of them together.
Creating OCI Default Network resources

Here we are creating a VCN with 2 subnets –

# Optional step if we want to select AD

 Creating 2 availability domains for 2 subnets of VCN, for this we have to use “oci_identity_availability_domain” data source and run the command –

~~ # Creating Availability Domains for different subnets of VCN

data "oci_identity_availability_domain" "ad1" {
  compartment_id = var.tenancy_ocid
  ad_number = 1
}

data "oci_identity_availability_domain" "ad2" {
  compartment_id = var.tenancy_ocid
  ad_number = 2
}


 Creating a VCN, first we need to configure it, for that we will use “oci_core_vcn” resource and run the command –

~~ # Configuring VCN 
resource "oci_core_vcn" "vcn1" {
  cidr_block = "10.3.0.0/16"
  dns_label = "vcn1"
  compartment_id = var.compartment_ocid
  display_name = "vcn1"
}


![image](https://github.com/user-attachments/assets/5d5067cc-d456-43fc-bb1a-fa138422e842)

 Creating an Internet Gateway, so for that we that we will use “oci_core_internet_gateway” resource and run the command –

![image](https://github.com/user-attachments/assets/b9018ddb-ded6-4478-91c5-df6669af21b0)


 Creating 2 subnets, so for that we will use “oci_core_subnet” resource and run the command –

~~ # Creating a subnet

# Creating 1st Subnet
resource "oci_core_subnet" "example_subnet1" {
  availability_domain = data.oci_identity_availability_domain.ad1.name
  cidr_block = "10.3.20.0/24"
  display_name = "exampleSubnet1"
  dns_label = "tfexamplesubnet1"
	
  compartment_id = var.compartment_ocid
  vcn_id = oci_core_vcn.vcn1.id
}

# Creating 2nd Subnet
resource "oci_core_subnet" "example_subnet2" {
  availability_domain = data.oci_identity_availability_domain.ad2.name
  cidr_block = "10.3.21.0/24"
  display_name = "exampleSubnet2"
  dns_label = "tfexamplesubnet2"

  compartment_id = var.compartment_ocid
  vcn_id = oci_core_vcn.vcn1.id
}


![image](https://github.com/user-attachments/assets/e33c715e-10b4-4c84-83cf-f9ca85a52ec0)


 Creating 2 route tables and attaching both subnets, so for that we will use “oci_core_route_table_attachment” resource and run the command –

~~ # Creating a route table and attaching both subnets
resource "oci_core_route_table_attachment" "example_route_table_attachment1" {
  subnet_id = oci_core_subnet.example_subnet1.id
  route_table_id = oci_core_default_route_table.default_route_table.id
}

resource "oci_core_route_table_attachment" "example_route_table_attachment2" {
  subnet_id = oci_core_subnet.example_subnet2.id
  route_table_id = oci_core_default_route_table.default_route_table.id
}


![image](https://github.com/user-attachments/assets/1486cf69-aae4-4242-ae0d-504a11e68aa2)


 Creating a default route table, so for that we will use “oci_core_default_route_table” resource and run the command –

~~ # Creating the default route table
resource "oci_core_default_route_table" "default_route_table" {
  manage_default_resource_id = oci_core_vcn.vcn1.default_route_table_id
  display_name = "defaultRouteTable"

  route_rules {
    destination = "0.0.0.0/0"
    destination_type = "CIDR_BLOCK"
    network_entity_id = oci_core_internet_gateway.test_internet_gateway.id
  }
}


![image](https://github.com/user-attachments/assets/30009e23-c4c7-490a-a8d3-d78eae19ecd3)


 Creating a security list and adding ingress and egress rules, so for that we will use “oci_core_default_security_list” and run the command –

~~ # Creating Security List
resource "oci_core_default_security_list" "default_security_list" {
  manage_default_resource_id = oci_core_vcn.vcn1.default_security_list_id
  display_name = "defaultSecurityList"

  egress_security_rules {
    destination = "0.0.0.0/0"
    protocol = "6"  # this protocol 6 is for TCP protocol
  }

  ingress_security_rules {
    protocol = "6"
    source = "0.0.0.0/0"
    stateless = false # this is used to open the same port at the egress level too not needed manually

    tcp_options {
      min = 22  # this is the port we are allowing
      max = 22
    }
  }
}


![image](https://github.com/user-attachments/assets/e30cb38d-0cd6-4792-ab13-7e94981617c7)


















































