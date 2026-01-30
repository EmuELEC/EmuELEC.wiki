You can also check out this how to install video: https://youtu.be/5WfC_pNIBE4

First, make sure you read the [Supported Devices](https://github.com/EmuELEC/EmuELEC/wiki/Supported-Devices) page. For the moment EmuELEC **only** works on Amlogic devices, S905, S905x2, S905x3, S922x, A311D, Odroid-GO Advance, Odroid-GO Super

This is a very quick and rough guide to get you started.

# How to install

1. [Download](https://github.com/EmuELEC/EmuELEC/releases) the image that corresponds to your device, if there is no image for your device, try one of the generic versions
* EmuELEC-Amlogic.aarch64-x.x.x-generic.img.gz is for S905 (and variants, S905x, S905y, S905w, etc)
* EmuELEC-Amlogic-ng.aarch64-x.x.x-generic.img.gz is for S905x2,S905x3,S922x/A311D (notice the `ng` in the name)  
* EmuELEC-OdroidGoAdvance.aarch64-x.x.x-odroidgo2.img.gz is for Odroid-GO Advance and Odroid-GO Super  
* EmuELEC-GameForce.aarch64-x.x.x-chi.img.gz is for GameForce Chi

* EmuELEC-Amlogic-ng.aarch64-x.x.x-LePotato.img.gz is for LePotato
* EmuELEC-Amlogic-ng.aarch64-x.x.x-LeFrite.img.gz is for LeFrite
* EmuELEC-Amlogic-ng.aarch64-x.x.x-Odroid_N2.img.gz is for Odroid N2
* EmuELEC-Amlogic-ng.aarch64-x.x.x-Odroid_N2L.img.gz is for Odroid N2L
* EmuELEC-Amlogic-ng.aarch64-x.x.x-Odroid_C4.img.gz is for Odroid C4
* EmuELEC-Amlogic-ng.aarch64-x.x.x-Odroid_HC4.img.gz is for Odroid HC4
* EmuELEC-Amlogic-ng.aarch64-x.x.x-Radxa_Zero.img.gz is for Radxa Zero

2. Use the fastest SD card you can find, it does make a difference! not all SD cards/USB drives are created equal this will impact how fast EmuELEC loads and performs when file read/write operations are done. Then use [Etcher](https://www.balena.io/etcher/) (or a similar program, like Win32DiskImager) to burn the image to the SD Card. A minimum SD card size of 8GB is recommended.

3. (Skip to step 6 if using the Odroid-Go Advance or Super or Odroid N2(L)/(H)C4, LePotato, LaFrite, Radxa Zero) Once the image is written, **IMPORTANT - Only IF you are using a generic version:**, make sure you are using the correct DTB for your device, you can find them in the "device_trees" directory in the root of the SD card your just burned.

DO NOT USE A DTB FROM AN OLDER VERSION OR FROM ANY OTHER DISTRO!

 Example of DTB files and platforms:

| Amlogic | DTB |
| --- | --- |
| S905 | p200/p201 |
| S905X | p212 |
| S905D | p230/p231 |
| S905W | p281 |
| S912 | q200/q201 |
| S905X3 | sm1 |
| S905X2 | g12a |
| S922/A311D | g12b |

Note: You can find more information about the DTB that you need by running android and Terminal Emulator type: 
`cat /proc/device-tree/amlogic-dt-id` It won't give you the exact DTB but you will get enough information to figure it out. Experiment with things like RAM size (1G/2G/3G/4G) and try a _gibt variant if your box has a gigabit NIC.

Now that you already know which file is the correct dtb for your device copy it to the root of the SD card and rename it to `dtb.img`.

4. **THIS IS A VERY IMPORTANT STEP!** Insert the SD card in your device, if this is the first time you will run EmuELEC on the device you need to press and hold the "reset" button during power on. Sometimes the reset button is hidden under the device or in the 3.5mm jack, you will need a toothpick or something similar. Press carefully until you feel a button click at the base of the 3.5mm jack while powering on the device. Pressing the reset button only has to be done once during the first boot of EmuELEC. Alternatively if your device has no reset button, you can boot into android and use an app called "Reboot to CoreELEC" (Or "[Reboot to LibreELEC](https://play.google.com/store/apps/details?id=me.thomastv.rebootupdate)") while the SD is inserted, this can also be done via terminal emulator, just type "reboot update"
5. At this point you should see the EmuELEC loading screen. If you see a black screen then try another DTB and if your device shows a recovery menu or loads into Android then check that you have written the SDcard correctly and also check that the reset button was pressed when you powered on the device. 
6. Wait for the partition expansion, the device will reboot and if there was no error you should be prompted to configure your game pad. 

NOTE: Sometimes the first boot after the partition expansion might be slow as the files are being prepared, this depends on many factors so you might not even notice it. 

You can also read this post on the CoreELEC forum for alternative instructions. https://discourse.coreelec.org/t/how-to-install-coreelec/677

# Running games

Please copy your game ROM files and media for ports such as Doom, Quake, XRick etc to the correct locations as shown in [Supported Platforms And Correct Rom Path](https://github.com/EmuELEC/EmuELEC/wiki/Supported-Platforms-And--Correct-Rom-Path). Note that ports will often require copyrighted media to function and these are not distributed with EmuELEC, you must transfer these from your own copy of the game (e.g. Doom WAD files).

# s912/Pandora

While s912 still works on v3.9 and lower, no support will be given, it is highly recommended to NOT use EmuELEC on s912. 

# Current listing of dtbs in the device_trees folder (EmuELEC 4.8)

* g12a_s905x2_2g.dtb
* g12a_s905x2_2g_1gbit.dtb
* g12a_s905x2_4g.dtb
* g12a_s905x2_4g_1gbit.dtb
* g12a_s905x2_beelink_gt1_mini.dtb
* g12a_s905x2_beelink_gt_mini_a.dtb
* g12a_s905y2_2g.dtb
* g12a_s905y2_4g.dtb
* g12a_s905y2_radxa_zero.dtb
* g12b_a311d_khadas_vim3.dtb
* g12b_a311d_radxa_zero2.dtb
* g12b_bananapi_m2s.dtb
* g12b_s922x_beelink_gs_king_x.dtb
* g12b_s922x_beelink_gt_king.dtb
* g12b_s922x_minix_u22xj.dtb
* g12b_s922x_minix_u22xj_max.dtb
* g12b_s922x_minix_u22xj_max_rev_a.dtb
* g12b_s922x_odroid_n2.dtb
* g12b_s922x_odroid_n2_joystick.dtb
* g12b_s922x_odroid_n2l.dtb
* g12b_s922x_odroid_n2l_joystick.dtb
* g12b_s922x_odroid_n2plus_joystick.dtb
* g12b_s922x_ugoos_am6.dtb
* g12b_s922x_ugoos_am6b.dtb
* g12b_s922x_x88_king_rev_a.dtb
* g12b_s922z_amazon_2nd_gen_cube.dtb
* gxl_p212_1g.dtb
* gxl_p212_1g_g9sx.dtb
* gxl_p212_1g_slowemmc.dtb
* gxl_p212_2g.dtb
* gxl_p212_2g_g9sx.dtb
* gxl_p212_2g_kvim.dtb
* gxl_p212_2g_slowemmc.dtb
* gxl_p212_3g.dtb
* gxl_p212_lepotato.dtb
* gxl_p230_2g.dtb
* gxl_p230_k1_pro.dtb
* gxl_p230_k1_pro_ser.dtb
* gxl_p230_k2_pro_100mbit.dtb
* gxl_p231_1g.dtb
* gxl_p231_1g_dm14.dtb
* gxl_p231_1g_dvb.dtb
* gxl_p231_1g_dvb_ser.dtb
* gxl_p231_1g_m8s_dvb-s2.dtb
* gxl_p231_1g_m8s_dvb.dtb
* gxl_p231_2g.dtb
* gxl_p231_2g_dvb.dtb
* gxl_p231_2g_dvb_ser.dtb
* gxl_p231_c300.dtb
* gxl_p241_1g.dtb
* gxl_p241_1g_lafrite.dtb
* gxl_p241_v2-1g.dtb
* gxl_p281_1g.dtb
* gxl_p281_1g_a95xr2.dtb
* gxl_p281_2g.dtb
* gxl_p281_2g_a95xr2.dtb
* sc2_s905x4_2g.dtb
* sc2_s905x4_2g_1gbit.dtb
* sc2_s905x4_4g.dtb
* sc2_s905x4_4g_1gbit.dtb
* sc2_s905x4_buzztv_u5_4g_1gbit.dtb
* sc2_s905x4_buzztv_x5.dtb
* sc2_s905x4_ugoos_am7.dtb
* sc2_s905x4_ugoos_x4.dtb
* sm1_s905d3_khadas_vim3l.dtb
* sm1_s905x3_2g.dtb
* sm1_s905x3_2g_1gbit.dtb
* sm1_s905x3_4g.dtb
* sm1_s905x3_4g_1gbit.dtb
* sm1_s905x3_bananapi_m2pro.dtb
* sm1_s905x3_bananapi_m5.dtb
* sm1_s905x3_beelink_gt1mini2.dtb
* sm1_s905x3_odroid_c4.dtb
* sm1_s905x3_odroid_c4_joystick.dtb
* sm1_s905x3_odroid_hc4.dtb

