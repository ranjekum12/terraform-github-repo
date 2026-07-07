terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.50"
    }
  }
}

provider "aws" {
  region = "us-west-2"
}

# Original imported instance i-0c7464ecdafe19052, written to match the

resource "aws_instance" "my_instance" {

}

# terraform import aws_instance.my_instance i-014016082fd32fa7d
# terraform state list
# terraform state show aws_instance.my_instance
