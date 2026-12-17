### Scope, Assumptions, Limitations, and Risk Analysis

| Project | Secure Enterprise Network Design and Implementation |
| :--- | :--- |
| Organisation | Attaq Systems, Inc. |
| Status | Initial Draft |
| Platform | Cisco Packet Tracer |

#### 1. Purpose
This outlines the expectations of the proposed enterprise network design project. It identifies the deliverables, what is to be expected, the assumptions bounding the deliverables, the limitations that may influence the project, and the risks that may be encountered during the execution of the project.

#### 2. Scope
##### 2.1. In Scope
- The design of a logical enterprise network topology for Attaq Systems, Inc.
- To develop the IP addressing and subnetting plan for the proposed address block
- Create segmented networks for Administration, HR, Finance, Sales, Guests, Servers, IT, and Management
- Configuration of access and trunk ports between network segments
- Implement inter-VLAN routing
- Configuration of DHCP and DNS services
- Implementing security policies via Access Control Lists (ACLs) to enforce network access restrictions
- Implementing SSH to facilitate secure, remote device administration
- Configuration of router and switch port security
- Segmentation and restriction of wireless connectivity for guests
- Test network connectivity, VLAN segmentation, and security policies
- Document the network design, configurations, implementation, and test results
- Publish the project documentation and Packet Tracer files on GitHub

##### 2.2. Out of Scope
- Physical deployment of network equipment in a real production environment
- Purchasing and installing enterprise networking hardware
- Deployment of production-grade enterprise security hardware
- Implementation and deployment of a real cloud infrastructure
- Integration with an IAM system in a production environment
- Complete a live penetration test on the network
- Implement a security monitoring and response system in the network

#### 3. Assumptions
- Attaq Systems, Inc. is a fictional medium-sized company
- Attaq Systems, Inc. has several departments
- All planned departments will be segmented
- Security rules will be implemented to restrict access to shared resources
- Guests network will be segmented and restricted to have access to internal resources
- The IT department is responsible for network administration and maintenance
- The organisation will be subnetted to account for future growth
- Cisco Packet Tracer will be used for design and implementation of the network
- 192.168.24.0/23 will be the IPv4 address block used, subject to final subnetting requirements

#### 4. Limitations
| Limitation | Detail |
| :--- | :--- |
| Implementation platform | The network will be implemented in Cisco Packet Tracer than on actual physical equipment |
| Device Availability | The network will use The devices and features available in Packet Tracer |
| Testing Environment | Testing will be conducted in Packet Tracer, a simulation environment |

#### 5. Initial Risk Register
| Risk ID | Risk | Potential Impact | Mitigation |
| :--- | :--- | :--- | :--- |
| R-01 | Incorrect IP subnet allocation | Address conflicts or insufficient host capacity | Validate the VLSM plan before implementation |
| R-02 | Incorrect VLAN configuration | Devices may be misconfigured and assigned to unintended network segments | Maintain a VLAN and switch port assignment table |
| R-03 | Trunk misconfiguration | VLAN traffic may not traverse the network appropriately | Verify trunk and VLAN configurations |
| R-04 | Incorrect ACL configuration | Authorised communication may be restricted and unauthorised access may be permitted | Define security policies and test rigorously |
| R-05 | Feature limitation | Some configurations may not be supported in Packet Tracer | Verify device and feature compatibility before implementation |
|R-06 | Inadequate documentation | The design may be difficult to understand and non-reproducible |

#### 6. Deliverables
- Project charter
- Requirements gathering and analysis documentation
- Scope, assumptions, limitations, and risk analysis register
- Logical network topology diagram
- IP addressing, subnetting, and VLAN plan
- Cisco Packet Tracer implementation document
- Network configuration document
- Network testing report
- Screenshots and supporting evidence
- GitHub repository containing the project documentation