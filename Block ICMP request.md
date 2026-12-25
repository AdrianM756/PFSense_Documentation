Block ICMP request

On this demo, we show how to block ICMP in PFSense

On the PF Sense Dashboard, navigate to Firewall > Rules.

<br>
<img width="136" height="191" alt="image" src="https://github.com/user-attachments/assets/11dd6350-1700-420f-9240-8751440b821e" />
<br>

While viewing the WAN tab, click the Add rule to the top of the list icon on the bottom-right to add
a new rule. 

<br>
<img width="945" height="281" alt="image" src="https://github.com/user-attachments/assets/f165ebe2-68a2-4ea2-b0da-dfa23935a2ae" />
<br>

Click the dropdown box next to Action and select Block. 

<br>
<img width="551" height="86" alt="image" src="https://github.com/user-attachments/assets/47a8ddad-6f9e-4f34-b20a-da210468f6c3" />
<br>

Select ICMP as the Protocol selection, and leave the ICMP Subtypes as is. 

<br>
<img width="525" height="155" alt="image" src="https://github.com/user-attachments/assets/4d7ac094-eb17-40db-a158-5177c43abb5c" />
<br>

In the Destination section, set the network as the DMZ subnets, which is the 172.16.1.0/28 subnet in our case. 

<br>
<img width="688" height="67" alt="image" src="https://github.com/user-attachments/assets/f181c46a-ad3a-4042-bf42-9723e1819346" />
<br>

Leave all other options as defaults. Click the Save button located towards the bottom of the page.

<br>
<img width="370" height="127" alt="image" src="https://github.com/user-attachments/assets/7ee19766-0c20-40be-9a23-f7e1cb687aac" />
<br>

When brought back to the Firewall: Rules page, notice the warning message. Select Apply Changes.

<br>
<img width="1019" height="394" alt="image" src="https://github.com/user-attachments/assets/85341322-ef3d-494f-9989-88a617edf98f" />
<br>

If we then try to perform a ping coming from the WAN side, should be able to not recieve a reply back. on the image below, we are trying to ping a device from the 172.16.1.0/28 network.

<br>
<img width="342" height="56" alt="image" src="https://github.com/user-attachments/assets/9d9dec44-ac77-40ac-a459-5ef1468fc94a" />
<br>













