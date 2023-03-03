Welcome to the HeadHunter wiki!

Hi everyone! This is just going to be a small project for me in my downtime, nothing too crazy. I'm going to use this page as a to-do page/roadmap so you guys know what's coming. A few features I'd like to add in the future are:

1. An advanced Windows payload

Currently I've laid the foundation for a lot more control on the GNU Linux payload. I'd like to do the same with the Windows payload as it will likely be the target for real _"penetration testers"_. The Unix socket library and winsock2 aren't that different. This one shouldn't be too difficult.

2. A file transfer command in the control session.
 
Currently once the victim device initiates a connection to the C2 server there is a foundation for other commands. I'd one of those commands to be a file transfer, as the only commands you can run right now is help and shell (just spawns a shell process and redirects ``stdin``, ``stdout``, and ``stderr``). The file transfer will hopefully be very useful and convenient and I've already got the code written for the functions in exfil.h.

3. A a child process that recursively runs the accept function

victim socket file descriptors will be stored into an integer array. This will also be relatively easy to do with the ``fork()`` function. This will make HeadHunter a true C2 server as it will be able to support a large array of connections.

4. Session switching

Once I have the victim file descriptors organized into a integer array, using the command session to switch between them will be as easy reorganizing the communication aspect of the server into an individual function. 

That's all I have for right now.

Happy Hacking, and remember...

"Hugs are more valuable than handshakes"
