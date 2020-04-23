# Useful Commands to DEMO

./main.py --domain kth.se --ns a.ns.kth.se b.ns.kth.se nic2.lth.se ns2.chalmers.se
All pass.

./main.py --domain kth.se --ns a.ns.kth.se b.ns.kth.se nic2.lth.se
Consistency between delegation and zone will fail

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

