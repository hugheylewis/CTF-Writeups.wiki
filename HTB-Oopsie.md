# HTB - Oopsie
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;![image](https://user-images.githubusercontent.com/103709866/183295446-e141a079-293f-4041-a581-d5bf088e21d8.png)
***
This box may be marked as 'Very Easy', however if you do not have a fundamental understanding of SUID permissions or cookie tampering, it can seem difficult to tackle.
1. As always, we start with an `nmap` scan. I opted to scan all ports in range without having to disable ping. While this was running, I opened the IP in a browser to see if a web server was running, and if so, begin enumerating the subdomains and directories it while `nmap` was running

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;![image](https://user-images.githubusercontent.com/103709866/183295787-72d83628-f155-447c-8074-c85319bea19b.png)
   <br>&emsp;&emsp;&emsp;a. Our scan confirmed that port `22` was open, most likely utilizing `ssh` traffic, as well as a web server on port `80` running `Apache httpd 2.4.29`
<br><br><br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;![image](https://user-images.githubusercontent.com/103709866/183295829-a57bce99-9915-4f80-aa6d-8d9a84c3b0b1.png)
<br>&emsp;&emsp;&emsp;b. Firefox brings us to a webpage for an automotive company with non-functioning links.<br><br>
Let's use `Wappalyzer` to discover what languages and frameworks the webpage and server are utilizing.<br>
&emsp;&emsp;&emsp;a. If you don't have the `Wappalyzer` plugin already installed in Firefox, it can be accessed [here](https://addons.mozilla.org/en-US/firefox/addon/wappalyzer/).<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;![image](https://user-images.githubusercontent.com/103709866/183298393-ef10145d-e7b5-4332-81fb-38f061453d4a.png)<br>
&emsp;&emsp;&emsp;a. Wappalyzer has gleaned some important information, such as the backend language used (PHP), the operating system (Ubuntu), etc.
<br>2. From here, we should enumerate any subdomains or directory paths if we haven't already started
<br><br><br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;![image](https://user-images.githubusercontent.com/103709866/183296272-d92f1b56-6836-44f3-9758-8589ce1a0460.png)<br>
&emsp;&emsp;&emsp;a. The most notable directory found during our `gobuster` enumerations is the **/uploads** directory, which returns a 403 Forbidden error.<br>
3. Lets use `Burp Suite` to spider the web app and find any other pages<br>
&emsp;&emsp;&emsp;a. If using FoxyProxy with Firefox (which I personally prefer), ensure you turn your browser proxy on<br>
&emsp;&emsp;&emsp;b. Start a new Burp Suite project with default settings. From here, we'll filter out any redundant traffic <br>
&emsp;&emsp;&emsp;c. Go to `Target` > `Scope` > `Include in scope` and `Add` the target IP address. In the pop-up menu, select **Yes** to prevent Burp Suite from logging out-of-scope items <br>
&emsp;&emsp;&emsp;d. Last, navigate to `Proxy` > `Options` > `Intercept Client Request` and check the box next to `And URL is in target scope`<br>
&emsp;&emsp;&emsp;e. Now, reloading the web page should present an HTTP capture within the `Proxy` > `Intercept` tab. `Forward` the request, then navigate to `Target` > `Site map`
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;i. The `Spider` functionality has been replaced with Site Map. Online documentation still references the use of Burp Suite Spider, so ensure you are using this &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;new tab for crawling web pages<br><br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;![image](https://user-images.githubusercontent.com/103709866/183297090-2d629527-19a5-4e79-b0d1-a0bba7d53158.png)<br>
&emsp;&emsp;&emsp;f. Mapped for us is a new directory: `/cdn-cgi/login`. We'll use this potentially gain an initial foothold<br><br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;![image](https://user-images.githubusercontent.com/103709866/183297163-6cfa588d-6f9a-4157-81d5-121060db63da.png)<br><br>
We reach a login page, and although we have yet to uncover any credentials, we have the option to login as guest. Doing so gives us more features in the navigation bar<br>
Bouncing around between pages, take notice of the URL of the Account page: `http://{TARGET_IP}/cdn-cgi/login/admin.php?content=accounts&id=2`<br>
The `id=2` variable can be altered to find an information disclosure vulnerability. Changing the value of `id` to 1 gives us the ID of the `admin` account. <br>
After trying values up to 35, I uncovered the following usernames and IDs:<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;![image](https://user-images.githubusercontent.com/103709866/183298238-fbfe3ceb-d99e-41cc-b0d5-e9f8a568cfba.png)<br>
We'll be using the `super admin`'s ID for the `/uploads` directory we found before. Many Linux distros geared towards penetration - such as Parrot and Kali - have the `webshells` directory downloaded under `/usr/share/webshells`. We'll be uploading the `php-reverse-shell.php` file <br>
&emsp;&emsp;&emsp;a. In the `php` subdirectory, open the `php-reverse-shell.php` file in your preferred text editor.<br>
&emsp;&emsp;&emsp;b. Starting around lines 49 and 50, change the `$ip` variable to your attack box IP, and the `$port` variable to an open port on your attack box<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;![image](https://user-images.githubusercontent.com/103709866/183298657-669d0a06-e463-4a89-aebd-a6a795594ac5.png)<br>
&emsp;&emsp;&emsp;c. Back in the web browser on the `Uploads` page, we'll need to change the current cookie, as only super admins can uploads files<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;i. Right-click on the web page > `Inspect (Q)` > `Storage` > `Cookies` > `http://{TARGET_IP}`<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;ii. Change the value of `role` to `super-admin` and the value of `user` to the ID we enumerated before.<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;![image](https://user-images.githubusercontent.com/103709866/183298938-40119915-c020-4a34-92e8-ae39a8524d3a.png)<br>
&emsp;&emsp;&emsp;c. Reloading the page with that cookie set grants us access to upload files. Since `Wappalyzer` indicated that the server was using PHP, we'll upload that PHP shell now.<br>
&emsp;&emsp;&emsp;d. Before triggering the payload, start a `netcat` listener on your attack box. Be sure to use the port number specified in the `php-reverse-shell` file. <br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;!![image](https://user-images.githubusercontent.com/103709866/183299562-3eff2f43-b674-47eb-ac28-24c7e81525a0.png)

&emsp;&emsp;&emsp;e. Now, trigger the payload by navigating to the file URL: `http://{TARGET_IP}/uploads/php-reverse-shell.php`. Back in your `netcat` terminal, you should have an established foothold<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;![image](https://user-images.githubusercontent.com/103709866/183299701-bc2e9831-724f-4eba-80a1-6ba516fad397.png)<br>
4. Before proceeding, lets upgrade our shell to a fully interactive TTY: `python3 -c 'import pty;pty.spawn("/bin/bash")'`<br>
&emsp;&emsp;&emsp;a. Navigating the file system, there are a lot of places we cannot access, such as files within `/root`. However, within the `/home` directory, we can access the user `robert`'s files, including the flag for the unprivileged user account<br>
&emsp;&emsp;&emsp;b. Since we're on a web server, we should poke around the `/var/www/html` directory, as this is the default root folder. The first folder, `/cdn-cgi/`, has a subdirectory called `login`. Lets `cat` each file to glean potential login information <br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;![image](https://user-images.githubusercontent.com/103709866/183305027-a376cd22-01ac-4d82-b674-c28423ceac32.png)<br>
Above, we've located credentials to access a SQL database. We can either try to login to the database, or check if the credentials are being reused.<br>
&emsp;&emsp;&emsp;b. First, let's check the contents of `/etc/passwd` to list the users who've logged into this web server<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;![image](https://user-images.githubusercontent.com/103709866/183305208-656dc5ce-83fa-43f1-9a91-f12efbb0de9d.png)<br>
We see that robert has logged into this machine, so lets `su` to robert and see if his database credentials work<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;![image](https://user-images.githubusercontent.com/103709866/183305261-bf4bd8de-1a3a-4a41-8a4c-5748fea7b35a.png)<br>
Success! Robert's reused credentials work, however you'll quickly noticed that robert does not have elevated privileges either.<br>
&emsp;&emsp;&emsp;c. Trying to `sudo` with robert will present us with the error message that "user robert may not run sudo on oopsie"<br>
&emsp;&emsp;&emsp;d. Entering `id` into the terminal shows the groups that robert is a member of, and the only one of interest is the group _bugtracker_<br>Using the command `find / -group bugtracker 2>/dev/null` will show a list of executables owned by that group<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;![image](https://user-images.githubusercontent.com/103709866/183305687-03828923-77d8-4aff-ac39-5a4c2550b4ce.png)<br>
We'll enumerate this file further to see what the permissions of the file are<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;![image](https://user-images.githubusercontent.com/103709866/183305730-e085785f-ff19-4885-bfb1-be6ad63ad1ed.png)<br>
There is a Set Owner User ID, or SUID, on the file. RedHat documentation explains that "A file with SUID always executes as the user who owns the
file, regardless of the user passing the command." This means we can potentially exploit the ownership of the file.<br>
&emsp;&emsp;&emsp;e. Let's execute the file to see what it does<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;![image](https://user-images.githubusercontent.com/103709866/183305859-04bddc09-f4f7-434c-8052-0f96b1407bd6.png)<br>
The executable is expecting the name of a file from the user, which it is reading using the Linux `cat` command. However, because it does not specify what directory `cat` is being executed from, we can potentially create our own malicious `cat` program to exploit this executable.<br>
&emsp;&emsp;&emsp;f. Trying different locations in the file system, robert is able to access and create files in the `/tmp` directory. Let's create a file called `cat` and add the following: &emsp;&emsp;&emsp;`/bin/sh`<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;i. The goal of this is to launch a system shell (`/bin/sh`) with root privileges. Be sure to make the file executable with `chmod +x cat`<br>
&emsp;&emsp;&emsp;g. We'll need to add the `/tmp` directory to the system `PATH` environmental variable, so that it knows where to look for the executable `cat` file<br>
&emsp;&emsp;&emsp;`export PATH=/tmp:$PATH`<br>
&emsp;&emsp;&emsp;h. Execute the bugtracker program from the `/tmp` directory and enter another value, or simply press enter<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;![image](https://user-images.githubusercontent.com/103709866/183306382-47473c63-055f-4333-aad0-faf72c394b7a.png)<br>
We now have root privileges and can grab the flag from the `/root` directory 








