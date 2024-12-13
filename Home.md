# Operational Design
In this demo we will set up a VPN by creating two networks in different regions, and then establishing VPN tunnels between them.

## High-Level Architecture 
1. Create client VPC Network and a Subnetwork in `asia-southeast1`
2. Create Server VPC Network and a Subnetwork in `asia-southeast1`
3. Create VM server in `asia-southeast1` with `vpc-server-1` network
4. Create VM client in `asia-southeast1` with `vpc-client-1` network
5. Create firewall rules to allow `ICMP` ping, `SSH` `TCP:22`, open PostgreSQL port `TCP:5432 to Client and Server VPC Networks.
6. Test: Ping to External/Internal IP

**Network/Subnetwork**

| Client / Server | VPC Network | VPC Subnetwork | IP | Region |
| --- | --- | --- | --- | --- |
| Server | `vpc-server-1` | `vpc-server-subnet-a` | `10.1.1.0/24` | `asia-southeast1`|
| Client | `vpc-client-1` | `vpc-client-subnet-b` | `10.2.2.0/24` | `asia-southeast1`|


**Firewall Rules**

| Client / Server | Firewall Rules | Protocols / Ports | IP Ranges | VPC Network |
| --- | --- | --- | --- | --- |
| Server | `vpc-server-allow-icmp--ssh-psql` | TCP:22,5432, ICMP | `0.0.0.0/0` | `vpc-server-1` |
| Client | `vpc-client-allow-icmp--ssh-psql` | TCP:22,5432, ICMP | `0.0.0.0/0` | `vpc-client-1` |
