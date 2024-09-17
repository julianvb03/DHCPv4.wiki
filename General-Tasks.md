# Tasks for the DHCP Client and Server Project in C

## Deepen understanding of the DHCP problem domain
- [ ] **Modeling in GNS3:**
    - Create two simulations in GNS3 of how a network architecture would use a remote and local DHCP server.
    - Learn how to use a router as a **DHCP Relay Agent** that forwards DHCP client requests to the server.

- [ ] **Wireshark Proficiency:**
    - Research how Wireshark works and how to view the payload of packets transmitted over networks, as well as identify when different protocols are used.
    - Use Wireshark to observe messages transmitted in the network architecture simulation.

- [ ] **Programming Knowledge:**
    - Create a UDP socket connection capable of listening to broadcast and unicast requests, and sending broadcast and unicast messages as a test for the server implementation.
    - Research how concurrent applications are built in C **(see PTHREADS)** and how they can be combined with socket programming.
    - Learn how to parse a message sent over a socket using structs in C.
    - Learn what each of the parameters that a DHCP server sends to the client does.

- [ ] **CMake, Compilation, and External Libraries:**
    - Familiarize yourself with **CMake** to configure and manage the build process of the DHCP client and server project.
    - Learn how to compile the project with external libraries (e.g., for networking or concurrency), and manage dependencies in CMake.
    - Understand how to link external libraries and include headers for proper integration in the project.

---

## DHCP Client

- [ ] **DHCP Communication Initialization:**
  - Create a function that initializes the client and configures the UDP socket to send broadcast messages on port 68.
  - Implement a structure to store the network configuration (IP, subnet mask, gateway, etc.).
  - [ ] **DHCP Message Implementation:**
  - Implement the construction of the **DHCPDISCOVER** message.
  - Handle receiving **DHCPOFFER** from the server and parse the network offer.
  - Implement the **DHCPREQUEST** response to request the offered IP lease.
  - Handle receiving **DHCPACK** to confirm the IP assignment.
  - Implement error handling for **DHCPNAK (optional)** and timeouts.

- [ ] **IP Renewal and Release:**
  - Implement logic to send **DHCPREQUEST** during the IP renewal process before the lease expires.
  - Create a function to release the IP by sending a **DHCPRELEASE (optional)** message when the client finishes using it.

- [ ] **Display Network Configuration:**
  - Display the assigned IP, subnet mask, gateway, and other parameters once received.
  - Implement a function that shows the expiration times and current lease status.

- [ ] **Error Handling:**
  - Implement error handling when a response is not received in time, intelligently retrying message transmissions.

---

## DHCP Server

- [ ] **Server Initialization:**
  - Create the function to initialize the server, configure the UDP socket on port 67, and listen for **DHCPDISCOVER** messages.
  - Set up the IP address pool, subnet mask, gateway, and lease times.

- [ ] **DHCP Message Processing:**
  - Implement handling for **DHCPDISCOVER** to dynamically assign an IP from the pool and respond with a **DHCPOFFER** message.
  - Implement logic to receive **DHCPREQUEST** from the client and send a **DHCPACK** confirming the IP assignment.
  - Handle **DHCPRELEASE** messages to return IPs to the pool and allow reassignment.
  - **(Optional)** Implement logic to handle **DHCPDECLINE** and **DHCPNAK** in case of errors.

- [ ] **Lease Management:**
  - Create a structure to manage the lease time of IPs, allowing for renewals and releases.
  - Implement a function to track which IP addresses are in use and which are available.

- [ ] **Concurrency:**
  - Add support for handling multiple DHCP requests simultaneously using threads or processes in C (pthread or fork).

- [ ] **Event Logging:**
  - Implement a logging function that records each assignment, renewal, or release event in a log file to maintain user traceability.

---

## Additional Tasks

- [ ] **Documentation:**
  - Create detailed documentation on the DHCP client and server implementation, describing the messages, flow, and code structure.

- [ ] **Testing and Validation:**
  - Test the client and server on a simulated or real network to validate proper IP assignment and renewal.
  - Implement unit tests for each key function.

- [ ] **Basic Security (optional):**
  - Implement validation to prevent invalid IP assignments or attacks such as **DHCP spoofing** (optional).
