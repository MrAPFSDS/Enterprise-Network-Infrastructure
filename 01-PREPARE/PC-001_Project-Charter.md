
# PROJECT CHARTER

## Enterprise Network Infrastructure Project

### Document Information

| Field | Value |
|---|---|
| Document ID | PC-001 |
| Version | 0.1 |
| Status | Draft |
| Document Owner | Project Lead |
| Created Date | 2026-11-20 |
| Last Updated | 2026-11-28 |
| Project Type | Self-directed Portfolio Project |

---

## Version History

| Version | Date | Description | Author |
|---|---|---|---|
| 0.1 | 2026-11-28 | Initial draft completed | Project Lead |

---

## 1. Project Overview

This project focuses on designing, implementing and validating a simulated enterprise network infrastructure for a fictional IT and technology solutions company. The proposed environment includes a headquarters, one branch office and remote field employees.

The proposed infrastructure will use Cisco routers and switches at the headquarters, Huawei routers and switches at the branch office, and a FortiGate firewalls for network security. PNETLab will be used to simulate the network environment. The project aims to provide secure and reliable network connectivity, network segmentation, centralized services, monitoring and configuration backup.

The project will be documented and validated through network designs, device configurations, testing procedures and technical reports as part of a professional portfolio.

## 2. Project Background

The company operates in the IT and technology solutions sector. It provides servers, backup storage systems and backup services to business customers. The company operates from a headquarters and one branch office, and employs field personnel who work at customer locations. The company employs approximately 100–300 people.    The company has approximately 250–300 network-connected devices across several departments. Field employees access the company's servers from off-site locations using mobile data connections. 

## 3. Business Need / Project Purpose

The purpose of this project is to design, implement and validate a secure enterprise network infrastructure in a simulated environment. The proposed infrastructure will support secure communication between HQ and the branch office, provide authorized field employees with access to internal resources, ensure reliable network connectivity and enable centralized network management and monitoring.

## 4. Project Objectives

The main objectives of this project are:
1. To design a reliable, secure, scalable and segmented network infrastructure for the headquarters and branch office.
2. To design and implement a secure DMZ to host services that require controlled access from both internal and external networks.
3. To establish secure connectivity between the headquarters and the branch office.
4. To provide authorized field employees with secure remote access to permitted corporate resources over the internet.
5. To implement security controls governing traffic between internal networks, the DMZ and external networks.
6. To deploy centralized network monitoring and management services for network devices.
7. To implement a solution for centrally backing up network device configurations.
8. To enforce department-based access controls, allowing employees to access only resources authorized for their respective departments and approved shared services.
9. To validate and document network functionality, security controls, management services, VPN connectivity and redundancy.

## 5. Project Scope

### 5.1 In Scope

- HQ Network Design and Implementation.
- Branch Network Design and Implementation.
- DMZ and Firewall Security Implementation.
- Site-to-Site and Remote Access IPsec VPN Design and Implementation.
- Centralized Network Monitoring and Management.
- Centralized Network Device Configuration Backup.
- Centralized DNS and DHCP Services Deployment.
- SFTP and Web Server Deployment.
- Network Segmentation and Department-Based Access Control.
- Network Testing and Troubleshooting.
- Technical Documentation and GitHub Publication.

### 5.2 Out of Scope

- Physical Cabling and Rack Installation.
- Real ISP Circuit Installation.
- Real Customer Data Migration.
- Enterprise Server and User Data Backup Platform.
- Enterprise Wireless LAN Deployment.
- Hardware Procurement.
- Production Deployment in a Real Business Environment.
- Physical 4G/5G Cellular Infrastructure.

## 6. Project Deliverables

- Completed PNETLab Enterprise Network Simulation.
- High-Level Design (HLD) and Low-Level Design (LLD) Documentation.
- Network Topology Diagrams and IP Addressing Plan.
- Network Device and Server Configuration Files.
- Network Monitoring and Management Solution and Documentation.
- VPN, Security and Network Management Implementation Documentation.
- Network Testing and Validation Reports.
- Final Technical Documentation and Project Repository.

## 7. Project Stakeholders

- Project Lead: Responsible for planning, designing, implementing and documenting the project.
- Company Management: Defines business expectations and project priorities.
- IT / Network Team: Responsible for managing and maintaining the network infrastructure.
- Department Employees: Use internal network resources and business applications.
- Branch and Field Employees: Access authorized corporate resources through VPN connections.
- Business Customers: Use services provided by the company.

## 8. Assumptions and Constraints

### 8.1 Assumptions

- The company has one headquarters and one branch office.
- The company has approximately 100–300 employees.
- The proposed network is expected to support approximately 250–300 network-connected devices.
- Internet connectivity is available at HQ and the branch.
- Field employees use company-managed devices for remote access.

### 8.2 Constraints

- The project will be implemented in a virtual lab environment using PNETLab.
- Available hardware and computing resources may limit the number of simulated devices.
- Real ISP and cellular network infrastructure will not be used.
- The project will be developed independently without a production environment.

## 9. Project Risks

- Limited hardware resources may affect lab performance.
- Some network device images may have feature or licensing limitations.
- Configuration errors may cause connectivity or security issues.
- Implementation and troubleshooting may take longer than expected.
- Some planned features may not be fully supported in the simulation environment.

## 10. Success Criteria

- HQ and branch networks communicate successfully through Site-to-Site VPN.
- Authorized field employees can access permitted resources through Remote Access VPN.
- Network segmentation and department-based access controls function as intended.
- Firewall policies enforce the defined security requirements.
- Network monitoring and configuration backup operate successfully.
- Network services function as intended.
- Redundancy mechanisms operate as designed and pass validation tests.
- Project documentation is complete and organized.

## 11. Project Milestones

| Milestone | Description | Status |
|---|---|---|
| Project Preparation | Define project scope and objectives. | In Progress |
| Requirements Planning | Identify business and technical requirements. | Not Started |
| Network Design | Complete network architecture and design documentation. | Not Started |
| Implementation and Testing | Build, configure and validate the network in PNETLab. | Not Started |
| Operations | Implement monitoring and configuration backup. | Not Started |
| Optimization | Review results and improve the infrastructure. | Not Started |
| Project Completion | Finalize documentation and publish the project. | Not Started |
