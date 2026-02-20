# Nibbles---HTB

Pretty easy and straightfoward.

Nmap goes first:
┌──(spaz㉿kali)-[~/HTB/Nibbles]
└─$ sudo nmap -A nibbles.htb 
Starting Nmap 7.95 ( https://nmap.org ) at 2026-02-19 16:05 UTC
Nmap scan report for nibbles.htb (10.129.96.84)
Host is up (0.40s latency).
Not shown: 998 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 7.2p2 Ubuntu 4ubuntu2.2 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   2048 c4:f8:ad:e8:f8:04:77:de:cf:15:0d:63:0a:18:7e:49 (RSA)
|   256 22:8f:b1:97:bf:0f:17:08:fc:7e:2c:8f:e9:77:3a:48 (ECDSA)
|_  256 e6:ac:27:a3:b5:a9:f1:12:3c:34:a5:5d:5b:eb:3d:e9 (ED25519)
80/tcp open  http    Apache httpd 2.4.18 ((Ubuntu))
|_http-title: Site doesn't have a title (text/html).
|_http-server-header: Apache/2.4.18 (Ubuntu)
Device type: general purpose
Running: Linux 3.X|4.X
OS CPE: cpe:/o:linux:linux_kernel:3 cpe:/o:linux:linux_kernel:4
OS details: Linux 3.10 - 4.11, Linux 3.13 - 4.4
Network Distance: 2 hops
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE (using port 80/tcp)
HOP RTT       ADDRESS
1   230.68 ms 10.10.16.1
2   465.44 ms nibbles.htb (10.129.96.84)

OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 29.97 seconds

We can see here one website and ssh open. The website is pretty simple:
<img width="1334" height="271" alt="image" src="https://github.com/user-attachments/assets/1074bb29-f3a8-49f0-9a80-2a39fc88f8b2" />

We may be tempted to enumerate with ffuf or gobuster but let's keep it simple, first inspect the page:
<img width="1069" height="676" alt="image" src="https://github.com/user-attachments/assets/a479bf00-fdc3-4c4d-a136-c2c393c57c35" />

If we got o /nibbleblog we get another website that uses the CMS Nibbleblog:
<img width="1919" height="873" alt="image" src="https://github.com/user-attachments/assets/d556f7c1-a2fd-4ea3-a833-b4b5a5ad0571" />

Now yes, we can start enumerating with ffuf:
┌──(spaz㉿kali)-[~/HTB/Nibbles]
└─$ ffuf -w ../../SecLists/Discovery/Web-Content/quickhits.txt -u http://nibbles.htb/nibbleblog/FUZZ -t 100

        /'___\  /'___\           /'___\       
       /\ \__/ /\ \__/  __  __  /\ \__/       
       \ \ ,__\\ \ ,__\/\ \/\ \ \ \ ,__\      
        \ \ \_/ \ \ \_/\ \ \_\ \ \ \ \_/      
         \ \_\   \ \_\  \ \____/  \ \_\       
          \/_/    \/_/   \/___/    \/_/       

       v2.1.0-dev
________________________________________________

 :: Method           : GET
 :: URL              : http://nibbles.htb/nibbleblog/FUZZ
 :: Wordlist         : FUZZ: /home/spaz/SecLists/Discovery/Web-Content/quickhits.txt
 :: Follow redirects : false
 :: Calibration      : false
 :: Timeout          : 10
 :: Threads          : 100
 :: Matcher          : Response status: 200-299,301,302,307,401,403,405,500
________________________________________________

.ht_wsr.txt             [Status: 403, Size: 308, Words: 22, Lines: 12, Duration: 339ms]
.htaccess-marco         [Status: 403, Size: 312, Words: 22, Lines: 12, Duration: 237ms]
.htaccess-local         [Status: 403, Size: 312, Words: 22, Lines: 12, Duration: 237ms]
.htaccess-dev           [Status: 403, Size: 310, Words: 22, Lines: 12, Duration: 237ms]
.htaccess.bak           [Status: 403, Size: 310, Words: 22, Lines: 12, Duration: 237ms]
.htaccess.BAK           [Status: 403, Size: 310, Words: 22, Lines: 12, Duration: 237ms]
.htaccess               [Status: 403, Size: 306, Words: 22, Lines: 12, Duration: 321ms]
.hta                    [Status: 403, Size: 301, Words: 22, Lines: 12, Duration: 321ms]
.htaccess.sample        [Status: 403, Size: 313, Words: 22, Lines: 12, Duration: 239ms]
.htaccess.old           [Status: 403, Size: 310, Words: 22, Lines: 12, Duration: 342ms]
.htaccess.save          [Status: 403, Size: 311, Words: 22, Lines: 12, Duration: 238ms]
.htaccess.bak1          [Status: 403, Size: 311, Words: 22, Lines: 12, Duration: 342ms]
.htaccess.orig          [Status: 403, Size: 311, Words: 22, Lines: 12, Duration: 285ms]
.htaccessOLD            [Status: 403, Size: 309, Words: 22, Lines: 12, Duration: 239ms]
.htaccess.txt           [Status: 403, Size: 310, Words: 22, Lines: 12, Duration: 323ms]
.htaccess_sc            [Status: 403, Size: 309, Words: 22, Lines: 12, Duration: 240ms]
.htaccess_orig          [Status: 403, Size: 311, Words: 22, Lines: 12, Duration: 240ms]
.htaccessOLD2           [Status: 403, Size: 310, Words: 22, Lines: 12, Duration: 240ms]
.htaccessBAK            [Status: 403, Size: 309, Words: 22, Lines: 12, Duration: 241ms]
.htaccess_extra         [Status: 403, Size: 312, Words: 22, Lines: 12, Duration: 241ms]
.htgroup                [Status: 403, Size: 305, Words: 22, Lines: 12, Duration: 239ms]
.htaccess~              [Status: 403, Size: 307, Words: 22, Lines: 12, Duration: 344ms]
.htpasswd_test          [Status: 403, Size: 311, Words: 22, Lines: 12, Duration: 279ms]
.htpasswd-old           [Status: 403, Size: 310, Words: 22, Lines: 12, Duration: 279ms]
.htpasswd               [Status: 403, Size: 306, Words: 22, Lines: 12, Duration: 279ms]
.htusers                [Status: 403, Size: 305, Words: 22, Lines: 12, Duration: 243ms]
.htpasswds              [Status: 403, Size: 307, Words: 22, Lines: 12, Duration: 331ms]
admin/                  [Status: 200, Size: 2127, Words: 136, Lines: 23, Duration: 261ms]
admin.php               [Status: 200, Size: 1401, Words: 79, Lines: 27, Duration: 261ms]
admin/.htaccess         [Status: 403, Size: 312, Words: 22, Lines: 12, Duration: 261ms]
admin/js/tinymce/       [Status: 200, Size: 2008, Words: 124, Lines: 22, Duration: 245ms]
index.phps              [Status: 403, Size: 307, Words: 22, Lines: 12, Duration: 242ms]
install.php             [Status: 200, Size: 78, Words: 11, Lines: 1, Duration: 293ms]
LICENSE.txt             [Status: 200, Size: 35148, Words: 5836, Lines: 676, Duration: 247ms]
README                  [Status: 200, Size: 4628, Words: 589, Lines: 64, Duration: 266ms]
:: Progress: [2565/2565] :: Job [1/1] :: 332 req/sec :: Duration: [0:00:11] :: Errors: 0 ::

We found an admin login screen:
<img width="1902" height="655" alt="image" src="https://github.com/user-attachments/assets/1b83c661-8030-4d9a-a41a-4b5c6d19b9a5" />

And also a README file, lets GET it with wget:
wget http://nibble.htb/nibbleblog/README

The important thing is inside this we get a version for the CMS: 4.0.3
<img width="858" height="149" alt="image" src="https://github.com/user-attachments/assets/53c5028a-3353-45fd-91be-dabec00b9d43" />

Now that we know the version, we can google CVE's for it, it's also smart to look for PoC's in the same search. And we find this:
https://github.com/dix0nym/CVE-2015-6967

Clone it to your computer and check the README for instructions on how to use it:
<img width="1190" height="554" alt="image" src="https://github.com/user-attachments/assets/669c539e-ca45-4e13-bb5b-1930e4b5be15" />

Let's get a .php revshell from https://www.revshells.com/ and save it as shell.php. Don'd forget to open a netcat listener so you can get the shell back.

Then just let it rip:
<img width="1398" height="123" alt="image" src="https://github.com/user-attachments/assets/270397b1-454c-4e88-a992-7096801c802f" />

If everything went right you just got a fresh shell being listened by your netcat:
<img width="1248" height="177" alt="image" src="https://github.com/user-attachments/assets/cca3d412-793f-42e0-a97f-121ee4537f45" />

Congrats, we are nibbler, use this command to cat the user.txt
cat /home/nibbler/user.txt

PRIVESC

Ok first of all use sudo -l to know if anything can be run as superuser without password:

<img width="1256" height="103" alt="image" src="https://github.com/user-attachments/assets/f4cbbfeb-31c2-4f08-8b26-3ba4f07997f2" />

Yeah it seems this monitor.sh is game, let's navigate towards it.

<img width="758" height="233" alt="image" src="https://github.com/user-attachments/assets/af679685-a069-4fc4-b74f-7d0a27c8b2b1" />

And let's check the permissions on it:

<img width="689" height="102" alt="image" src="https://github.com/user-attachments/assets/8e7a4b55-b6d8-44a4-80d0-fcdb524c6bec" />

As you can see it's "-rwxrwxrwx" literally free for all to use as they see fit, so we ain't even going to bother reading it. Just remove it, create your own evil monitor.sh:

<img width="482" height="26" alt="image" src="https://github.com/user-attachments/assets/05853b64-5b77-48d3-aea7-2b82f7b4eea6" />

And chmod it:

<img width="225" height="33" alt="image" src="https://github.com/user-attachments/assets/be4d1bba-bc00-46be-892a-12944f278cff" />


And execute using the absolute path given by sudo -l:

<img width="506" height="61" alt="image" src="https://github.com/user-attachments/assets/dc47fbd8-6e52-4fc7-88de-304654ab3cf2" />

Bingo, we are root.















