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


## ICS Questions

### What is HMI?
1. Human Machine Interface.
2. Think of a touch screen panel, or a machine with a keyboard/mouse that lets you control the ICS device.

### Product Name of ICS/HMI device in packet capture?  
- **Wireshark** > Display filter `enip.lir.prodcode` then search Packet Details > String > `Product Name`    
    
- **NetworkMiner** > Expand IP address > Expand Host Details > See CIP Product Name    
<img width="613" height="322" alt="image" src="https://github.com/user-attachments/assets/d2fdfbcc-963b-4d66-b82a-93ffef826d39" />


### Product Code of device in packet capture?
- **Wireshark** > Display filter `enip.lir.prodcode` then search Packet Details > String > `Product Code`    
  
- **NetworkMiner** could not find Product Code.
  
### Vendor ID of device in packet capture?
- **Wireshark** > Display filter `enip.lir.vendor`
- **NetworkMiner** > Expand IP address > Expand Host Details > See CIP Vendor
<img width="613" height="322" alt="image" src="https://github.com/user-attachments/assets/5a07f4e8-1036-4262-a863-2cbdada4e652" />

### Value in Holding Register ####?
- **Wireshark** > Display filter `modbus` then search Packet Details > String > `Register` > Spam search until you get a list of Registers that show you the value inside it.    
  
- Alternative method is **Wireshark** > Display filter `modbus.regval_float or modbus.regval_int16 or modbus.regval_int32 or modbus.regval_uint16 or modbus.regval_uint32` then search Packet Details > String `####` based on what the question asked you.    

### What type of service or server is running on an ICS/HMI device?
- **NetworkMiner** > Expand IP address > Expand Host Details > Look for relevant information

## RDP Questions

### When did a particular user RDP'd in?
1. Windows Logs > Security > Event ID 4624, logon type 10
2. Applications and Services Logs > Microsoft > Windows > TerminalServices-LocalSessionManager > Operational > Event ID 21
3. Applications and Services Logs > Microsoft > Windows > TerminalServices-*
4. Applications and Services Logs > Microsoft > Windows > RemoteDesktopServices-*