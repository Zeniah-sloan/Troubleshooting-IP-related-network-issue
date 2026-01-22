# Troubleshooting-IP-related-network-issue



a.  List the tool(s) used to identify the problem.

•	PING
•	IPCONFIG



b.  Explain why you chose the tool(s) to troubleshoot the problem.

•	Network & Internet 
•	Used this utility to check network status





c.  Explain the steps of the troubleshooting process that were used to identify the problem and the resolution to solve the problem.


•	I used ping to check connectivity to outside IP.
•	Used Ipconfig to check current IP address.
•	Changed TCI/IP information from DHCP to manual IP 
•	TCP/IP 10.10.40.4
•	Mask 255.255.255.0
•	Gateway 10.10.40.254
•	DNS 10.10.20.3
•	Final check used Firefox to view IBM.COM
•	By removing the DHCP option from the network port configuration and choosing a static IP option I was able to establish a network connection.


<img width="624" height="477" alt="Picture 1" src="https://github.com/user-attachments/assets/f0f25fe6-84ac-488a-90e1-350332f62a58" />

<h1>I used ping to check connectivity to outside IP </h1>

<img width="624" height="487" alt="Picture 2" src="https://github.com/user-attachments/assets/845f043f-ce81-4cdf-92f0-37a2b8e5a5e9" />

<h1>Used Ipconfig to check current IP address</h1>


<img width="624" height="396" alt="Picture 3" src="https://github.com/user-attachments/assets/8e805b37-e8a1-43e6-87d3-05d2a2491147" />

<h1>Changed TCI/IP information from DHCP to static IP 
TCP/IP 10.10.40.4

Mask 255.255.255.0
  
Gateway 10.10.40.254

DNS 10.10.20.3
</h1>

<img width="624" height="396" alt="Picture 4" src="https://github.com/user-attachments/assets/011905c1-1ffb-42c6-8c07-f3286192c6ef" />




<img width="624" height="396" alt="Picture 5" src="https://github.com/user-attachments/assets/07ccafdc-8ce6-4612-b58f-41ae8c5a275d" />


<h1>Final check using Firefox to access IBM.COM</h1>




