# rk3506-ubuntu 

# Ubuntu 24.04.4 with 4.2-inch reflective touchscreen display The Osptek YDP420HT004-V3

https://www.aliexpress.com/item/1005012677585792.html

https://wiki.luckfox.com/assets/images/Luckfox-Lyra-Zero-W-inter-89137eb10d92d9ce409d5328aafd2eb0.webp

<img width="790" height="1200" alt="image" src="https://github.com/user-attachments/assets/f8ee8cd9-c1d7-4adf-a40f-24b3b0941994" />


```
Red	3V3		3V3			VSYS
Yellow	I2C-SDA		RMIO0	A0		VSYS
Orange	I2C-SCL		RMIO1	A1		GND
			RMIO2	A2	C6	RMIO22	UART_TX
			GND		C7	RMIO23	UART_RX
			RMIO3	A3	B6	RMIO14
Purple	TP_INT		RMIO4	A4		GND
White	TP_RST		RMIO5	A5	B5	RMIO13
			3V3		B4	RMIO12
			RMIO6	A6		GND
			RMIO7	A7	B3	RMIO11
			RMIO8	B0	B2	RMIO10
			GND		B1	RMIO9
			RMIO24	B1	D3	RMIO31		DISP-CS		Orange
			RMIO25	B2		GND		GND		Black
			RMIO26	B3	D2	RMIO30		DISP-MOSI	Blue
			RMIO27	C2		GND		GND		Black
			RMIO16	C0	D1	RMIO29		DISP-SCK	Yellow
			RMIO28	C3	C1	RMIO17		DISP-DC(RS)	Gray		
			GND		C2	RMIO18		DISP-RESET	White

21 fpc to DIP 2.54
Adapter

GND		Black			GND
TP_INT		Purple			GPIO12			1
TP_SCL		Orange			GPIO9			2
TP_SDA		Yellow			GPIO8			3
TP_RST		White			GPIO11			4
GND		Black			GND
RS		Gray			GPIO6			5	used as DC
3V3		Red			3V3
TE		Brown			GPIO7				Not needed
DC			Not used
CS		Orange			GPIO5			6
SCK		Yellow			GPIO2			7
SDI		Blue			GPIO3			8
RESET		White			GPIO10			9			
```

```
evtest is already the newest version (1:1.35-1).
The following packages were automatically installed and are no longer required:
  libgl1-amber-dri libglapi-amber libllvm19 libwayland-server0 libxcb-dri2-0
Use 'apt autoremove' to remove them.


apt -y update; apt -y install i2c-tools evtest


# evtest
No device specified, trying to scan all of /dev/input/event*
Available devices:
/dev/input/event0:      bt-powerkey
/dev/input/event1:      0-0038 generic ft5x06 (01)
Select the device event number [0-1]: 

```

./kernel-6.1/arch/arm/boot/dts/rk3506b-luckfox-lyra-zero-w-sd.dts

```
// SPDX-License-Identifier: (GPL-2.0+ OR MIT)
/*
 * Copyright (c) 2024 Rockchip Electronics Co., Ltd.
 */

/dts-v1/;

#include "rk3506-luckfox-lyra-ultra.dtsi"

/ {
	model = "Luckfox Lyra Zero W";
	compatible = "rockchip,rk3506g-demo-display-control", "rockchip,rk3506";

	chosen {
		bootargs = "earlycon=uart8250,mmio32,0xff0a0000 console=tty1 console=ttyFIQ0 root=/dev/mmcblk0p3 rootfstype=ext4 rootwait snd_aloop.index=7 snd_aloop.use_raw_jiffies=1";
	};

	wireless_bluetooth: wireless-bluetooth {
		compatible = "bluetooth-platdata";
		BT,power_gpio = <&gpio1 RK_PC5 GPIO_ACTIVE_HIGH>;
		status = "okay";
	};
};

/**********media**********/
&mmc {
	/* For SDMMC */
	max-frequency = <52000000>;
	bus-width = <4>;
	no-sdio;
	no-mmc;
	cap-mmc-highspeed;
	cap-sd-highspeed;
	cd-gpios = <&gpio1 RK_PB6 GPIO_ACTIVE_LOW>; //det
	disable-wp;
	//sd-uhs-sdr104;
	pinctrl-names = "default";
	pinctrl-0 = <&sdmmc_clk_pins &sdmmc_cmd_pins &sdmmc_bus4_pins &sdmmc_det &sdmmc_pwren>;
	vqmmc-supply = <&vcc_3v3>;
	vmmc-supply = <&vcc_3v3>;
	status = "okay";
};

&fspi {
	status = "okay";

	flash@0 {
		compatible = "spi-nand";
		reg = <0>;
		spi-max-frequency = <80000000>;
		spi-rx-bus-width = <4>;
		spi-tx-bus-width = <1>;
	};
};

/**********display**********/
&cma {
	size = <0x1000000>;
};

&dsi {
	status = "disabled";
};

&dsi_dphy {
	status = "disabled";
};

&dsi_in_vop {
	status = "disabled";
};

&route_dsi {
	status = "disabled";
};

&dsi_panel {
	status = "disabled";
};

/**********ethernet**********/
&gmac1 {
	status = "disabled";
};

&mdio1 {
	status = "disabled";
};

/**********usb**********/
&usb20_otg0 {
	dr_mode = "peripheral";
	status = "okay";
};

&usb20_otg1 {
	dr_mode = "host";
	status = "okay";
};

&pinctrl {
	tft {
		tft_pins: tft-pins {
			rockchip,pins = <0 RK_PA2 RK_FUNC_GPIO &pcfg_pull_none>, // reset
					<0 RK_PA3 RK_FUNC_GPIO &pcfg_pull_none>; // dc
		};
	};

	touch {
		tp_pins: tp-pins {
			/* TODO: Update bank/pin numbers to match your actual TP_INT and TP_RST wiring */
			rockchip,pins = <0 RK_PA4 RK_FUNC_GPIO &pcfg_pull_up>,   // TP_INT
					<0 RK_PA5 RK_FUNC_GPIO &pcfg_pull_none>; // TP_RST
		};
	};

};

&spi0 {
	pinctrl-names = "default";
	pinctrl-0 = <&rm_io29_spi0_clk &rm_io30_spi0_mosi &rm_io31_spi0_csn0>;

	status = "okay";

	tft: st7305@0 {
		#address-cells = <1>;
		#size-cells = <1>;

		pinctrl-names = "default";
		pinctrl-0 = <&tft_pins>;

		// compatible = "osptek,ydp154h008-v3";
		// compatible = "osptek,ydp213h001-v3";
		// compatible = "osptek,ydp290h001-v3";
		// compatible = "osptek,ydp420h001-v3";
		compatible = "swi,lhf420tb-f07";
		
		spi-max-frequency = <50000000>;
		reg = <0>;

		reset-gpios = <&gpio0 RK_PC2 GPIO_ACTIVE_HIGH>;
		dc-gpios = <&gpio0 RK_PC1 GPIO_ACTIVE_HIGH>;

		status = "okay";
	};
};

&i2c0 {
	pinctrl-names = "default";
	pinctrl-0 = <&rm_io1_i2c0_scl &rm_io0_i2c0_sda>;
	clock-frequency = <400000>;
	status = "okay";

	touchscreen@38 {
		compatible = "focaltech,ft6236";
		reg = <0x38>;

		pinctrl-names = "default";
		pinctrl-0 = <&tp_pins>;

		/* TODO: Match interrupt-parent, interrupts, and reset-gpios to your wired pins */
		interrupt-parent = <&gpio0>;
		interrupts = <RK_PA4 IRQ_TYPE_EDGE_FALLING>;
		reset-gpios = <&gpio0 RK_PA5 GPIO_ACTIVE_LOW>;

		touchscreen-size-x = <400>;
		touchscreen-size-y = <300>;

		/* Uncomment if touch axes need adjustment */
		/* touchscreen-inverted-x; */
		/* touchscreen-inverted-y; */
		/* touchscreen-swapped-x-y; */
	};
};

```



```
Change display dither method

enum {
	DITHER_TYPE_NONE,
	DITHER_TYPE_BAYER_4X4,
	DITHER_TYPE_BAYER_16X16,
	DITHER_TYPE_MAX,
};
File
/sys/devices/platform/ff120000.spi/spi_master/spi0/spi0.0/config/dither_type

None
echo 0 > /sys/devices/platform/ff120000.spi/spi_master/spi0/spi0.0/config/dither_type

4x4
echo 1 > /sys/devices/platform/ff120000.spi/spi_master/spi0/spi0.0/config/dither_type

16x16
echo 2 > /sys/devices/platform/ff120000.spi/spi_master/spi0/spi0.0/config/dither_type
```

# ST7305 DRM Display Driver developed by

hua.zheng@embeddedboys.com

https://github.com/IotaHydrae/st7305-kernel-drivers

SDK Usage

```
[prepare]
Use either a docker Ubuntu 22.04 or Ubuntu 22.04 environment

Install dependency packages.

sudo apt update

sudo apt-get update && sudo apt-get install git ssh make gcc libssl-dev \
liblz4-tool expect expect-dev g++ patchelf chrpath gawk texinfo chrpath \
diffstat binfmt-support qemu-user-static live-build bison flex fakeroot \
cmake gcc-multilib g++-multilib unzip device-tree-compiler ncurses-dev \
libgucharmap-2-90-dev bzip2 expat gpgv2 cpp-aarch64-linux-gnu libgmp-dev \
libmpc-dev bc python-is-python3 python2 

sudo ln -sf /usr/bin/python2 /usr/bin/python 

[build instructions]
git clone -b st7305-touch https://github.com/markbirss/rk3506-ubuntu.git

cd rk3506-ubuntu/device/rockchip/.chips/rk3506
ln -s .chips/rk3506 ../../rk3506
ln -s .chips/rk3506 ../../.chip
cd ../../../../

# sha256sum
# 231554183fc807b066c33633b1b6066b800d830c6435e533597f659300c24a25  ubuntu_24.04.4.tar.gz

git clone https://github.com/markbirss/ubuntu_24.04.4.git
cd ubuntu_24.04.4
rm -fr .git
7z x ubuntu_24.04.4.7z.001

rm -f ubuntu_24.04.4.7z.*

mv ubuntu_24.04.4.tar.gz ../
cd ../
mkdir ubuntu
mv ubuntu_24.04.4.tar.gz ubuntu/ubuntu_24.04.3.tar.gz

#./build.sh lunch
# sudo ./build.sh
# sudo ./rkflash.sh update

```

U8G2 Touch Test with RP2040

https://github.com/markbirss/U8g2_test/tree/touch


#IMPORTANT NOTE
This SDK is provided for non commercial use only

UBUNTU require official autorization for commerical use

This SDK is provided without any warranty
Use at your own risk

Support my work and consider **buying  me a coffee**

https://buymeacoffee.com/mark.birss
