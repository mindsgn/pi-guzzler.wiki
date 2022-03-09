## 1. Install the DNS forwarder

A DNS forwarder accepts DNS requests from clients and forwards them to real name servers, for example; 8.8.8.8 for Google. This, in turn, prevents DNS leaks when clients are utilizing the Pi as a router or gateway. We will use dnsmasq as our DNS forwarder for this project:

```
    sudo apt-get install -y dnsmasq
```

## 2. Edit /etc/dnsmasq.conf file

```
    sudo nano /etc/dnsmasq.conf
```
1. Uncomment ‘domain-needed’
2. Uncomment ‘bogus-priv’
3. Uncomment the ‘interface’ setting, set it to the name of your gateway interface, e.g. "eth0"
4. Uncomment the resolv-file setting, change it to:
```
resolv-file=/etc/dnsmasq-resolv.conf 
```
4. Save the file. To continue with the changes, restart the dnsmasq service. 

```
    sudo service dnsmasq restart
```

## 3. Install OpenVPN:

```
    sudo apt-get install -y openvpn
```

## 4. Create openVPN and Download Configuration files

1. create openvpn folder
```
    mkdir ~/openvpn && cd ~/openvpn
```

2. download configuration files and unzip files
```
    wget https://d32d3g1fvkpl8y.cloudfront.net/heartbleed/linux/linux-files.zip

    unzip linux-files.zip

    sudo cp ~/openvpn/linux-files/OpenVPN_Config_Files/UDP/Wdc.key /etc/openvpn

    sudo cp ~/openvpn/linux-files/OpenVPN_Config_Files/UDP/ca.crt /etc/openvpn
```

## 5. Create auth logins

```
    sudo nano /etc/openvpn/auth.txt

    sudo chmod 600 /etc/openvpn/auth.txt
```

## 6. Create the file 

```
    sudo nano /etc/openvpn/server.conf
```

add the following:

```
    client
    dev tun0
    proto udp
    remote us-siliconvalley.privacy.network 1198
    resolv-retry infinite
    keepalive 10 60
    nobind
    persist-key
    redirect-gateway
    cipher aes-128-cbc
    auth sha1
    tls-client
    remote-cert-tls server
    auth-user-pass auth.txt
    auth-retry nointeract
    pull-filter ignore "auth-token"
    comp-lzo
    verb 1
    reneg-sec 0
    crl-verify crl.rsa.2048.pem
    ca ca.rsa.2048.crt
    management 0.0.0.0 7505
    script-security 2
    up "/etc/openvpn/client/change_dns.sh up"
    down "/etc/openvpn/client/change_dns.sh down"
```

```
    sudo chown   www-data:www-data /etc/openvpn/server.conf
```

## 7. Now restart the openvpn service:

```
    sudo service openvpn restart
```

## 9. Copy the DNS update script:

```
sudo cp vpn_client_gateway/application/scripts/change_dns.sh /etc/openvpn/client/change_dns.sh
```

## 8. install iptables-persistent:

```
sudo apt-get install -y iptables-persistent
```

While the installation is being done, the program will ask you to save the current iptables rules (ipV4 and ipV6). You should acknowledge both prompts and the iptables rules will be saved and re-loaded at boot time.