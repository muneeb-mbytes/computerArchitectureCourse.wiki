
|SL No |Contents |
|------|---------|
|1|[Introduction](https://github.com/muneeb-mbytes/computerArchitectureCourse/wiki/HTTP-vs-SSH/_edit#introduction)|
|2|[Steps to generate an SSH key pair](https://github.com/muneeb-mbytes/computerArchitectureCourse/wiki/HTTP-vs-SSH/_edit#steps-to-generate-an-ssh-key-pair)|
|3|[Converting HTTPS link to an SSH link](https://github.com/muneeb-mbytes/computerArchitectureCourse/wiki/Converting-HTTPS-link-to-an-SSH-link)|



## Introduction 

### Difference between HTTP, HTTPS and SSH links

**HTTP:** Stands for Hypertext Transfer Protocol. That isn't safe. Since information delivered over HTTP is sent in plain text, hackers can intercept and alter it.


**HTTPS:** Stands for Hypertext Transfer Protocol Secure. All communications between the user's browser and the website are encrypted if a URL loads using the HTTPS protocol.

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/0e889f11-47d3-488e-9bd3-9399b02862dd)

For more information: [All about links](http://web.simmons.edu/~grovesd/comm244/notes/week2/links#:~:text=Protocol%3A%20The%20first%20part%20of,web%20site%20within%20a%20domain.)

**SSH:** Stands for Secure Shell. Provides encryption for data in transit and also includes authentication for both the client and the server. Used for secure remote access to servers (SSH login)


## SSH Keys in GitHub

### Need for SSH Keys

You'll frequently need to authenticate yourself to GitHub using your username and password while interacting with a GitHub repository. An SSH key is a backup identity that you can use instead of constantly entering your password and username.

SSH keys are saved in pairs: a private key that is kept on your computer alone and a public key that is shared with services like GitHub. As long as the keys match, you get in.

Nobody will be able to reverse engineer your private key from the public one thanks to the cryptography used in SSH keys.


### Steps to generate an SSH key pair

Step1: Navigate to GitHub settings

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/782a1e94-f40f-4aa8-b766-fbe69d5da8c2)

Step2: Click on SSH and GPG keys

![image (1)](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/0b772110-4620-4eae-b8fb-9d1b3ae5d4a6)

Step3: Click New SSH key, it will open a window asking key title and the key

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/f90a997c-b752-4977-ac0c-b7a99850e8d7)

Step4: Now open your terminal paste the below command

              ssh-keygen -t ed25519 -C "your_email@example.com"

![Screenshot from 2024-01-16 12-37-43](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/8849080b-e8a6-415e-84f0-22e12c1debfe)

Step5: It will ask for the file where the key needs to be stored, if we click enter then it will take a default location

![Screenshot from 2024-01-16 12-40-40](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/32021a4c-5494-407f-96d0-b77ed64f4bfc)

Step6: Click enter twice
![Screenshot from 2024-01-16 12-40-51](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/4f6201f2-5b0e-4a1e-bf01-0f770cc2453c)

Step7: In this step the public and private key will be generated and it will show you the location where it is stored. 
![Screenshot from 2024-01-16 12-41-14](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/8c69deb8-962a-4802-b9b9-e38f547d22ba)

Step8: We can navigate to that path and find the public and private key in our system. Open the file ***.pub and copy the public key generated
![Screenshot from 2024-01-16 12-49-01](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/f7a7dcb2-cc23-4021-a7ce-afece34e8869)

Step9: Paste the public key in the GitHub window and give a key title
![Screenshot from 2024-01-16 12-48-43](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/5b96a47c-cd9a-4087-939b-94d0989a99a2)

Step10: We are done and ready to go!
![Screenshot from 2024-01-16 12-49-57](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/d527ab4d-c337-4e7a-b157-8ced0007c528)


