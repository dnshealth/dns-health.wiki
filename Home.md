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
    * Numbers 0 to 9\\
    * Hyphen ‘-’
  * Must not end or start with hyphen
  * No double hyphens though, except with internationalised domains like xn--4caa7c.com which corresponds to äöä.com
