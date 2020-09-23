⚠ **WARNING**: This is for power users only!

Open the following file in **Notepad++** or any similar editor:
`%USERPROFILE%`\AppData\Local\tushev.org\AJUpdateWatcher.exe_Url_`XXXXXXXXXXXXX`\\`2.0.0.0`

Insert one ore more blocks described below before the following lines:
```
        </AJ_UpdateWatcher.Properties.Settings>
    </userSettings>
</configuration>
```

## Change the value of concurrent MSI downloads
```
            <setting name="UserConfigurableSetting_MaxConcurrentMSIDownloads"
                serializeAs="String">
                <value>2</value>
            </setting>
```

## Set `N` for warning "if `N` last _consecutive_ update checks were unsuccessful"
```
            <setting name="UserConfigurableSetting_WarnIfNUpdateChecksResultedInErrors"
                serializeAs="String">
                <value>10</value>
            </setting>
```

## Use random prefix for downloaded MSI's
```
            <setting name="UserConfigurableSetting_UseRandomPrefixForDownloadedMSIs"
                serializeAs="String">
                <value>True</value>
            </setting>
```