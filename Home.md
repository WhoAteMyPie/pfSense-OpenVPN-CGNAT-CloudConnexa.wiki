Enable pfSense OpenVPN tunnel behind CGNAT using CloudConnexa

Difficulty: 5/10, if you know how to use OpenVPN in pfSense and general network theory.

If you are a pfSense user, who was using the built-in OpenVPN to remote log into your home network or alike, then suddenly no longer because you switched ISP, or your ISP went to CGNAT (Carrier-Grade Network Address Translation) infrastructure, then this guide may help you get the VPN going again.

I am by no means a network expert, just an IT admin who has done a fair amount of basic network setups, and had in the past 'attempted' CCNA. Thus this setup may contain flaws that I am not aware of. Use at your own discretion!

The general approach is that we will need an external server that sits outside our home network, where going forward, will be the server that we will connect to, when we want to access our home network resources while away from home. This external server will act like a proxy/router that route traffic between our remote devices and our home router.

This implmentation will use CloudConnexa to act as the external server, we will establish a site-to-site VPN between the home router and CloudConnexa. Then on our remote devices, add/update our OpenVPN connection profile to connect to CloudConnexa. And done!

CloudConnexa is a cloud based network service. Instead of creating a VPS in AWS/Azure/Other, and installing OpenVPN and performing varies complicated configurations, CloudConnexa provides a fairly easy to use network service that you can connect directly to, and manage all the setup in their dashboard. Thus no VPS to manage or complicated OS configurations.

As of 2023.04.09, CloudConnexa service is free, likely only for personal use, and for 3 or less active connections.


***

### Summary

![image](https://user-images.githubusercontent.com/130278228/230764369-4c629122-c5be-4e84-b5db-c10a5221b8e1.png)

1. Create an CloudConnexa account.
2. Obtain site-to-site VPN configuration from CloudConnexa.
3. Establish site-to-site VPN connection from our home router to CloudConnexa.
4. Add new VPN connection profile to our mobile devices


***

### 1. Create an CloudConnexa account.

Go to [OpenVPN.net](https://openvpn.net/) , select Get started.

![image](https://user-images.githubusercontent.com/130278228/230764775-a7fd0c53-d2ac-4db2-83fe-954985757d99.png)

On the registration page, enter your desired details and Sign Up.

![image](https://user-images.githubusercontent.com/130278228/230764817-21429d97-acdc-4928-8693-3c8fc950d504.png)

On Where you like to go page, select CloudConnexa

![image](https://user-images.githubusercontent.com/130278228/230764883-71a07250-4a39-4e1a-bcfd-b24793e41c7e.png)

On Just a few more details page, enter your desired details and Continue.

![image](https://user-images.githubusercontent.com/130278228/230764937-3bdc9e30-20c9-4910-8897-8f4657c95291.png)

On Create your wide-area-private cloud (WPC) page, the name you enter here will be the name of the url/server that your mobile devices will connect to, click create when done.

![image](https://user-images.githubusercontent.com/130278228/230765018-9457a19f-ffc3-440d-9ed2-ab10a774d2c1.png)

You are now in CloudConnexa main dashboard, on the side bar, go to Networks > Networks, and you should land on Select Network Scenario page, as below.

Select Site-to-Site and Continue.

![image](https://user-images.githubusercontent.com/130278228/230765330-bda25fc5-916c-4976-8199-8d822fcb612f.png)

On Network Configuration page. Give this network-setup a name, totally up to you.

Under Add Connector, the name you give here will be name of the site-to-site VPN connection instance in CloudConnexa, not super critical but at least make some what self-explanatory. Now select a region that is closest to your home router. Click Next when done.

![image](https://user-images.githubusercontent.com/130278228/230765375-cec2ea4b-caa0-462a-95ec-714f5fe36f18.png)

On Deploy Network Connector page. In the drop down list, find _OpenVPN Compatible Router: pfSense_

Download the OVPN Profile file to your desktop. We will need to read the file content later.

Click on the _Read how to use .ovpn profile.._ This will contain a step by step guide, to creating a site-to-site OpenVPN connection from your home router to CloudConnexa. Read the caution notes below before continuing with the step by step guide. 

https://openvpn.net/cloud-docs/owner/routers/router-user-guides/using-cloudconnexa-profile-to-configure-pfsense.html

Once everything is all complete, jump back to this page and click on Next. 


***

## Caution

As of 2023.04.01, the default OVPN file you download will use **AES-256-CBC** Encryption Algorithm. When you are following the guide, the section where you need to set the **Encryption Algorithm**. Ensure you select **AES-256-CBC (256bit key, 128 bit block)** . The guide shows you to select AES-256-GCM, this is a mismatch to the encryption method in the OVPN file, thus will prevent the VPN connection from connecting successfully. 

Ensure on your pfSense router, under, Status > OpenVPN, the newly created VPN connection status is UP. If the status is DOWN, troubleshoot this and get the status UP before continuing to the next step. CloudConnexa will register your router's details even if the status is DOWN, but it will do you no good. 


***

Once you are on Configuring Routing from your site page, click Next

![image](https://user-images.githubusercontent.com/130278228/230766256-86e6059a-196d-4f2e-bfa4-239e31a03a2a.png)

On Add Application page. Im not sure how these details may relate to our setup, however, I have enter some random simple app name and domain name. Click Add when done, then click Next.

![image](https://user-images.githubusercontent.com/130278228/230766272-b9b168a7-4714-4285-ae6f-181313ad759a.png)

On Add Routes and IP Services. Under Add Route. This is important! This is the home network / ip you want to access remotely. Click Create when done. Then scroll all the way down to the end of the page and click Next.

![image](https://user-images.githubusercontent.com/130278228/230766346-90c5e30c-1bfe-4531-aee8-4bbc06da8d7e.png)

On Configure Access Group page, click Finish.

![image](https://user-images.githubusercontent.com/130278228/230766778-3c0ff286-9a33-4827-874f-db22233f2a2d.png)

### 4. Add new VPN connection profile to our mobile devices

On your mobile device. Launch OpenVPN app, click on the [+] symbol to add a new VPN profile.

Ensure you are under the URL section. Enter your CloudConnexa WPC name with the suffix .openvpn.com into the url section and click Next.

You will now be prompted to sign into CloudConnex. Enter your CloudConnex credential and continue with the login wizard.

Incase you need more guidance on this step. Log into CloudConnexa dashboard, go to Documentation > Get Connected

![image](https://user-images.githubusercontent.com/130278228/230768058-c88584b5-64cb-4699-bc68-9711100d105a.png)


Now for testing, turn off your wifi and ensure LTE data connection is enabled. Try VPN into your home router/network.

***

### Troubleshooting

With CloudConnex's guide on the site-to-site VPN in pfSense. I think there were a couple assumptions that have not been noted, or may not had been obvious for some.

a. You are setting up OpenVPN for the first time. Thus Port 1194 is free. If you have already setup OpenVPN in the past with some online tutorial, there is a good chance port 1194 is already used. Update your old VPN config to a different port, maybe 1195.

b. You have not mapped your old VPN connection to an interface. If you have previously mapped your old VPN to an interface in pfSense. You may need to update that interface to the new VPN connection.

c. If you have mapped the VPN connection to an interface. Chances are, you may also have some firewall rules for that interface. It may be worth well to double check those rules.

As noted earlier. As of 2023.04.01, the default OVPN profile you download from CloudConnexa, uses **AES-256-CBC** Encryption Algorithm, not AES-256-GCM as shown in the step by step guide. Thus your OpenVPN client configuration should match the Encryption Algorithm in the OVPN file.





