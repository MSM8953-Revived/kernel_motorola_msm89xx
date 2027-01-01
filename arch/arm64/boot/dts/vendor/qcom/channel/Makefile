# SPDX-License-Identifier: GPL-2.0
DTC_FLAGS += -@ -p 1024

dtb-y += sdm632-channel-base.dtb

dtbo-y += sdm632-channel-dvt2-overlay.dtbo \
	sdm632-channel-evt-overlay.dtbo \
	sdm632-channel-na-dvt1b-overlay.dtbo \
	sdm632-channel-na-evt-overlay.dtbo \
	sdm632-channel-pvt-overlay.dtbo \
	sdm632-channel-pvta-overlay.dtbo \
	sdm632-channel-pvtb-overlay.dtbo \
	sdm632-channel-pvtc-overlay.dtbo \
	sdm632-channel-tmo-dvt-overlay.dtbo

$(foreach overlay,$(dtbo-y),$(eval $(overlay)-base := sdm632-channel-base.dtb))

always := $(dtb-y)
clean-files := *.dtb *.dtbo
