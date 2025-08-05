## Network / PCAP Questions

### Name/hostname of a device?
1. Check in Wireshark > Statistics > Endpoints to try and pinpoint which IP address you're looking for
2. Filter for `nbns`, look for NAME QUERY, Release or Registration
3. Filter for `dhcp`, look in packet details Option (x) Host name > Host Name:
4. `http.request` and or `tls.handshake.type eq 1` to look for URLs
5. String search for Hostname or Host Name

### File in the network activity?
1. Use NetworkMiner to extract files, and inspect network traffic to link traffic to file.

### Finding usernames or hostnames in PCAPS?
1. https://unit42.paloaltonetworks.com/using-wireshark-identifying-hosts-and-users/


## RDP Questions

### When did a particular user RDP'd in?
1. Windows Logs > Security > Event ID 4624, logon type 10
2. Applications and Services Logs > Microsoft > Windows > TerminalServices-LocalSessionManager > Operational > Event ID 21
3. Applications and Services Logs > Microsoft > Windows > TerminalServices-*
4. Applications and Services Logs > Microsoft > Windows > RemoteDesktopServices-*