# What is the purpose of doc.MD?
A large oversight I had when initially creating the homelab was the idea of a monolithic compose file to handle every single service, and it's shortcomings I've personally ran into. 
This is not to say that a monolithic compose file doesnt work well, but instead a personal anecdote of how I've attempted to fix some of the issues with running 20+ services on a homelab. 
Let's take for example one of the most common commands to run on a homelab.
 `docker ps` 
At the beginning of a homelab's life. I've realized that this command is incredibly helpful but the more services you include the greather the clutter you have on the machine. Now to say that this is docker ps's fault is not what I'm implying, rather it's on the developer or owner of the homelab to realize the shortcomings of when to switch to multiple compose files and it seems I've learned this the hard way.
For example, at this point in time before even finishing the writing of the document I'm trying to figure out how I'd change the structure of the compose files to make it easier for others who potentially may access the homelab understand the structure. For example, I think the software engineering idea of creating low coupling and high cohesion modules can apply very well here. Rather than having a gigantic monolithic compose files that contains 15+ unrelated services I'll break it down into multiple seperate cohesive compose files. Hindsight is honestly 20/20 here. :P 

