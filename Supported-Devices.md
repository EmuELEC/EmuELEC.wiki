Almost any Amlogic S905, S905x2, S905x3, S922x/A311D and variants these include:

S905/S905x/etc
* Many Android TV boxes with s905, s905x, etc
* [Hardkernel Odroid C2](https://www.hardkernel.com/shop/odroid-c2/)
* [Libre Computer Le Potato](https://libre.computer/products/boards/aml-s905x-cc/)

S905x2, S905x3, S922x/A311D
* [Hardkernel Odroid N2](https://www.hardkernel.com/shop/odroid-n2-with-2gbyte-ram/) (2GB CE edition/4gb also work)
* [Khadas VIM3](https://www.khadas.com/shop-vim3)
* [Beelink Gt-King](http://www.bee-link.com/portal.php?mod=view&aid=129) / [Gt-King Pro](http://www.bee-link.com/portal.php?mod=view&aid=132)
* [Beelink GS-King X](http://www.bee-link.com/portal.php?mod=view&aid=139)
* [Beelink GT1 Mini2](http://www.bee-link.com/portal.php?mod=view&aid=123) (S905x3)
* [Hardkernel Odroid C4](https://www.hardkernel.com/shop/odroid-c4/) (S905x3)
* Other TV boxes with S905x2, S905x3 and S922x/A311D chips

Rockchip
* [Odroid-GO Advance](https://www.hardkernel.com/shop/odroid-go-advance/) (v1.0 and V1.1 BE)
* [Odroid-GO Super](https://www.hardkernel.com/shop/odroid-go-super/) 
* [GameForce - Chi](https://gameforce.fun/?ref=emuelec) (Use coupon `EMUELEC` for a 5% off)

Although you may run into a few variants/boxes where it does not work.  

# ABOUT CHEAP DEVICES:  
Recently the market has been flooded with cloned/generic TV boxes that use known names like X88, H96, X96, S96, T95, with sub-models like king/Mini/Pro/Max/Max+/Pro+. These devices use many different internals, some of them even have [fake RAM](https://discourse.coreelec.org/t/x88-pro-x3-with-fake-4gb-ram/15921) or storage, your device will most likely boot to EmuELEC with the correct DTB (correct meaning the REAL RAM value) but some may only boot from USB and not SD, you may need to ask the seller to give you an updated firmware that has support for SD booting but please don't ask here for compatible firmware, we do not know where to get it. And some of them are not even using Amlogic SOC and some of them are not compatible with EmuELEC at all. If your device does boot into EmuELEC, note that you will most likely run into some problems, from WiFi/Ethernet not working, to the device not booting at all, so buyer beware.  

Also keep in mind some devices have a locked boot-loader (like MeCool and MiBox) unless you find a way to unlock it, these will not work with EmuELEC.

Support for S912 has been removed as of v4.0 this includes Pandora arcades (The ones that use S912), you can still use v3.9 for those.

Also note that if you are purchasing a device to run EmuELEC we recommend **not** to get a S912 variant(poor driver support and it will be removed in v4.0) and we **HIGHLY** recommend you get a device with at least 2GB of RAM (1GB of ram will give you a lot of issues). For more details, you can also watch this [EmuELEC Buying Guide](https://www.youtube.com/watch?v=ebdoKgUdUfg).

**There are no plans to expand to other SOCS at the moment.** But there is an unofficial version of [Neo-EmuELEC-H3](https://github.com/asakous/Neo-EmuELEC-H3) for H3 devices, but we do not offer technical support for it.


# SPECIAL NOTE: 

# EmuELEC is NOT in favor of companies that break licenses and violate copyright laws, we provide no support for these companies, for this reason **WE DO NOT SUPPORT PRE-MADE IMAGES! any image that comes with roms, pre-configured or is shiped pre-installed with any device is considered a pre-made image, in other words we only give support for images you download and you personally install from this github repo!** 

# Examples of devices that are not supported:
* Super Console X (all versions)
* Gamestick (all versions)
* Kinhank
* Retrostation (all versions)
* Powkiddy (all versions)
* Anbernic (all versions)
* Most OGA Clones (RGB10, RK2020, RG351P, etc)