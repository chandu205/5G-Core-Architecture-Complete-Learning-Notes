
### 5G Core Architecture – Complete Learning Notes

Repository: 5G-Core-Learning Purpose: Learn 5G architecture, Network Functions, Interfaces, Protocols and End-to-End Call Flows.

3GPP defines the 5G System as a Service-Based Architecture (SBA) where control-plane network functions expose services to one another, while the user plane is handled separately through the UPF.

### 1\. Main domains

| Domain  | Responsibility                            |
| ------- | ----------------------------------------- |
| UE      | Mobile device                             |
| NG-RAN  | Radio connectivity                        |
| 5G Core | Authentication, mobility, session, policy |
| DN      | Internet, IMS, enterprise network         |

### 2\. Control Plane vs User Plane

Control Plane

* Registration

* Authentication

* Mobility

* Policy

* Session creation

User Plane

* Actual user data

* YouTube

* Browsing

* Voice media

* Internet packets

### 3\. 5G Core Network Functions

### AMF — Access & Mobility Management Function

Main responsibility

* UE Registration

* NAS signalling

* Mobility management

* Reachability

* Security context

Interfaces

* N1 → UE

* N2 → gNB

* N11 → SMF

* Namf → SBI

Protocols

* NAS

* NGAP

* HTTP/2

### SMF — Session Management Function

Main responsibility

* Creates PDU Session

* Selects UPF

* Allocates IP

* QoS handling

* Controls UPF

Interfaces

* N11 → AMF

* N4 → UPF

* N7 → PCF

Protocol

* PFCP on N4

### UPF — User Plane Function

Main responsibility

* Packet forwarding

* GTP-U termination

* Routing

* QoS enforcement

* NAT (deployment dependent)

Interfaces

* N3 ← gNB

* N4 ← SMF

* N6 → Internet

* N9 → Another UPF

This is the data forwarding engine.

### UDM — Unified Data Management

Stores

* Subscriber profile

* DNN

* Slice information

* Authentication subscription

Used during registration and session establishment.

### AUSF — Authentication Server Function

Performs:

* 5G AKA authentication

* Authentication result

* Security verification

Flow:

### PCF — Policy Control Function

Controls:

* QoS

* GBR

* Non-GBR

* Policy rules

* Traffic steering

Example:

### NRF — Network Repository Function

Think of NRF as DNS + Service Registry.

Functions:

* NF Registration

* Service Discovery

* NF heartbeat

* Load balancing support

Example:

Without NRF, SBI service discovery becomes difficult.

### NSSF — Network Slice Selection Function

Selects the correct slice.

Example:

| Service         | Slice |
| --------------- | ----- |
| Mobile Internet | eMBB  |
| Factory         | URLLC |
| IoT Sensors     | mMTC  |

NSSF helps AMF choose the allowed S-NSSAI.

### NEF — Network Exposure Function

Allows external applications to securely access 5G capabilities.

Example:

Used by:

* OTT

* Enterprise

* API platforms

* Analytics apps

### UDR — Unified Data Repository

Database used by:

* UDM

* PCF

* NEF

Stores structured subscriber information.

### CHF — Charging Function

Responsible for charging.

Functions:

* Online charging

* Offline charging

* Usage reporting

* Billing records

SMF sends charging events to CHF.

### BSF — Binding Support Function

Important for PCF binding.

Purpose:

* Stores UE → PCF association

* Ensures same PCF serves subscriber

* Supports policy continuity

Very useful in large telecom deployments.

### NWDAF — Network Data Analytics Function

Provides analytics.

Examples:

* Traffic prediction

* Congestion analysis

* QoS analytics

* Mobility analytics

Consumes network data and provides analytics to other NFs.

### 4\. Important Interfaces

| Interface | Connects   | Protocol          |
| --------- | ---------- | ----------------- |
| N1        | UE ↔ AMF   | NAS               |
| N2        | gNB ↔ AMF  | NGAP over SCTP/IP |
| N3        | gNB ↔ UPF  | GTP-U/UDP/IP      |
| N4        | SMF ↔ UPF  | PFCP/UDP/IP       |
| N6        | UPF ↔ DN   | IP                |
| N9        | UPF ↔ UPF  | GTP-U             |
| N11       | AMF ↔ SMF  | SBI HTTP/2        |
| N7        | SMF ↔ PCF  | HTTP/2            |
| N8        | AMF ↔ UDM  | HTTP/2            |
| N12       | AMF ↔ AUSF | HTTP/2            |

The N1/N2/N3/N4/N6 reference points are the most fundamental interfaces for understanding end-to-end 5G operation.

### 5\. Protocol Stack

### Remember

| Plane | Main Protocol      |
| ----- | ------------------ |
| SBI   | HTTP/2 + TLS + TCP |
| N2    | NGAP + SCTP        |
| N4    | PFCP + UDP         |
| N3/N9 | GTP-U + UDP        |
| N6    | Normal IP Routing  |

### 6\. Service Based Architecture

Instead of direct fixed connections, NFs expose APIs.

Example:

Example services:

* Namf

* Nsmf

* Nudm

* Nausf

* Npcf

* Nnrf

These are REST-like service APIs carried using HTTP/2 in the SBA.

### 7\. End-to-End Registration Flow

### Step by Step

* UE sends Registration Request.

* gNB forwards to AMF using N2.

* AMF contacts AUSF.

* AUSF gets subscriber authentication from UDM.

* Authentication succeeds.

* Security Mode Command.

* Registration Accept.

* UE becomes registered.

This procedure follows the registration architecture defined by 3GPP TS 23.502.

### 8\. End-to-End PDU Session Flow

### Detailed flow

* UE requests internet.

* NAS reaches AMF.

* AMF selects SMF.

* SMF gets subscriber & policy.

* PCF provides QoS rules.

* SMF creates PFCP session on UPF.

* UPF installs forwarding rules.

* IP allocated.

* gNB receives tunnel information.

* User traffic starts over N3 → UPF → N6.

The standardized PDU session procedure is defined in 3GPP TS 23.502.

### 9\. Actual Internet Packet Flow

### Important

* AMF is NOT in user traffic

* SMF is NOT in user traffic

* PCF is NOT in user traffic

Only UPF forwards packets.

### 10\. NF communication summary

| NF    | Talks to                     |
| ----- | ---------------------------- |
| AMF   | UE, gNB, SMF, AUSF, UDM, NRF |
| SMF   | AMF, UPF, PCF, UDM, NRF      |
| UPF   | gNB, SMF, DN                 |
| AUSF  | AMF, UDM                     |
| UDM   | AMF, AUSF, SMF               |
| PCF   | SMF, AMF, CHF                |
| NRF   | Every NF                     |
| NSSF  | AMF                          |
| NEF   | AF, PCF                      |
| BSF   | PCF                          |
| NWDAF | Multiple NFs                 |
| CHF   | SMF, PCF                     |

### 11\. Testing perspective

Since you're focusing on Ericsson / 5G testing, always trace these logs:

Registration

UE → NAS gNB → NGAP AMF → SBI AUSF → Authentication UDM → Subscription

PDU Session

AMF → N11 SMF → N7 SMF → N4 PFCP gNB → N3 GTP-U UPF → N6

HTTP/2 troubleshooting

NRF Discovery Namf Nsmf Nudm Npcf Nausf

### 12\. One-line memory trick

### Remember this forever

AMF = Mobility SMF = Session UPF = User Data UDM = Subscriber AUSF = Authentication PCF = Policy NRF = Discovery NSSF = Slice NEF = Exposure BSF = Binding CHF = Charging NWDAF = Analytics

### 13\. Recommended GitHub folder structure

This structure matches a practical 5G Core learning path based on the 3GPP architecture and procedures specifications.
* NAS signalling

* Mobility management

* Reachability

* Security context

Interfaces

* N1 → UE

* N2 → gNB

* N11 → SMF

* Namf → SBI

Protocols

* NAS

* NGAP

* HTTP/2

### SMF — Session Management Function

Main responsibility

* Creates PDU Session

* Selects UPF

* Allocates IP

* QoS handling

* Controls UPF

Interfaces

* N11 → AMF

* N4 → UPF

* N7 → PCF

Protocol

* PFCP on N4

### UPF — User Plane Function

Main responsibility

* Packet forwarding

* GTP-U termination

* Routing

* QoS enforcement

* NAT (deployment dependent)

Interfaces

* N3 ← gNB

* N4 ← SMF

* N6 → Internet

* N9 → Another UPF

This is the data forwarding engine.

### UDM — Unified Data Management

Stores

* Subscriber profile

* DNN

* Slice information

* Authentication subscription

Used during registration and session establishment.

### AUSF — Authentication Server Function

Performs:

* 5G AKA authentication

* Authentication result

* Security verification

Flow:

### PCF — Policy Control Function

Controls:

* QoS

* GBR

* Non-GBR

* Policy rules

* Traffic steering

Example:

### NRF — Network Repository Function

Think of NRF as DNS + Service Registry.

Functions:

* NF Registration

* Service Discovery

* NF heartbeat

* Load balancing support

Example:

Without NRF, SBI service discovery becomes difficult.

### NSSF — Network Slice Selection Function

Selects the correct slice.

Example:

| Service         | Slice |
| --------------- | ----- |
| Mobile Internet | eMBB  |
| Factory         | URLLC |
| IoT Sensors     | mMTC  |

NSSF helps AMF choose the allowed S-NSSAI.

### NEF — Network Exposure Function

Allows external applications to securely access 5G capabilities.

Example:

Used by:

* OTT

* Enterprise

* API platforms

* Analytics apps

### UDR — Unified Data Repository

Database used by:

* UDM

* PCF

* NEF

Stores structured subscriber information.

### CHF — Charging Function

Responsible for charging.

Functions:

* Online charging

* Offline charging

* Usage reporting

* Billing records

SMF sends charging events to CHF.

### BSF — Binding Support Function

Important for PCF binding.

Purpose:

* Stores UE → PCF association

* Ensures same PCF serves subscriber

* Supports policy continuity

Very useful in large telecom deployments.

### NWDAF — Network Data Analytics Function

Provides analytics.

Examples:

* Traffic prediction

* Congestion analysis

* QoS analytics

* Mobility analytics

Consumes network data and provides analytics to other NFs.

### 4\. Important Interfaces

| Interface | Connects   | Protocol          |
| --------- | ---------- | ----------------- |
| N1        | UE ↔ AMF   | NAS               |
| N2        | gNB ↔ AMF  | NGAP over SCTP/IP |
| N3        | gNB ↔ UPF  | GTP-U/UDP/IP      |
| N4        | SMF ↔ UPF  | PFCP/UDP/IP       |
| N6        | UPF ↔ DN   | IP                |
| N9        | UPF ↔ UPF  | GTP-U             |
| N11       | AMF ↔ SMF  | SBI HTTP/2        |
| N7        | SMF ↔ PCF  | HTTP/2            |
| N8        | AMF ↔ UDM  | HTTP/2            |
| N12       | AMF ↔ AUSF | HTTP/2            |

The N1/N2/N3/N4/N6 reference points are the most fundamental interfaces for understanding end-to-end 5G operation.

### 5\. Protocol Stack

### Remember

| Plane | Main Protocol      |
| ----- | ------------------ |
| SBI   | HTTP/2 + TLS + TCP |
| N2    | NGAP + SCTP        |
| N4    | PFCP + UDP         |
| N3/N9 | GTP-U + UDP        |
| N6    | Normal IP Routing  |

### 6\. Service Based Architecture

Instead of direct fixed connections, NFs expose APIs.

Example:

Example services:

* Namf

* Nsmf

* Nudm

* Nausf

* Npcf

* Nnrf

These are REST-like service APIs carried using HTTP/2 in the SBA.

### 7\. End-to-End Registration Flow

### Step by Step

* UE sends Registration Request.

* gNB forwards to AMF using N2.

* AMF contacts AUSF.

* AUSF gets subscriber authentication from UDM.

* Authentication succeeds.

* Security Mode Command.

* Registration Accept.

* UE becomes registered.

This procedure follows the registration architecture defined by 3GPP TS 23.502.

### 8\. End-to-End PDU Session Flow

### Detailed flow

* UE requests internet.

* NAS reaches AMF.

* AMF selects SMF.

* SMF gets subscriber & policy.

* PCF provides QoS rules.

* SMF creates PFCP session on UPF.

* UPF installs forwarding rules.

* IP allocated.

* gNB receives tunnel information.

* User traffic starts over N3 → UPF → N6.

The standardized PDU session procedure is defined in 3GPP TS 23.502.

### 9\. Actual Internet Packet Flow

### Important

* AMF is NOT in user traffic

* SMF is NOT in user traffic

* PCF is NOT in user traffic

Only UPF forwards packets.

### 10\. NF communication summary

| NF    | Talks to                     |
| ----- | ---------------------------- |
| AMF   | UE, gNB, SMF, AUSF, UDM, NRF |
| SMF   | AMF, UPF, PCF, UDM, NRF      |
| UPF   | gNB, SMF, DN                 |
| AUSF  | AMF, UDM                     |
| UDM   | AMF, AUSF, SMF               |
| PCF   | SMF, AMF, CHF                |
| NRF   | Every NF                     |
| NSSF  | AMF                          |
| NEF   | AF, PCF                      |
| BSF   | PCF                          |
| NWDAF | Multiple NFs                 |
| CHF   | SMF, PCF                     |



Registration

UE → NAS gNB → NGAP AMF → SBI AUSF → Authentication UDM → Subscription

PDU Session

AMF → N11 SMF → N7 SMF → N4 PFCP gNB → N3 GTP-U UPF → N6

HTTP/2 troubleshooting

NRF Discovery Namf Nsmf Nudm Npcf Nausf

### 12\. One-line memory trick

### Remember this forever

AMF = Mobility SMF = Session UPF = User Data UDM = Subscriber AUSF = Authentication PCF = Policy NRF = Discovery NSSF = Slice NEF = Exposure BSF = Binding CHF = Charging NWDAF = Analytics


This structure matches a practical 5G Core learning path based on the 3GPP architecture and procedures specifications.
