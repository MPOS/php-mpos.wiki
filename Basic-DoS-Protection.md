# Before We Get Started

Firstly, <3 Ubuntu 12.04
You should be doing this at the end of your MPOS install.

Your going to install something else really amazing, Even with the defaults both of these programs will serve you well.

`sudo apt-get update`                                                                     
`sudo apt-get install denyhosts`                                                                                          
`sudo apt-get install fail2ban`

Leave the settings as default (Unless you've changed your SSH port or similar, Then you need to do some Googlin') but make sure both processes are running

`sudo service denyhosts restart`                                                                       
`sudo service fail2ban restart`

Both of these programs will deal with various Authentication Failures, and ban people appropriately.
You should research both of these, Because there are a lot of beneficial features.

# Basic DoS Protection With IPTables.

To cut a long story short, I've been doing recon on pools running MPOS using various methods, and it seems a lot of people skipped the part where you set up a firewall. The "Before we get started" just solved a few big problems for a lot of you. Anyway, I have compiled what i consider to be the "Absolute Minimums" that you should apply to IPTables. You can just blindly post the code block at the bottom into your terminal if you want to, But it will be missing a few rules, I recommend having a read, Don't just copy and paste.
                                                                                                            
_I'll try to be really brief when i explain what they do, That guide was already pretty long ;D_

## Rule 1: Limit New Connections To Something Sane.


`sudo iptables -A INPUT -p tcp --dport 80 -m state --state NEW -m limit --limit 50/minute --limit-burst 200 -j ACCEPT`

1. We are Adding an INPUT rule.
2. -p tcp --dport 80 = We are looking for TCP traffic over port 80
3. we are applying this to any new connections meeting the above conditions.
4. We then limit the amount of "packets" that can be sent to 200, And when that limit is reached, We limit further attempts to 50 "packets" (In essence, You speed up for no reason, We slow you down)
5. We _Jump_ to ACCEPT the packet and send it to its destination without further questioning.


## Rule 2: Limit Existing Connections To Something Sane.

`sudo iptables -A INPUT -m state --state RELATED,ESTABLISHED -m limit --limit 50/second --limit-burst 50 -j ACCEPT`

1. We are Adding an INPUT rule
2. This is going to apply to already established connections and their related connections.
3. We limit their requests to 50 packets a second (A "normal" person shouldn't need more then that)
4. Again we _Jump_ to ACCEPT those packets.


## Rule 3: Wow Lets Just Drop Anything We Don't Like The Look Of

`sudo iptables -A INPUT -i eth0 -p tcp -m tcp --tcp-flags FIN,SYN,RST,PSH,ACK,URG NONE -j DROP`
`sudo iptables -A INPUT -i eth0 -p tcp -m tcp --tcp-flags FIN,SYN FIN,SYN -j DROP`
`sudo iptables -A INPUT -i eth0 -p tcp -m tcp --tcp-flags SYN,RST SYN,RST -j DROP`
`sudo iptables -A INPUT -i eth0 -p tcp -m tcp --tcp-flags FIN,RST FIN,RST -j DROP`
`sudo iptables -A INPUT -i eth0 -p tcp -m tcp --tcp-flags FIN,ACK FIN -j DROP`
`sudo iptables -A INPUT -i eth0 -p tcp -m tcp --tcp-flags ACK,URG URG -j DROP`

There's "a-lot" going here, So i will sum it up by saying, We are dropping packets from lame script kiddies, and anything else that isn't complete or compliant. No self respecting firewall should be lacking these rules by default (Yet they all are) This _should protect_ you from lame flood attacks, well at least the ones not launched by "professionals"

## Rule 4: Come In Or Go away, Don't Knock On My Door.

`sudo iptables -N PORT_SCANNING`

`sudo iptables -A PORT_SCANNING -p tcp --tcp-flags SYN,ACK,FIN,RST RST -m limit --limit 1/s -j RETURN`

`sudo iptables -A PORT_SCANNING -j DROP`

We create a new chain to monitor PORT SCANNING attempts, And then DROP them all on their head if they flood us. You may want to also create a log file, But we won't do that because theirs quota considerations you need to make.

## Rule 5: For You LAND Lovers Argghh!(Local Area Network Denial)

`sudo iptables -A INPUT -s YOURSERVERIP/32 -j DROP`

This one isn't a copy and paste.
This will protect you from Spoofed IP's pretending to be you, Although this should be caught already by the above rules its better to be safe then DoS'd

## Rule 6: Ho-Ho-Ho, Wait.. Its Not Christmas.. (XMAS Packets)

`sudo iptables -A INPUT -p tcp --tcp-flags ALL FIN,PSH,URG -j DROP`

Basically, A really cool and easy way to kill a server, Is send a whole heap of packets at it with every single option, To avoid DoSing ourselves, We first specify we want to check all flags and then we make exceptions for the options that are "Mandatory" and then drop anything else we deem suspect.

## Rule 7: OMG The Servers Seeing Blue (Smurf Attacks)

`sudo iptables -A INPUT -p icmp -m limit --limit 2/second --limit-burst 2 -j ACCEPT`

OR IF YOUR NOT USING IT, DROP IT _I'll let you decide which one is right_
You also have the option of specifying _what types_ of ICMP packets you want to drop, But you can read about that somewhere.

`sudo iptables -A INPUT -p icmp -j DROP`

First, Go read about what ICMP is. Then scratch your head about its legitimate existence.
Anyway, What this rule does is limits the requests to what is still a a pretty high level of 1 every 2 seconds. You don't want your server to be spammed with these.

## Rule 8: The More Advanced SYN Filter (Mod of top rule)

Open, So you managed to get around the malformed packet filter, Good for you.

`sudo iptables -A INPUT -p tcp -m state --state NEW -m limit --limit 2/second --limit-burst 2 -j ACCEPT`

If your having real problems with SYN floods, Then you can use this to SEVERELY limit new connections.
If you already added the rule at the top you need to run this before you add the above rule:

`sudo iptables -D INPUT -p tcp --dport 80 -m state --state NEW -m limit --limit 50/minute --limit-burst 200 -j ACCEPT`

## Rule 9: NO UDP EXCEPT DNS - UDP CAN GO CLIMB A TREE

`sudo iptables -A INPUT -p udp --sport 53 -j ACCEPT`                                 
`sudo iptables -A INPUT -p udp --dport 53 -j ACCEPT`                                   
`sudo iptables -A OUTPUT -p udp --sport 53 -j ACCEPT`                                       
`sudo iptables -A OUTPUT -p udp --dport 53 -j ACCEPT`                                        
`sudo iptables -A INPUT -p udp -j DROP`                                   
`sudo iptables -A OUTPUT -p udp -j DROP`                           

By now you should be catching on and be able to see that this will only let UDP traffic go to your DNS Server, And we just black hole anything else. You can further lock this down by changing some BIND settings (Not covered here)

# Other Considerations

1. You might consider installing APF firewall.
2. You might consider installing (D)DosDeflate.
3. You probably (you do) want to drop everything your not using. (research)
4. This is NOT the end of your IP Tables adventure, This is just to wake you up to the idea.


# TL;DR I Just Want To Copy And Paste.

Please note, There are rules missing that require actual reading.

`sudo iptables -A INPUT -p tcp --dport 80 -m state --state NEW -m limit --limit 50/minute --limit-burst 200 -j ACCEPT`
`sudo iptables -A INPUT -m state --state RELATED,ESTABLISHED -m limit --limit 50/second --limit-burst 50 -j ACCEPT`
`sudo  iptables -A INPUT -i eth0 -p tcp -m tcp --tcp-flags FIN,SYN,RST,PSH,ACK,URG NONE -j DROP`
`sudo  iptables -A INPUT -i eth0 -p tcp -m tcp --tcp-flags FIN,SYN FIN,SYN -j DROP`
`sudo  iptables -A INPUT -i eth0 -p tcp -m tcp --tcp-flags SYN,RST SYN,RST -j DROP`
`sudo  iptables -A INPUT -i eth0 -p tcp -m tcp --tcp-flags FIN,RST FIN,RST -j DROP`
`sudo  iptables -A INPUT -i eth0 -p tcp -m tcp --tcp-flags FIN,ACK FIN -j DROP`
`sudo  iptables -A INPUT -i eth0 -p tcp -m tcp --tcp-flags ACK,URG URG -j DROP`
`sudo  iptables -A PORT_SCANNING -p tcp --tcp-flags SYN,ACK,FIN,RST RST -m limit --limit 1/s -j RETURN`                 
`sudo  iptables -A PORT-SCANNING -j DROP`

### READ THIS
DO NOT TRY TO LIMIT stratum+tcp, You will CRASH your firewall.

We haven't bothered with OUTPUT chains because you shouldn't be running programs you don't trust, And with that said, If you think your infected best practice is to flash a back up or start again and get it right.

want a server set up? you can contact me @samuel-christison@hotmail.com@ 
(Remove the leading and ending @)
There are plenty more rules even a basic server should have.

I also do custom setups for servers that want to hide behind cloud flare effectively.

### Check its working

You can check how effective your rules are by running the following command:
`iptables --list --verbose`

You want to look at the `pkts` and `bytes` columns, 
This will show you how much traffic each rule has evaluated successfully.

Example: (From Time of Posting)                                                                          
`K,URG/NONE`                                                                                       
`pkts  bytes`                                                                                        
`18307  2900K DROP`
 
If i helped you mitigate a DoS attack, Send me a prize: **fad0d5602884e23fd9a044ab1870fdb6dc2c5ac4** (Cryptsy Trade Key)