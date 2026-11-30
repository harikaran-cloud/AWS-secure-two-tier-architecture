# AWS Secure Two-Tier Architecture | Cloud Infrastructure Project

## Project Overview

This project demonstrates the design and implementation of a secure two-tier cloud architecture using Amazon Web Services (AWS). The primary objective is to deploy a publicly accessible web server and an isolated private backend server within a custom Virtual Private Cloud (VPC).

The project focuses on cloud networking, infrastructure deployment, network segmentation, Linux administration, security management, reverse proxy configuration and connectivity troubleshooting.

The frontend application is hosted on an Apache HTTP server in a public subnet, while the Python backend server operates within a private subnet without direct public internet exposure.

## Project Objectives

- Design and implement a custom AWS network infrastructure.
- Deploy EC2 instances in public and private subnets.
- Establish controlled communication between frontend and backend servers.
- Restrict unauthorized access to backend infrastructure.
- Implement Apache reverse proxy configuration.
- Access private EC2 instances using EC2 Instance Connect Endpoint.
- Perform application connectivity testing and infrastructure troubleshooting.
- Manage AWS resources with cost optimization awareness.

## Architecture Diagram

```text
             Internet / End User
                      |
               Internet Gateway
                      |
         AWS VPC - 10.0.0.0/16
                      |
       Public Subnet - 10.0.1.0
