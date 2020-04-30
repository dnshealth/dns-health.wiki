# Project
DNSHealth is a tool designed to verify the compliance of a DNS server and a DNS zone contained within to the specifications specified in the [IANA nameserver technical standard](https://www.iana.org/help/nameserver-requirements). The tool will check if the zone for a domain name has been correctly set up at the specified nameservers. Based on this information, the user can determine if a domain is ready to be delegated to those nameservers. The tool is planned to have a web interface for anyone to use as well as an REST API.

It's very useful if you have purchased a domain name and wish to take it into use by pointing it to nameservers. Using the tool you can see if the nameservers are working correctly.

This is an external project done together with [NordName](https://nordname.com). NordName plans to use the tool to check the technical compliance of the nameservers when a customer wants to change the nameservers on a domain. The command line tool can already be used for this purpose as it can output results in JSON format, which can be read by another program.

# Useful Commands to DEMO

`./main.py --domain kth.se --ns a.ns.kth.se b.ns.kth.se nic2.lth.se ns2.chalmers.se`
All pass.

`./main.py --domain kth.se --ns a.ns.kth.se b.ns.kth.se nic2.lth.se`
_Consistency between delegation and zone_ will fail, because the NS servers listed will return ns2.chalmers.se which was not in user input.

`./main.py --domain google.se --ns a.ns.kth.se b.ns.kth.se nic2.lth.se ns2.chalmers.se`
_answer authoritatively_ and _Consistency between delegation and zone_ will fail, because the listed nameservers are not set up to serve requests about google.se

`./main.py --domain kth.se --ns a.ns.kth.se a.ns.kth.se`
_Unique Nameservers_ will fail, because only one unique nameserver was entered (2 is minimum). _Network diversity_ will fail for the same reason.
_Consistency between delegation and zone_ fails, because a.ns.kth.se thinks kth.se should have 3 other NS servers and they are not in user input.

More demo commands coming


# Features explanation:

## Valid_hostname.py
* This feature checks if the given hostname and list of nameservers is valid:
  * Not longer than 255 characters
  * Contains only:
    * ASCII characters a to z
    * Numbers 0 to 9
    * Hyphen ‘-’
  * Must not end or start with hyphen
  * No double hyphens though, except with internationalised domains like xn--4caa7c.com which corresponds to äöä.com

## network_diversity.py
* This feature checks if the network of nameservers is diverse:
  * The nameservers are located in at least 2 different Autonomous Systems (at least 2 different ASN between all nameservers) for redundancy purposes

## consistent_authoritative_nameservers.py
* This feature checks if there is consistency between nameservers:
  * NS record in given nameservers is the same
  * SOA record in given nameservers is the same

## consistent_delegation_zone.py
* This feature checks if there is consistency between delegation and zone:
  * NS records in each nameserver are equal to the list of nameservers given by the user

## prohibited_networks.py
* This feature checks if the NS server IP is global or if it falls in the “restricted” categories specified on the IANA web page. 
  * The “restricted” IPs include:
Private IPs (examples - 127.0.0.1, 192.168.0.0/24) 
    * IPs used for multicasting 
    * IPs used for loopbacks
    * Depreciated IPs form the range (192.00.99.0/24)
    * Shared IP addresses from the range (100.64.0.0/10)
* The check is done by querying a NS and extracting the IP corresponding to that NS. After that the NS IP is compared against two hard coded IP ranges (because special IP ranges) and IP ranges provided by the “ipaddress” library 

## same_source_address.py
* This feature makes a dns query to name servers and checks if they contain the same source IP address as the destination IP address of the initial query.
  * If the dns query response came from an unexpected address then the check will fail.

## truncref.py
* Checks if the server supports single non-EDNS0 UDP DNS packet (512 bytes) responses.
  * Old clients might not support EDNS0
* If authoritative name servers have the same TLD as their parent zone, check if there is at least one glue record of type “A” in the additional section of the DNS response(It gives the IP address for one of the authoritative name servers)
* If they do not have the same TLD as their parent zone, the previous check is skipped

## Endpoints of the REST Api
Endpoints take the HTTP GET and POST requests made by the client. The API server then internally routes these requests, calls functions and, if there’s a request body, passes that on for handling. 
The query received from the front end is parsed and then the checks are run using the given domain and nameservers. The results and details are compiled and then returned in a dictionary in python with a HTTP 200 code. This dictionary gets automatically converted to a JSON object.

## Anti-CSRF tokens
A CSRF attack is performed by sending a malicious HTTP request from an attackers website to another website's web server using the victims browser which is logged in an account. To combat this we are using tokens that are given to the clients browser as they enter our website. This dispensed token is also saved in a database and the token is validated by comparing the users token to the tokens in the database when the user makes a POST request (uses our websites features). Thus only users who have entered our site can use it. 

## Rate-limiting
In order to preserve a stable and “acceptable” number of requests per user, we used a token authentication technique, where we could send a unique token to every user as an identification tool, so every time he is performing a request in a certain time range, if he exceeds the number of requests in this amount of time, he will not be able to execute a query. This is due to unload the traffic from a possible bot attack and gives a more secure and robust structure on the server side of the application. In order to be more accurate in our comparisons with real time data, we decided to go with a timestamp feature, where we update the timestamp of a token every time there is a request from the client who owns the token, and if it queries more than 2 requests within 5 seconds, then it would be blocked. 