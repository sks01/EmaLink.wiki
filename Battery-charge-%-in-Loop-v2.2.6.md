EmaLink is able to report the Battery charge level via the standard Bluetooth Battery Level service. In recent versions (as of Sep 2021) of AndroidAPS and FreeAPS, this functionality is available by default. In Loop v2.2.6 Master, you need to apply a patch in order to have the Battery charge level shown.

To apply the patch, follow the steps below:
1. Download Loop Master Workspace following the instruction located here: https://www.loopandlearn.org/loop-master/
2. Open a terminal and navigate to rileylink_ios folder
3. Down the patch from here: https://github.com/sks01/EmaLink/blob/master/ema_battery_hack_rileylink_ios_patch.txt
4. In the terminal window, execute "git apply ema_battery_hack_rileylink_ios_patch.txt"
5. Continue with building Loop Workspace 