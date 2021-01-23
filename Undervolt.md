# Undervolt
Last Update: 23/01/2021
- Shared Files temporarily down
- ["VoltageShift_replace_kext.zip"](https://github.com/daliansky/XiaoMi-Pro-Hackintosh/blob/main/Docs/Undervolt/VoltageShift_replace_kext.zip) not working (?) on BigSur (11.x), trying to clarify that!
- Discussions about it: [Issue#524_daliansky/XiaoMi-Pro-Hackintosh](https://github.com/daliansky/XiaoMi-Pro-Hackintosh/issues/524), [Issue#517_daliansky/XiaoMi-Pro-Hackintosh](https://github.com/daliansky/XiaoMi-Pro-Hackintosh/issues/517), [Issue#44_sicreative/VoltageShift](https://github.com/sicreative/VoltageShift/issues/44).

## What is this?
Undervolt is a well-known process done by enthusiasts to reduce the working voltage of the CPU (in this case) in order to obtain better results.

To better understand this process, it’s nice to know some geeky “How it’s made”. 
All CPU’s and GPU’s are made from processing cores. They also are made of silicon wafers, which, after applying the structure in process called photolitography, are cut into individual pieces. ‘The wafers themselves are made of almost monolithic and very pure crystalline silicon, and then additionally polished and cleaned with acid. Nevertheless, perfect homogenity is not achieved. Minimal flaws determine how high the system will overclock and what voltage will work stable. Knowing this, manufacturers use some form of averaging, examine a larger pool of manufactured cores to determine the optimal values for clock frequency and voltage. On the one hand, these values must guarantee good performance, but on the other hand - keep power consumption within reason and not bring more costs (by too many rejects due to instability). In mass production, averaging is necessary but, as you know, it does not help in optimization, in any way.’
So all CPU’s and GPU’s are different despite being manufactured in the same way. To ensure the optimal stability and keep the production costs low, manufactures put on these a voltage safety margin. We can reduce this margin (in case of undervolt, worst case scenario is turn off due to lack of voltage) and extract some free goodies.

Advantages:
- Less consumed power (laptop’s battery friendly)
- Less heat
- More performance
- Doesn’t damage the hardware

Disadvantages:
- Stability issues if done wrong (working voltage needed)

As we can see, it’s a really safe process and can give us a good free improvement. But it’s said that is a [endangered process on Intel side](https://www.notebookcheck.net/Intel-and-OEMs-have-killed-undervolting-and-there-is-little-that-you-can-do-about-it.477330.0.html "Intel and OEMs have killed undervolting and there is little that you can do about it").

## How to do it?
I made this guide in order to be as simple as possible and try to keep EFI clean. To achieve that, until now the best solution I found is to use an app (Power Manager) that activates the undervolt script (using the VoltageShift.kext) every time Mac is unlocked (after boot and after suspend). This app is very light on RAM (+-4MB). Other option is creating a LauchDaemon to run every 30min, more info [here](https://github.com/daliansky/XiaoMi-Pro-Hackintosh/issues/389#issuecomment-627668995 "Menchen Quote") and every 60min [here](https://github.com/daliansky/XiaoMi-Pro-Hackintosh/issues/180).

### Compatibility
- Not working on BigSur (?)
- Confirmed working on Catalina


### Requirements 
- Voltage unlocked in BIOS (tested on v906) - see more [here](https://github.com/Cr0wTom/Mi-Notebook-Pro-Mods) (“Enable CPU undervolting feature”).
- Power Manager app, download [here](https://drive.google.com/file/d/1cT4nJJUh1cIgCDj0BRPxbi4T6xayAK8J/view?usp=sharing).
### Guide
1. Download ["VoltageShift_replace_kext.zip"](https://github.com/daliansky/XiaoMi-Pro-Hackintosh/blob/main/Docs/Undervolt/VoltageShift_replace_kext.zip), unzip “voltageshift” folder and “VoltageShift-Documents_Folder.app” into your “Documents” folder.

2. Into the “voltageshift” folder run the following command in terminal (change the kext permissions):
```shell
sudo chown -R root:wheel VoltageShift.kext
```

3. Inside “voltageshift” folder you must write your password (of you login profile) in the files “voltage_info.command” and “voltage_set.command” where is said `“PutYourPasswordHere”`.
	You can set your voltage in the file “voltage_set.command” on the line 4:
	`echo "PutYourPasswordHere"|sudo -S ./voltageshift offset -100 -60 -100`, by order: decrease 100mV on CPU, decrease 60mV on GPU, decrease 100mV on Cache Memory (these values are stable, but you can execute the file and test others). Lately I have been using -107 -73 -107 (it’s stable for me, but for you may not be).

	WARNING: If you’d like to test lower values you must have to do it now! Make an exhaustive test before you proceed! If you follow this guide and restart with unstable values, you pretty done my friend… Don’t do it!!

	After execute the “voltage_set.command” file, you have, more or less, this output, you are good.
	![voltageshift_set.command output](https://github.com/daliansky/XiaoMi-Pro-Hackintosh/blob/main/Docs/img/wiki_undervolt_1.png)

4. Install the Power Manager App (download [here](https://drive.google.com/file/d/1cT4nJJUh1cIgCDj0BRPxbi4T6xayAK8J/view?usp=sharing)), and import [my custom Schedule File](https://github.com/daliansky/XiaoMi-Pro-Hackintosh/blob/main/Docs/Undervolt/VoltageShift-PowerManager_schedule_file_v2.zip) into the app.
	![Import Schedule File](https://github.com/daliansky/XiaoMi-Pro-Hackintosh/blob/main/Docs/img/wiki_undervolt_2.png)

5. Confirm that you start the app (upper left corner).
	
![Start the app](https://github.com/daliansky/XiaoMi-Pro-Hackintosh/blob/main/Docs/img/wiki_undervolt_3.png)

6. That’s it :)


## Support
If you have any questions or if you found any bug, please tell us - make an issue about it. All help is welcome ;)

Sorry for any typo.


## Credits
This guide was originally published in fragments [here](https://github.com/daliansky/XiaoMi-Pro-Hackintosh/issues/389) and [here](https://github.com/daliansky/XiaoMi-Pro-Hackintosh/issues/389).
Thanks all the help and support!
Not in any order, thank you all by your contribution to the issues above:
- [@fladnaG86](https://github.com/fladnaG86)
- [@Menchen](https://github.com/Menchen)
- [@stevezhengshiqi](https://github.com/stevezhengshiqi)
- [@ManuGithubSteam](https://github.com/ManuGithubSteam)
- [@artemis77799](https://github.com/artemis77799)
- [@MidnightSong](https://github.com/MidnightSong)
- [@Parthvsquare](https://github.com/Parthvsquare)
- [@Salvatore95](https://github.com/Salvatore95)
- [@greenguyy](https://github.com/greenguyy)
- [@Mikes0](https://github.com/Mikes0)

Excerpt taken from the site: [dreammachines.eu/](https://dreammachines.eu/en/article_oc "Article OC")