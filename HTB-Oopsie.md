![image](https://user-images.githubusercontent.com/103709866/183295446-e141a079-293f-4041-a581-d5bf088e21d8.png)
***
This box may be marked as 'Very Easy', however if you do not have a fundamental understanding of SUID permissions, it can seem difficult to tackle.
1. As always, we start with an `nmap` scan. I opted to scan all ports in range without having to disable ping. While this was running, I opened the IP in a browser to see if a web server was running, and if so, begin enumerating the subdomains and directories it while `nmap` was running

![image](https://user-images.githubusercontent.com/103709866/183295787-72d83628-f155-447c-8074-c85319bea19b.png)
   <br>&emsp;&emsp;&emsp;a. Our scan confirmed that port `22` was open, most likely utilizing `ssh` traffic, as well as a web server on port `80` running `Apache httpd 2.4.29`

***
![image](https://user-images.githubusercontent.com/103709866/183295829-a57bce99-9915-4f80-aa6d-8d9a84c3b0b1.png)
<br>&emsp;&emsp;&emsp;b. Firefox brings us to a webpage for an automotive company with non-functioning links. From here, we should enumerate any subdomains or directory paths if we haven't already started

