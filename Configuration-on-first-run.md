1. It is recommended to turn on **Check for AdoptOpenJDK updates on Logon**. 
> If you want another schedule, turn this on and press Edit task to configure it as desired.

![Check for AdoptOpenJDK updates on Logon](https://raw.githubusercontent.com/tushev/aojdk-updatewatcher/master/docs/check_on_logon.png)


2. It is recommended to turn on automatic discovery of AdoptOpenJDK installations:
![Auto_Discovery](https://raw.githubusercontent.com/tushev/aojdk-updatewatcher/master/docs/autodiscovery_settings.png)
> Please note that only MSI-installed JDKs/JREs can be discovered (because only MSIs add corresponding registry keys automatically)

**That's all!**

##

But, if you want more control, you can do the following:

## Additional steps - for power users

3. `[optional]` Add other directories with AdoptOpenJDK installations. This may be **JAVA_HOME** environment variable _(queried at the time of each app launch)_ or other **custom directories** *(for instance, with releases extracted from ZIP files; please keep in mind that you have to update path manually if it changes)*: 
![Buttons](https://raw.githubusercontent.com/tushev/aojdk-updatewatcher/master/docs/config_lower_buttons.png)

4. `[optional, power users only]` For manually added installations, adjust **API/Major version**, **API/Type** and other parameters. If not sure, leave default values.

