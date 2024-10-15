### How create a group policy to map a drive to a network location.

This is my process of mapping a folder in my file server to a network drive in AD

Starting with a bit of prior knowledge, I knew how to make a group policy from [[Lab 5]]. I made a new group policy and filtered it for the groups I wanted it to apply to. 

![image](https://github.com/user-attachments/assets/a411682d-8d1c-41f4-8fc5-8418932c78b0)

Then I edited the policy and looked in the different folders until I found the Drive Maps tab.  

![image](https://github.com/user-attachments/assets/9d2fe3b0-d754-44e4-b0b0-f42256815a28)

Once here, right click on the Drive Maps tab and go New -> Mapped Drive

![image](https://github.com/user-attachments/assets/edc5dd4b-3666-4e2d-9639-459ca5d8847a)

This will create a new drive that you can map. 

![image](https://github.com/user-attachments/assets/816bb96e-13a1-459a-9fb4-a9d4fc074053)

Fill in the location and and give it a letter, then Navigate to the common tab. Then enable `Run in logged-on user's security context` and `Item level targeting`.

![image](https://github.com/user-attachments/assets/45a82302-aa52-4d7b-8867-38dedd6c33a3)

This will let you target the specific OU you want to target with this map. To select a target press the now lit up targeting button.

![image](https://github.com/user-attachments/assets/c33fcbc6-6102-4307-a7ce-731bf4905083)

Press `New Item` and select `Organizational unit` and then specify the OU you are targeting.

![image](https://github.com/user-attachments/assets/8af1aaf7-9c77-48e2-82e7-b9520adc91ed)'

Click OK until you get back to the GP management editor. Then run `gpupdate /force` to force update the group policy for the network.


