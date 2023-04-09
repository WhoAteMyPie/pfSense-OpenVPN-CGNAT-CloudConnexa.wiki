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


