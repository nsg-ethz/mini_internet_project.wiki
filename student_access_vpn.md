# Student access with VPN

As a first step you have to install the Wireguard client you are able to download [here](https://www.wireguard.com/install/).

After you have done that you can get your VPN tunnel config from the project webpage.

Log in with the username group<group-number>@ethz.ch and your group's password.

Once you are logged in you should see the following webpage.

<p align="center">
<img width="915" height="361" alt="image" src="https://github.com/user-attachments/assets/c40a7970-a8bc-45ae-8fd0-bee62d89f463" />
</p>

Now you can select any of the router names, add a peer and click to see the configuration.

<p align="center">
<img width="1305" height="669" alt="image" src="https://github.com/user-attachments/assets/57b02533-0456-4fae-a353-9867b50da096" />
</p>

If you try to connect a phone you can just scan the QR code within the wireguard client, else you will need to download the config file and then add it in your wireguard client.

After having added the tunnel, you can click on activate, and you should be good to go. Your device should now be able to reach devices within the mini-internet. Try to ping your routers to confirm. You will also find some statistics about your connection both in the wireguard client as well as on the webpage in case you need to debug things.

> :warning: Disclaimer the webpage can take up to 1 minute to update the connection statistics