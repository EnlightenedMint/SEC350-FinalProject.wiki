## Installing Suricata

1. Go to System/Package Manager/Available Packages within pfsense and enter the search term 'Suricata'. Download and install from there

## Configuring Suricata

### Pre Requisites

1. Go to Snort.org and create a free account. Email confirmation will be needed 

2. From there, go to 'My Account' if you are not sent there automatically. Click 'Oinkcode' on the left, that will be important for rule configuration in the coming steps

3. Click on Downloads/Rules, select a V2 version, not a V3. V3 is not compatible with Suricata. Download any V2 version of rules, then copy the link WITHOUT the URL. Example: snortrules-snapshot-2983.tar.gz

### Configuration

1. Go to Services/Suricata/Global Settings

2. Select 'Add'

3. Choose the appropriate interface to run on

4. Going down the list, check off Send Alerts to System Log, HTTP Log, Append HTTP Log, Log Extended HTTP, TLS Log, Log Extended TLS, and Block Offenders. Ensure the Log Facility is set to Security and the Log Priority is set to Notice. Scroll to the bottom and save the settings

5. Scroll back to the top and click on Global Settings

6. Check off Install ETOpen Emerging Threat Rules. Then click on Install Snort Rules. This is where you will need that oinkcode

7. Paste the Snort Rule Filename from before. If it is no longer copied, look at the example provided on pfsense and follow along

8. Copy and paste your oinkmaster code into the appropriate box

9. Check off Install Snort GPLv2 Community Rules, Install ABUSE.ch SSL Blacklist rules. Set the update interval to 12 hours and Remove Blocked Hosts interval to 1 hour. Check off Log to System Log. Set Log facility and Priority to Security and Notice. Leave everything else default. Save as is

## After configuration

1. Click on interfaces, under Suricata Status click the blue circle with a triangle in it to turn on the service. If all goes well, you will see a green circle with a checkmark inside




