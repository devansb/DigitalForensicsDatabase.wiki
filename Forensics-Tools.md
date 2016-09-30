The following is a list of tools accompanied by a description of what it does and how to use it. All of these tools are helpful when gathering digital forensics on a victim machine. 

**1. Netcat**

Netcat is a computer networking tool for reading from and writing to network connections using TCP or UDP.

Netcat is an important tool while collecting forensics from a victim machine. Netcat will allow you to send information from the victim machine to a forensics workstation. This is import when the integrity of the information is critical, such as a legal case or a federal crime. It is important as well that you don't load any programs onto the computer but instead create a .iso or mount a flash drive onto the machine. A great rule of thumb when collecting digital forensics is to never trust the victim machine and always use exterior tools to collect information.  

Usage includes:
This command should be run on the forensic workstation to open a listener

_ncat -v -l -p 2222 > textFile.txt_

This will write the output of the command run in the text file. The template for the command that is to be run on the victim computer is

_Command | (netcat executable) (IP address of forensic workstation) 2222_

**2. Netstat**

Netstat is a command-line network utility tool that displays network connections for TCP , routing tables, and a number of network interfaces.

Netstat is very useful tool that will help when analysing network connections, open ports, and internal routing tables. This is mandatory tool for the gatherer of forensic analysis due to the high amount of data that can be collected from this one tool.

Usage
There are lots of ways to use netstat and lots of modifications that can be added in order to modify the information gathered. Here are two modifications that can be used while collecting forensics:

netstat -rn: get internal routing tables
netstat -an: current network connections/open TCP and UDP ports

**3. Fport**

Identify unknown open ports and their associated applications.

Fport is a useful tool put out by foundstone.com. It allows us to see the open ports, process, Pid, and Path to the executable. Often times you can identify a malicious process by the Process name that appears from this tool. If the process name is unrecognisable then it is worth doing some research online for the objective that the process has.

Usage:
fport requires no arguments and can be run just by using the command:
_fport_
It will then give you all the information listed above.

**4. Pstools**

Pstools is a group of tools that are all used to collect different digital forensics data. These tools require no download and are able to be executed if the correct files are on the computer.

Pstools I would consider to eb another mandatory tool for a gatherer of forensics data. These tools will tell you things such as if there are still users logged on besides yourself, give you a list of running processes, give a list of running services and check for any open files that might be running an executable. This is an easy way to gather lots of information and close doors on possible points of entry for an attacker.

Usage:
The following is a list of command in order to run certain tools in Pstools:

_PsLoggedOn_ – returns user that are currently logged onto machine

_Pslist_ – lists the running procceses

_PsService_ – lists running services

_Psfile_ – checks for open files

**5. Wireshark**

Wireshark is an opensource packet analyser that will allow you to see the communication and packets that are being sent and received on the network.

Wireshark is important tool that can make sure that people aren't communicating using the network in order to make calls outward and cause further harm to the machine or the network. This is an easy to use tool that will help you understand the victim machines communication with the network and as you grow familiar with the machines natural communication then you can diagnose problems accordingly. 

Usage:
Wireshark is not a tool you can use over the command line. It is a program you should run on the forensic workstation that is bridged to the victim machine.



