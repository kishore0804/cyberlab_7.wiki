Welcome to the cyberlab_7 wiki!
# Threat Analysis using XDR - Wazuh

## Installation of WAZUH
### 1.Click import appliance.

![image](https://github.com/kishore0804/cyberlab_7/assets/109405629/4ea305a3-8cd5-4994-8239-e26ec47df3aa)


### 2.Choose the wazuh.ova file and finish import process.

### 3.Import finished.


![image](https://github.com/kishore0804/cyberlab_7/assets/109405629/59c0d132-7a02-4f0a-a5c1-5ef93eb5a04c)

### 4.Start the WAZUH. And search for ip addresss.

![image](https://github.com/kishore0804/cyberlab_7/assets/109405629/d507a1ba-6bc5-4ede-ae7d-f00cfd000921)

### 5.Open browser and insert the ip address of wazuh and access the servers webpage.


![image](https://github.com/kishore0804/cyberlab_7/assets/109405629/7e058c00-f797-4641-b7b4-ce13b2665df6)

### 6.Enter the credentials.
### Username:admin Password:admin


![image](https://github.com/kishore0804/cyberlab_7/assets/109405629/0c10b549-3844-4d47-b4ac-ff33efde1035)


### 7.Open the agents machine, here I am using kali linux. And click add agent.


![image](https://github.com/kishore0804/cyberlab_7/assets/109405629/8f216ebf-11f8-46cf-8296-bcf287529410)


![image](https://github.com/kishore0804/cyberlab_7/assets/109405629/a69ada46-7e6a-4bc8-8a35-67eb895a7643)

### 8.Copy the command and run it in kali linux terminal.

![image](https://github.com/kishore0804/cyberlab_7/assets/109405629/9139356f-1eed-49c6-95ab-b3fdc60de826)

### 9.Start the WAZUH agent.

![image](https://github.com/kishore0804/cyberlab_7/assets/109405629/f56a6c2c-a90c-44f4-a22c-309a484fb0c5)


![image](https://github.com/kishore0804/cyberlab_7/assets/109405629/9120825f-9b3c-4e46-bcd9-c05fb751dbb0)

### 10.To get the log files of kali click Select Agents>Security Events>Events.

![image](https://github.com/kishore0804/cyberlab_7/assets/109405629/eb9cc4bc-6231-49ea-9b80-5ee71b7148d1)

### Configuring and running scans Permalink to this headline
Running vulnerability scans in Wazuh requires enabling the Vulnerability Detector module and setting the configuration for the scan. The Wazuh server has the Vulnerability Detector module disabled by default when you install it, while the Wazuh agent has Syscollector enabled by default. The following steps show how to configure the vulnerability detection components: Add the following block of settings to your [shared agent configuration file](https://documentation.wazuh.com/current/user-manual/reference/centralized-configuration.html). You can find the file at /var/ossec/etc/shared/default/agent.conf on the Wazuh server. You can also configure these options in each agent ossec.conf configuration file:

<wodle name="syscollector">
   <disabled>no</disabled>
   <interval>1h</interval>  
   <os>yes</os>
   <packages>yes</packages>
   <hotfixes>yes</hotfixes>
</wodle> 
Enable the Vulnerability Detector module in the Wazuh server [configuration file](https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/index.html) at /var/ossec/etc/ossec.conf. Set the value for the tag to yes for the Vulnerability Detector module and every operating system you intend to scan. We have added a sample below:

<vulnerability-detector>
   <enabled>yes</enabled>
   <interval>5m</interval>
   <min_full_scan_interval>6h</min_full_scan_interval>
   <run_on_start>yes</run_on_start>

   <!-- Ubuntu OS vulnerabilities -->
   <provider name="canonical">
      <enabled>yes</enabled>
      <os>trusty</os>
      <os>xenial</os>
      <os>bionic</os>
      <os>focal</os>
      <os>jammy</os>
      <update_interval>1h</update_interval>
   </provider>

   <!-- Debian OS vulnerabilities -->
   <provider name="debian">
      <enabled>yes</enabled>
      <os>buster</os>
      <os>bullseye</os>
      <os>bookworm</os>
      <update_interval>1h</update_interval>
   </provider>

   <!-- RedHat OS vulnerabilities -->
   <provider name="redhat">
      <enabled>yes</enabled>
      <os>5</os>
      <os>6</os>
      <os>7</os>
      <os>8</os>
      <os>9</os>
      <update_interval>1h</update_interval>
   </provider>

   <!-- Amazon Linux OS vulnerabilities -->
   <provider name="alas">
      <enabled>yes</enabled>
      <os>amazon-linux</os>
      <os>amazon-linux-2</os>
      <os>amazon-linux-2023</os>
      <update_interval>1h</update_interval>
   </provider>

   <!-- SUSE Linux Enterprise OS vulnerabilities -->
   <provider name="suse">
      <enabled>yes</enabled>
      <os>11-server</os>
      <os>11-desktop</os>
      <os>12-server</os>
      <os>12-desktop</os>
      <os>15-server</os>
      <os>15-desktop</os>
      <update_interval>1h</update_interval>
   </provider>

   <!-- Arch OS vulnerabilities -->
   <provider name="arch">
      <enabled>yes</enabled>
      <update_interval>1h</update_interval>
   </provider>

   <!-- AlmaLinux OS vulnerabilities -->
   <provider name="almalinux">
      <enabled>yes</enabled>
      <os>8</os>
      <os>9</os>
      <update_interval>1h</update_interval>
   </provider>

   <!-- Windows OS vulnerabilities -->
   <provider name="msu">
      <enabled>yes</enabled>
      <update_interval>1h</update_interval>
   </provider>

   <!-- Aggregate vulnerabilities -->
   <provider name="nvd">
      <enabled>yes</enabled>
      <update_interval>1h</update_interval>
   </provider>
</vulnerability-detector>


### Restart the manager to apply the changes.

systemctl restart wazuh-manager

![image](https://github.com/kishore0804/cyberlab_7/assets/109405629/af177e0e-84df-480d-adc1-ca2d99cc9806)


![image](https://github.com/kishore0804/cyberlab_7/assets/109405629/3ce2d294-d6cc-4ba8-b154-2d0f11e86c5a)

### Detecting vulnerabilities

For detecting vulnerabilities, we have used both windows and Ubuntu 16 (vulnerable version).


![image](https://github.com/kishore0804/cyberlab_7/assets/109405629/3de008a0-d05e-4f09-bb28-94845add454b)
