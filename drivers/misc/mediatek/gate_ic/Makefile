#
# Copyright (C) 2015 MediaTek Inc.
#
# This program is free software: you can redistribute it and/or modify
# it under the terms of the GNU General Public License version 2 as
# published by the Free Software Foundation.
#
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
# GNU General Public License for more details.
#
obj-$(CONFIG_RT4831A_I2C) += rt4831a_drv.o
ifneq ($(filter y m,$(CONFIG_RT4831A_I2C)),)
ccflags-y += -I$(DEVICE_MODULES_PATH)/drivers/leds/
endif