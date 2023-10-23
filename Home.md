# Welcome to the HeadHunter Project

## Description

HeadHunter is a XOR encrypted Command and Control Framework (C2) written in C. HeadHunter has the ability to generate binary Agents with the callback address, port number, and XOR encryption key specified at compile time. Binary Agents are available for GNU/Linux and Microsoft Windows 64- and 32-bit operating systems. The operator of the HeadHunter C2 server can use the server control session to switch between Agent control sessions and remotely execute commands through the Agent.

## Future goals

HeadHunter is far from finished, and while it has base functionality, with Agent session switching, XOR encrypted communications, and Agent generation options, I have big plans for this project.

Some of the features that I would like to implement are:

1. Beaconing for both Agents. - 
Beaconing is very useful for determining the status of active agents on a system. The plan is to incorporate a separate `beacon_recv` thread on the server, that receives Agent beacons, and if the Agent does not respond to the server a status identifier on the `show sessions` command will indicate `Unactive`. If the Agent calls back periodically, the status indicator will display `Active`.

2. Unique XOR keys as UUID's for Agent communication - 
This will be useful for avoiding a single point of failure for the C2 infrastructure. Each Agent will have a different XOR key injected at compile time, and the server will hold an array of secret keys for each individual session. 

3. Allow login and authentication into the C2 infrastructure - 
Allowing multiple operators to access Agent sessions individual of each other.