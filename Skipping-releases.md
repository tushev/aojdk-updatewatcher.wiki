> Sometimes you may encounter an 'update loop' - when updater suggest you to install the very same JDK/JRE version you already have.<br>This happens due to the lack of metadata on the local side - for example, version `17.0.9+9.1` looks **exactly **like `17.0.9+9` from updater's POV.

In such cases (or probably some others), you may want to skip a release, and be notified when the next one arrives.

Since v. 2.0.3, all you need to do is to click this button:

![image](https://github.com/tushev/aojdk-updatewatcher/assets/18406797/5719e58a-c460-484c-830b-c13e53bb43e9)


_(pre-2.0.3)_ You can skip any suggested release by using context menu:


![](https://raw.githubusercontent.com/tushev/aojdk-updatewatcher/master/docs/update_dialog%2Bcontext.png)

##

To remove skipped release, set `Show installations without updates as well` and use context menu:

![](https://raw.githubusercontent.com/tushev/aojdk-updatewatcher/master/docs/do_not_skip_any_more.gif)

##

Or, use Configuration window:

![](https://raw.githubusercontent.com/tushev/aojdk-updatewatcher/master/docs/do_not_skip_any_more+config.png)
