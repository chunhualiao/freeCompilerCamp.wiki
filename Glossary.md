There are quite some new concepts and terms for beginners who want to understand more about this framework. We list them in this page
* Apache vs Nginx: the two most common open source web servers in the world. 
  * The Apache HTTP server was created in 1995. It is flexible and powerful. 
  * Nginx was released in 2004 as an answer to the C10K problem (handling ten thousand concurrent connections as a requirement for the modern web). It relies on an asynchronous, events-driven architecture to scale easily on minimal hardware with light-weight resource utilization. 
* HAProxy is free, open source software that provides a high availability load balancer and proxy server for TCP and HTTP-based applications that spreads requests across multiple servers. It is written in C and has a reputation for being fast and efficient. 
* [Jekyll](https://jekyllrb.com/):  Jekyll is a simple, extendable, static site generator. It accepts input text written in your favorite markup language and generate a corresponding static website. Throughout that process you can tweak how you want the site URLs to look, what data gets displayed in the layout, and more.
** GitHub Pages are powered by Jekyll: you write markdown text files. Jekyll generates a static website from them for you.

Overlay filesystem
* Overlayfs allows one, usually read-write, directory tree to be overlaid onto another, read-only directory tree. All modifications go to the upper, writable layer. This type of mechanism is most often used for live CDs but there is a wide variety of other uses.