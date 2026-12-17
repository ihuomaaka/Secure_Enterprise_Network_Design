### Requirements Gathering and Analysis
#### Document Control
| Section | Description |
|:--- | :--- |
| Project | Secure enterprise network design and implementation |
| Author | Ihuoma Aka |
| Version | 1.0 |
| Date | December 15, 2026 |
| Document status | Initial draft |
| Next review | During detailed network design |
| Related document | 01-project-charter.md |
 
#### 1. Purpose
This document identifies and analyses the business, functional and non-functional requirements for the proposed enterprise network infrastructure at Attaq Systems, Inc. It establishes the network infrastructure, security policies, and the network administration requirements that will guide the network design, implementation and testing phases. 

#### 2. Stakeholder Analysis
| Stakeholder | Interest | Need | Priority |
| :--- | :--- | :--- | :--- | 
| Administration | Growth and business continuity | Reliable internet access | Must |
| Human Resources | Protection of confidential employee data | Reliable connectivity and privacy of HR resources | Must |
| Finance | Protection of financial records | Secure access to financial resources | Must |
| Sales | Protection of sales records | Secure access to financial resources | Must |
|IT | Network administration and troubleshooting | Secure access to network administration and maintenance | Must |
|Guest | Reliable internet access | Wireless internet connectivity | Should |

#### 3. Business Requirements
| Requirement ID | Requirement | Priority |
| :--- | :--- | :--- |
| BR-01 | Employees must have access to authorised shared resources | Must |
| BR-02 | Sensitive departmental resources must be protected against unauthorised access | Must |
| BR-03 | The network design should accommodate future organisational growth | Should |
| BR-04 | Guests must have network connectivity separate from internal company networks | Must |
| BR-05 | The organisation requires a reliable network infrastructure for internal communication | Must |
| BR-06 | Network configurations and security policies must be maintainable and properly documented | Must |
| BR-07 | IT administrators must be able to manage network infrastructure securely | Must |

#### 4. Functional Requirements
| Requirement ID | Requirement | Priority |
| :--- | :--- | :--- |
| FR-01 | The network must support a dedicated guest network | Must |
| FR-02 | Authorised IT administrators must be able to securely access network devices remotely using SSH | Must |
| FR-03 | The network must support a dedicated server network | Must |
| FR-04 | Switch ports must implement appropriate controls against unauthorised device connections | Must |
| FR-05 | The network must support DNS service for designated resources | Should |
| FR-06 | The network must support separate logical network segments for HR, Finance, IT, Sales, Administration, and Guest | Must |
| FR-07 | The network must support a dedicated network management segment | Must |
| FR-08 | Authorised employees must be able to access designated shared server resources | Must |
| FR-09 | The network must support inter-VLAN routing where communication is authorised | Must |
| FR-10 | Guest devices must be prevented from accessing protected internal company resources | Must |
| FR-11 | Access to sensitive departmental resources must be controlled through network access policies | Must |
| FR-12 | Employee devices must obtain IP configurations automatically through DHCP | Must |

#### 5. Non-Functional Requirements
| Requirement ID | Requirement | Priority |
| :--- | :--- | :--- |
| NFR-01 | Network configurations must be documented for future references | Should |
| NFR-02 | Network security policies must follow the principle of least privilege | Must |
| NFR-03 | The network design should avoid unnecessary complexity while meeting organisational requirements | Should |
| NFR-04 | The IP addressing scheme must accommodate the planned network segments and reasonable future growth | Must |
| NFR-05 | The network must be logically organised to simplify IT administration and troubleshooting | Should |
| NFR-06 | Network management must use secure administration protocols | Must |

#### 6. Technical Requirements
| Area | Proposed Approach |
| :--- | :--- |
| IPv4 addressing | IP addressing using VLSM |
| Dynamic addressing | DHCP |
| Name resolution | DNS |
| Network segmentation | IEEE 802.1Q VLANs |
| Inter-VLAN communication | Router-on-a-stick|
| Remote administration | SSH |
| Switch security | Port security and closure of unused ports |
| Shared resources | Dedicated server network |
| Wireless connectivity | Separate guest wireless network |
| Traffic control | IPv4 Access Control Lists |

#### 7. Intended Network Segmentation
| VLAN ID | Network Segment | Purpose |
| :--- | :--- | :--- |
| 10 | Administration | Management employee devices |
| 20 | Human Resources | HR employee devices |
| 30 | Finance | Finance employee devices |
| 40 | Sales | Sales employee devices |
| 50 | IT | IT employee devices |
| 60 | Guest | Wireless connectivity for visitor devices |
| 70 | Servers | Shared resources and services |
| 99 | Management | Network device management |

#### 8. Access Control Proposal
- Internal networks should be isolated by default
- Communication between network segments should only be permitted when explicitly authorised
- Administration, Sales, Finance and HR resources must not be accessible to unauthorised departments
- Guest devices must not access internal server or management networks
- IT administrators must have authorised access to network infrastructure
- Access to shared servers must be restricted according to the intended service and user requirements
- Unused switch ports must be disabled where appropriate

#### 9. Assumptions
- Attaq Systems, Inc. has five departments
- Employees require access to the internal network
- Employees can use more than one device
- IT is responsible for network administration
- The network will be designed and implemented in Cisco Packet Tracer
- Representative devices will be used instead of using real numbers
- Shared network resources are maintained
- Guests require wireless connectivity

#### 10. Limitations
- The network will be completed in an entirely simulated environment
- No real production deployment will be undertaken
- Advanced monitoring capabilities are outside the scope of this project
- Network performance will be monitored and analysed within the limitations of Cisco Packet Tracer
- The network simulation tool may not support every feature available in a real production enterprise environment

#### 11. Traceability Matrix
| Requirement ID | Proposed Implementation | Verification Method |
| :--- | :--- | :--- |
| FR-01 | Guest VLAN and wireless connectivity configuration | Wireless association and VLAN verification |
| FR-02 | SSH configuration | Remote SSH login test |
| FR-03 | Server VLAN | Server connectivity test |
| FR-04 | Switch port security | Port security verification |
| FR-05 | DNS configuration | `nslookup` |
| FR-06 | Internal VLANs | `show vlan brief` |
| FR-07 | Management VLAN | Management interface verification |
| FR-08 | Server access policies | Application/service connectivity test |
| FR-09 | Router-on-a-stick | Inter-VLAN connectivity tests |
| FR-10 | Guest access restrictions | Guest-to-internal connectivity tests |
| FR-11 | ACL configuration | Permitted and denied traffic tests |
| FR-12 | DHCP configuration | `ipconfig /all` |

#### 12. Success Criteria
- All planned network segments are implemented
- Devices are configured appropriately
- Authorised devices communicate successfully
- Shared services are accessible to intended users
- Unauthorised communication is restricted according to the defined security policies
- Network administration is appropriately secured
- Guest devices cannot access protected internal resources
- All Configurations and test results are documented
- The completed simulation and supporting documentation are published on GitHub