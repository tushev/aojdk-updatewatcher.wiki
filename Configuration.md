* It is recommended to turn on **Check for AdoptOpenJDK updates on Logon**. 
* If you want another schedule, turn this on and press Edit task to configure it as desired.
![Check for AdoptOpenJDK updates on Logon](https://raw.githubusercontent.com/tushev/aojdk-updatewatcher/master/docs/check_on_logon.png)
* It is recommended to turn on automatic discovery of AdoptOpenJDK installations:
![Auto_Discovery](https://raw.githubusercontent.com/tushev/aojdk-updatewatcher/master/docs/autodiscovery_settings.png)
	* Please note that only MSI-installed JDKs/JREs can be discovered (because only MSIs add corresponding registry keys automatically)
* `[optional]` Add other directories with AdoptOpenJDK installations. This may be **JAVA_HOME** environment variable _(queried at the time of each app launch)_ or other **custom directories** *(for instance, with releases extracted from ZIP files; please keep in mind that you have to update path manually if it changes)*: 
![Buttons](https://raw.githubusercontent.com/tushev/aojdk-updatewatcher/master/docs/config_lower_buttons.png)
* `[optional, power users only]` For manually added installations, adjust **API/Major version**, **API/Type** and other parameters. If not sure, leave default values.
* If you don't have any JDKs/JREs installed, click on **Download and install new instance from the web** and the app will download and install them for you: 
![First Run](https://raw.githubusercontent.com/tushev/aojdk-updatewatcher/master/docs/first_run.png)
![Download and install new instance from the web](https://raw.githubusercontent.com/tushev/aojdk-updatewatcher/master/docs/download_new_1.png)