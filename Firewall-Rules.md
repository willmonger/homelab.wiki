The following rules are a work in progress. I'm always fine tuning. Open to suggestions as I'm still learning. You'll notice redundant rules across the VLANs. In particular, the block for Management.

GEO blocking is enabled on all VLANs except the torrent and server VLANs.

Clients
![image](https://github.com/user-attachments/assets/53416444-c5a7-4a2a-842e-47caa1df40ad)

Guests
![image](https://github.com/user-attachments/assets/3dbfbc34-b6f6-45ce-b5e0-486df2dee50e)

Management
![image](https://github.com/user-attachments/assets/97bc9dc1-ee60-444c-be90-c2e0cc44e777)

Servers
![image](https://github.com/user-attachments/assets/fac9d5c5-6651-4d5f-95f8-f227ed7a050a)

Printers
![image](https://github.com/user-attachments/assets/d2b38b37-ab67-4394-8c8c-1f74f9dbdebd)

Restricted
- Lock down experimentation VLAN.

![image](https://github.com/user-attachments/assets/b6873e27-96d3-4219-b1eb-79b889227fe0)

Torrent
- Rule for SMB is for an isolated drive on the file server dedicated for torrents which can only be accessed by a particular AD account.

![image](https://github.com/user-attachments/assets/dd470c21-6dc8-4b2f-aaee-feba8e626788)

Site B Site-to-site Tunnel
- Only allowing connections to the domain controllers.
![image](https://github.com/user-attachments/assets/9c2bf193-c9de-4d31-a428-8f72aa69df16)



