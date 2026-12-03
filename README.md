DNS Resolution Failure Investigation & Incident Management

Student Name: Kakul Gupta
Course: SY B.Sc. Computer Science
Project: Network Security & Incident Management
Tools Used: Wireshark, ServiceNow, Windows

1. Issue Investigated

This project investigates a DNS resolution failure where DNS queries do not receive a successful response. The objective is to identify the issue through network traffic analysis and document the incident using ServiceNow.

2. Lab Setup

- Operating System: Windows
- Network Analysis Tool: Wireshark
- Incident Management Tool: ServiceNow
- Protocols: DNS, TCP/IP

3. Traffic Analysis

Wireshark was used to capture and analyze DNS traffic.

Filters Used:

- "dns"
- "dns.qry.name == amazon.in"
- "tcp"

The DNS query and response packets were examined to understand the communication process. A failed DNS lookup was also tested using nslookup, followed by a successful DNS lookup for comparison.

4. Incident Details

An incident was created in ServiceNow to document the DNS resolution failure.

- Incident ID: INC0010002
- Category: Network/DNS issue
- Impact: low
- Urgency: low
- Status: Resolved

5. Investigation & Resolution

1. Identified the DNS resolution failure using nslookup.
2. Captured DNS traffic using Wireshark.
3. Analyzed DNS queries and responses.
4. Compared failed and successful DNS lookup results.
5. Created an incident in ServiceNow.
6. Added investigation details in Work Notes.
7. Updated resolution comments and resolved the incident.

6. Screenshots

Screenshots of the following activities are included in the "Screenshots" folder:

- DNS failure command output
- Wireshark DNS query and response analysis
- TCP and DNS display filters
- Successful DNS lookup
- ServiceNow incident creation
- Incident resolution
- Work Notes and resolution comments

7. Demo Video

Demo video link:https://drive.google.com/file/d/1BTNI3sVcJy6okDIbZsN2phimb6aBXAE0/view?usp=drivesdk

8. AI Usage Declaration

AI DNS Resolution Failure Investigation & Incident Management

Student Name: Kakul Gupta
Course: SY B.Sc. Computer Science
Project: Network Security & Incident Management
Tools Used: Wireshark, ServiceNow, Windows/Linux

1. Issue Investigated

This project investigates a DNS resolution failure where DNS queries do not receive a successful response. The objective is to identify the issue through network traffic analysis and document the incident using ServiceNow.

2. Lab Setup

- Operating System: Windows/Linux
- Network Analysis Tool: Wireshark
- Incident Management Tool: ServiceNow
- Protocols: DNS, TCP/IP

3. Traffic Analysis

Wireshark was used to capture and analyze DNS traffic.

Filters Used:

- "dns"
- "dns.qry.name == amazon.in"
- "tcp"

The DNS query and response packets were examined to understand the communication process. A failed DNS lookup was also tested using nslookup, followed by a successful DNS lookup for comparison.

4. Incident Details

An incident was created in ServiceNow to document the DNS resolution failure.

- Incident ID: INC0010002
- Category: Network/DNS issue
- Impact: Documented during incident investigation
- Urgency: Documented during incident investigation
- Status: Resolved

5. Investigation & Resolution

1. Identified the DNS resolution failure using nslookup.
2. Captured DNS traffic using Wireshark.
3. Analyzed DNS queries and responses.
4. Compared failed and successful DNS lookup results.
5. Created an incident in ServiceNow.
6. Added investigation details in Work Notes.
7. Updated resolution comments and resolved the incident.

6. Screenshots

Screenshots of the following activities are included in the "Screenshots" folder:

- DNS failure command output
- Wireshark DNS query and response analysis
- TCP and DNS display filters
- Successful DNS lookup
- ServiceNow incident creation
- Incident resolution
- Work Notes and resolution comments

7. Demo Video

Demo video link:

8. AI Usage Declaration

AI tools were used for learning assistance, understanding technical concepts, and improving project documentation. The practical activities and observations are based on the project work performed.
