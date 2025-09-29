# Wazuah Project
### <ins>Step 1</ins>
Download the Ubuntu iso and install it in a VM.

If copying from your computer to your VM doesn't work, then use the following commands in the terminal:

    sudo apt install open-vm-tools open-vm-tools-desktop

Then reboot.

### <ins>Step 2</ins>
Install the curl command:

    sudo apt install curl

Install Wazuah:
    
    sudo bash

    curl -sO https://packages.wazuh.com/4.13/wazuh-install.sh && sudo bash ./wazuh-install.sh -a

After installation is complete, you'll get a username and password to use. Find your VM's IP address by running (ip a), then go to the Firefox browser and paste it in to see the login screen. Log in with the provided credentials, then press "Deploy new agent."

### <ins>Step 5</ins>
Now follow the guide and pick whatever machine you'll want to feed data from, I chose Linux (DEB amd64), then assign the agent name.

### <ins>Step 6</ins>
Create another Ubuntu VM, install curl and vm tools again, and install the agent.

    wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.13.1-1_amd64.deb && sudo WAZUH_MANAGER='192.168.202.134' WAZUH_AGENT_NAME='UbuntuUser' dpkg -i ./wazuh-agent_4.13.1-1_amd64.deb

Start the agent:

    sudo systemctl daemon-reload 
    sudo systemctl enable wazuh-agent 
    sudo systemctl start wazuh-agent

### <ins>Step 7</ins>
Go back to the home page, and the agent should show as active. Click (active) and then you'll see more info about the agent. 

Now you can see vulnerabilities, what the agent is doing, and lots of information that is useful for keeping a device secure. Go ahead and go back to the agent and run some commands. Then go back to the server and you'll see everything being logged.
