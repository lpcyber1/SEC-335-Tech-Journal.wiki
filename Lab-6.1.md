**Commands:**

sudo cat /etc/shadow.txt

sudo cat /etc/passwd.txt

![image](https://github.com/lpcyber1/SEC-335-Tech-Journal/assets/90532149/2def484a-820a-44ea-aa21-b15a5159c28b)

sudo /usr/sbin/unshadow passwd.txt shadow.txt >> unshadowed.txt

sudo john --wordlist=rockyou.txt unshadowed.txt

sudo hashcat unshadowed.txt -o cracked.txt -w4 -a0 rockyou.txt

![image](https://github.com/lpcyber1/SEC-335-Tech-Journal/assets/90532149/2419ebd5-e9ac-456c-85bc-656a2b0da94e)

**Reflection:**

I had trouble with my syntax and not being patient enough with john and hashcat. I also needed to try the rockyou.txt file more and even shorten it down. That helped speed up the hash cracking. At first I wasn't running john or hashcat with sudo which I learned was hurting me. I think that you just have to be patient with the hash cracking tools as they take a really long time. I ran a hashcat crack for nearly 16 hours. 