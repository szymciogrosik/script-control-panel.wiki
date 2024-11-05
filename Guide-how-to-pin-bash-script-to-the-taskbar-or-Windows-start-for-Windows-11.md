## Step 1 – Find bash script
Find bash script on your computer, in my case:

![img.png](images/pinbashtotaskbar/Step1.png)

## Step 2 – Create a shortcut
Press the right button of the mouse on this file:

![img.png](images/pinbashtotaskbar/Step2a.png)

Select “Show more options”:

![img.png](images/pinbashtotaskbar/Step2b.png)

And then “Create shortcut”.

## Step 3 – Change shortcut type to Application
Press the right mouse button to the newly created shortcut:

![img.png](images/pinbashtotaskbar/Step3a.png)

Choose “Properties”.

![img.png](images/pinbashtotaskbar/Step3b.png)

To the target input add: 
```shell
cmd.exe /C "path-to-your-batch\verify-download-run.sh"
```
Your input should look like in this way:

![img.png](images/pinbashtotaskbar/Step3c.png)

Press the “OK” button.

## Step 4 – Pin application
Press right mouse button on the shortcut and choose “Show more options”:

![img.png](images/pinbashtotaskbar/Step4a.png)

Then choose option which you would like to use “Pin to taskbar” or “Pin to Start“:

![img.png](images/pinbashtotaskbar/Step4b.png)

## Done!
Now your bash script is pinned to task bar / start. :)
