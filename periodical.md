Login as a root user 
1) Then create one user TIFACyournameone. 
2) Create a root-owned file Fib.txt at locations 
a. /var/www/vusers/TIFACyournameone 
b. /var/www/vusers
3) Write a setuid program (Fib.c) that will try to print the Fibonacci series for any given 
input number into a root-owned file Fib.txt. But printing is allowed only inside 
/var/www/vusers/TIFACyournameone/Fib.txt not in /var/www/vusers/Fib.txt.


output:
![image](https://github.com/archie-archana/systemsecurity/assets/140914702/a463e94e-deeb-4950-9a31-36590c4cb605)


Log in as TIFACyournameone 
4) Run the executable Fib and provide a Proof of Concept (POC) for Step 3. 

![image](https://github.com/archie-archana/systemsecurity/assets/140914702/e6e1432a-2b35-4356-b466-7da051ee24a0)

Login as a root user 
5) Then create one sftp user TIFACyournametwo. 


6) Create an environment that restricts the SFTP user TIFACyournametwo to the 
directory /var/www/vusers/TIFACyournametwo. 

![image](https://github.com/archie-archana/systemsecurity/assets/140914702/633c7443-c3a7-40b3-b891-ed2981a84bcc)


7) Also, provide a POC to show that SFTP user TIFACyournametwo cannot access the 
location /var/www/vusers. 

![image](https://github.com/archie-archana/systemsecurity/assets/140914702/5784fa11-28e5-40b6-9295-56687e142b84)


8) Display the local and remote working directory. 

![image](https://github.com/archie-archana/systemsecurity/assets/140914702/cb5c6efb-bec1-4368-b09c-515c78886827)

![image](https://github.com/archie-archana/systemsecurity/assets/140914702/c8dc79da-2895-47c8-aa88-5e55603c3695)
![image](https://github.com/archie-archana/systemsecurity/assets/140914702/0f4818fc-6c89-4f53-9c1e-94aee2740ea4)





