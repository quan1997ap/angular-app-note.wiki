https://www.linkedin.com/pulse/angular-app-https-localhost-supriya-bhattacherjee

While developing the angular application, we came to a point where we need to host our application on HTTPS like from 'http://localhost:4200' to 'https://localhost:4200'.

I will be sharing my knowledge on how to configure the angular app with HTTPS.

I have used OpenSSL to generate a certificate, thanks to the Git Bash, where I can easily create a self-signed certificate. I already have an angular app developed which is running on the "http://localhost:4200".

Please follow the below command to create a hello-world project :

```
  ng new https-self-signed-app
```
     
In the first step, we will create a self-signed certificate with the help of OpenSSL. There are other open-source projects which offer OpenSSL, but I will be using Git Bash for the same.

![image](https://github.com/quan1997ap/angular-app-note/assets/38683698/0044096e-26fa-4eee-b86e-b41b1df180c9)

Create a certificate configuration file inside a folder such as "C:\SSL", which will contain all the information to create the certificate.
```
[req]
default_bits = 2048
prompt = no
default_md = sha256
x509_extensions = v3_req
distinguished_name = dn


[dn]
C = BE
ST = digem
L = brussels
O = EY
OU = PAS
emailAddress = mailer@domain.com
CN = localhost


[v3_req]
subjectAltName = @alt_names


[alt_names]
DNS.1 = localhost
```
       
![image](https://github.com/quan1997ap/angular-app-note/assets/38683698/ad3bb9f8-530e-4d86-a678-e9216989e052)
 

![image](https://github.com/quan1997ap/angular-app-note/assets/38683698/75faa00e-e5f9-46eb-ba00-e572d98742ec)


Save the above file as certificate.cnf.

Open the git bash terminal, go to the create folder "C:\SSL" which contains the certificate.cnf, execute the below command to generate a certificate and the private key.

```
openssl req -new -x509 -newkey rsa:2048 -sha256 -nodes -keyout localhost.key -days 3560 -out localhost.crt -config certificate.cnf       
``` 

The above command will create a key and crt file which will be required to configure the HTTPS. Go to the folder we can see both the files,

No alt text provided for this image
Click on the localhost.crt file and select " Install Certificate", choose "Current User" in Store Location. Click Next

![image](https://github.com/quan1997ap/angular-app-note/assets/38683698/5178cbdf-01e3-410e-b765-74ff3427e3af)


select current user.

![image](https://github.com/quan1997ap/angular-app-note/assets/38683698/eb66bcd7-dc53-4c3e-b656-5d06471690a2)





Saving the certificate to the store,

![image](https://github.com/quan1997ap/angular-app-note/assets/38683698/8be8d695-c11a-4563-8eb4-ee6db0d4f6ac)





We move the certificate and key file inside the angular app in a folder named : "SSL"
```
https-self-signed-app
 - node_modules
 - src
 - ssl     
```

![image](https://github.com/quan1997ap/angular-app-note/assets/38683698/14759b26-b32a-4dc5-a179-181827e5fdb2)

Now, we configure the certificate in the angular app, we can do it in two ways, One we can pass the certificate and the key in the ng serve as an argument. we can run the below command
```
ng serve --ssl --ssl-key ssl/localhost.key --ssl-cert ssl/localhost.crt
```
![image](https://github.com/quan1997ap/angular-app-note/assets/38683698/824391b4-fda2-4621-b874-1c0882656797)


configure "https" in the environment.ts frontend url.

In a second way, we configure inside the "angular.json"

![image](https://github.com/quan1997ap/angular-app-note/assets/38683698/06c8a2d5-5508-4800-b937-949f4234dc30)


and then run the command

ng serve --ssl        

Finally, if we run the URL with "https://localhost:4200", it will run successfully with the valid certificate.