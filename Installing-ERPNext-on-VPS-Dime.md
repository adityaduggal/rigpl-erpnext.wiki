This wiki would walk through the steps to install multi-tenant erpnext on vpsdime.com VPS server.

# Prerequisites:
1. VPS Dime Server
1. OS: Cent OS 7 x64

# Steps:
1. Install the pre-required softwares before you proceed.

***
`yum install -y screen cronie sudo which && screen`

After this step you can move forward with the bench wiki to install frappe and then erpnext.

Kindly note that without the above step you might face issues in installing erpnext since the `sudo` command does not pre-installed on vpsdime centos 7.
