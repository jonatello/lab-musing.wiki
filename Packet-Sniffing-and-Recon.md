Packet sniffing tools, dsniff...stuff.

### Dsniff

Install the package

`pkg install dsniff`

Need to add an example using arpspoof/dnsspoof for MiTM situation...

### Nmap

Install the package

`pkg install nmap`

There are many commands and options you can run Nmap with, to get a list, run nmap with no flags

`nmap`

A useful command to probe open ports to determine service/version info against a single host or a subnet (CIDR notation can be used) is the -sV flag along with the -oN flag for normal output

`nmap -sV example.com -oN results.txt`

### Dirbuster

Install the package

`pkg install dirbuster`

Run dirbuster in headless mode (-H) with the supplied URL (-u) using one of the built-in wordlists (-l)

`dirbuster -H -u https://example.com -l /usr/local/share/java/dirbuster/directory-list-1.0.txt`

Unfortunately it looks like headless mode causes java.lang.NullPointerException and doesn't appear to work. Launching dirbuster with the GUI does seem to work normally.