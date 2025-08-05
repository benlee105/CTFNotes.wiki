## ICS Questions

### What is HMI?
1. Human Machine Interface.
2. Think of a touch screen panel, or a machine with a keyboard/mouse that lets you control the ICS device.

### What is Modbus?
1. https://www.csimn.com/CSI_pages/Modbus101.html
- Look at `What is Modbus?` `Review of Modbus Function Codes`, `Review of Modbus Exception (error) Codes` sections

### What sort of ICS attacks are there?
1. https://www.securonix.com/wp-content/uploads/2021/09/RSAC_2019_Scada_Attack_Detection_101.pdf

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
  
- OR **Wireshark** > Display filter `modbus.regval_float or modbus.regval_int16 or modbus.regval_int32 or modbus.regval_uint16 or modbus.regval_uint32` then search Packet Details > String `####` based on what the question asked you.    

### Type of service or server running on ICS/HMI device?
- **NetworkMiner** > Expand IP address > Expand Host Details > Look for relevant information

### Remote graphical session used?
- **Wireshark** > Display filter `vnc or rdp`

### Tags constantly being read?
- **Wireshark** > Display filter `cip` or `cip.symbol` > Look at constantly repeating packets

### Which modbus address is being written to? 
- **Wireshark** > Display filter `modbus.func_code == 5 or modbus.func_code == 6 or modbus.func_code == 15 or modbus.func_code == 16` then search Packet Details > String > `Reference Number`

### What value is written via modbus?
- **Wireshark** > Display filter `modbus.func_code == 5 or modbus.func_code == 6 or modbus.func_code == 15 or modbus.func_code == 16`
- If Write Single Coil > Expand Modbus in packet pane > Look for Data
- If Write Multiple Coils > Expand Modbus in packet pane > Look for Bit xxxx : 
- **May need more testing for this, above info may be unreliable**

### Suspicious modbus writing activity?
- **Wireshark** > Display filter `modbus.func_code > 4`
- Modbus functions 5 and 6 are Write Single Coil and Write Single Register respectively
- Modbus functions 15 and 16 are Write Multiple Coils and Write Multiple Registers respectively
- [Modbus function codes](https://www.modbustools.com/modbus.html) 15 and 16 are [supposedly malicious](https://www.linkedin.com/pulse/10-modbus-filters-wiresharktshark-might-come-handy-dfir-mannerheim-c1yef)

### Other suspicious modbus activity?
- **Wireshark** > Display filter `modbus.exception != 0`
- Exceptions might reveal unusual activity, try to identify instructions sent and source IP sending instructions
- Based on [here](https://www.linkedin.com/pulse/10-modbus-filters-wiresharktshark-might-come-handy-dfir-mannerheim-c1yef)

### What class code was used to request all attributes?
- **Wireshark** > Display filter `cip.class`
- Look at packets with "Multiple Service Packet" > click on them > Look for Service Packet ## Class (0xXX) - Get Attributes All
- Answer is the (0xXX), where XX is a number

### Where else can I look for Wireshark filters regarding ICS devices
| Topic | URL |
| ------------- | ------------- |
| Modbus | https://www.wireshark.org/docs/dfref/m/modbus.html |
| Modbus TCP | https://www.wireshark.org/docs/dfref/m/mbtcp.html |
| Common Industrial Protocol (CIP) | https://www.wireshark.org/docs/dfref/c/cip.html |
| EtherNet/IP (Industrial Protocol) | https://www.wireshark.org/docs/dfref/e/enip.html |

### REM, RUN, PROG?
- https://control.com/technical-articles/plc-cpu-modes-explained-run-stop-and-program/
- REM = Remote Run, allow remote programming
- RUN = Run program, but restrict CPU to not allow online editing of the program
- STOP = Load program into CPU, but stop execution

### Purdue Model and Security solution implementation?
- Read the question CAREFULLY. Which exact device or scope they want to monitor? Then map to purdue model based on URLs below.
- https://www.fortinet.com/resources/cyberglossary/purdue-model
- https://www.sans.org/blog/introduction-to-ics-security-part-2
- https://www.sans.org/blog/introduction-to-ics-security-part-3
