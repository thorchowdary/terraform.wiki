# Terraform documentation:

`*.tf ----SCM----CICD server----init/plan/apply-----aws services`

**uses of terraform:**
1. resusability
2. no manual intervention

we have datasources and resource in Terraform

**data source:-**
only reading of existing resource 
ex: region, ami id, default vpc id

`**syntax:**`
* data "provider_resourcename" "logical name"{
*   filters{
* }
* }


**resource:**
create/update/delete

**syntax:**
* resource "provide_resourcename" "logical name"{
* argument
* }

**interpolation:**
calling one variable in another
example:
* a = 10
* b = ${a}

provider.tf:
provider "aws" {
  # Configuration options
}

variables.tf:
variable region{
value = ap-south
}

dev.tfvars -->this file has only values 
example:
region = ap-south-1

if we won't mention values in the variable file or if we don't pass dev.tfvars file while plan and apply it will ask for user input.



**terraform commands:**
terraform init --> it will scan all tf files, finds the provider and it downloads the provider configuration files (hashicorp website)
terraform {
  required_providers {
    aws = {
      source = "hashicorp/aws"
      version = "5.0.1"
    }
  }
}

provider "aws" {
  # Configuration options
}

*terraform version is different and the provider's version is different

