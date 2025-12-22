
FOR LOCALLY DOWNLOADING SEREVR, DO *NOT* DOWNLOAD *Github Container Eagler Server (CODESPACE)*. IT DOES *NOT* WORK ON WINDOWS. ONLY DOWNLOAD IT FOR MAKING THE CODESPACE VERSION AND GETTING THE LOCAL COPPY OF EAGLERCRAFT.

Instructions for making the codespace version are in this readme.

## Credits
This project is based on [QuizzityMC/EaglerServer-1.12](https://github.com/QuizzityMC/EaglerServer-1.12).  
The original repository did not include a license file.  

## License
My modifications to this project are released under the GNU GPL v3.0.  
This means you are free to use, modify, and share my contributions under the terms of the GPL v3.  

⚠️ Note: Since the original repo was unlicensed, parts of this project remain under "all rights reserved" unless the original author grants a license.

Now, if you dont want to download the files and set everything up, you can use codespace.

First, click "code"

<img width="127" height="63" alt="image" src="https://github.com/user-attachments/assets/6ac06b96-2fe3-45a3-be51-f34e4d12426f" />

Next, click "codespaces"

<img width="249" height="46" alt="image" src="https://github.com/user-attachments/assets/3fcb1435-9a6c-4778-92ab-a1792220216d" />

Now, click "Create Codespace on Main"

<img width="234" height="46" alt="image" src="https://github.com/user-attachments/assets/3e9e0dd8-75f0-4558-a9ee-0ed126177200" />

Then, download and unzip from versions tab (click the versions button on the left, NOT WINDOWS (V1) ) "Github Container Eagler Server", and upload the unzipped folder to codespace.

<img width="308" height="214" alt="image" src="https://github.com/user-attachments/assets/7967ea15-ef5b-4d29-b521-e291901c7da4" />

Right click on a folder and select "open in intagrated terminal" to have that directory in the terminal.

Now in that directory you can run chmod +x (the file you want to run) and run the sh files in the folders using ./(the file you want to run)

From your local unzipped folder, open Eaglercraft_1.12_Offline_en_US.html

<img width="703" height="31" alt="image" src="https://github.com/user-attachments/assets/7bbc4596-e0de-4062-84fe-fcd92109ab3b" />

Go to both folders "Server" and "Bungee", and run *chmod +x start.sh* on both terminals in both folders, and then in both folders run *./start.sh*. (Give it minute to start.)

Now you need to connect. Go to the ports tab.

<img width="572" height="45" alt="image" src="https://github.com/user-attachments/assets/8f5f2641-107d-4948-9dd9-6e56a7d1b8d5" />

Right click on the port forward that has 8081, go to "visibility", and set to public.

<img width="1174" height="308" alt="image" src="https://github.com/user-attachments/assets/f88ccc3e-98fc-489e-a78f-9d9cef8555ba" />

Now coppy the link.

<img width="353" height="25" alt="image" src="https://github.com/user-attachments/assets/26befa1b-8a2a-435c-933e-da5bb284544f" />

In eaglercraft, go to multiplayer, then direct connect, and paste that url you coppied. At the beginning, replace https:// with wss:// . And at the end add :8081 . Now connect!

<img width="1875" height="956" alt="image" src="https://github.com/user-attachments/assets/955ca805-0360-40e1-9089-1c49491904ea" />

There you have it, your very own eagler craft server! From the "server" folder inside the console running there, you can run "op (your EAGLERCRAFT username)" . Have a great time playing!
