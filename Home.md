# Welcome to the HeadHunter Project

## Description

HeadHunter is a XOR encrypted Command and Control Framework (C2) written in C. HeadHunter has the ability to generate binary Agents with the callback address, port number, and XOR encryption key specified at compile time. Binary Agents are available for GNU/Linux and Microsoft Windows 64- and 32-bit operating systems.

## Future goals

HeadHunter is far from finished, and while it has base functionality, with Agent session switching, XOR encrypted communications, and Agent generation options, I have big plans for this project.

Some of the features that I would like to implement are:

1. Unique XOR keys as UUID's for Agent communication - 
This will be useful for avoiding a single point of failure for the C2 infrastructure. Each Agent will have a different XOR key injected at compile time, and the server will hold an array of secret keys for each individual session. 

2. Allow login and authentication into the C2 infrastructure - 
Allowing multiple operators to access Agent sessions individual of each other.