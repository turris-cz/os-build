include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/kernel.mk

PKG_NAME:=qca-nss-debug
PKG_RELEASE:=1
PKG_VERSION:=1.0.r40

PKG_SOURCE_URL:=https://git.codelinaro.org/clo/qsdk/oss/lklm/nss-ppe.git
PKG_SOURCE_PROTO:=git
PKG_SOURCE_VERSION:=2643ee23ccf7bc9fbe03c1268d8d1dc4846a0b72
PKG_MIRROR_HASH:=f2b34e3ab4a0625bd69c813275fdf956eea8a8cd6f6e7c22698439714887602e

PKG_BUILD_DEPENDS :=
MAKE_OPTS:=

include $(INCLUDE_DIR)/package.mk

ifeq ($(CONFIG_TARGET_ipq),y)
subtarget:=$(SUBTARGET)
else
subtarget:=$(CONFIG_TARGET_BOARD)
endif

define KernelPackage/qca-nss-debug
  SECTION:=kernel
  CATEGORY:=Kernel modules
  SUBMENU:=Network Devices
  TITLE:=Kernel driver for NSS debug infra
  DEPENDS:=@TARGET_ipq95xx||TARGET_ipq53xx||TARGET_ipq54xx||TARGET_ipq96xx||TARGET_ipq52xx
  FILES:=$(PKG_BUILD_DIR)/nss_debug/qca-nss-debug.ko
  AUTOLOAD:=$(call AutoLoad,30,qca-nss-debug)
endef

define KernelPackage/qca-nss-debug/Description
Kernel module for NSS debug
endef

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include/qca-nss-debug
	$(CP) $(PKG_BUILD_DIR)/nss_debug/exports/* $(1)/usr/include/qca-nss-debug/
endef

define Build/Compile
	$(KERNEL_MAKE) $(strip $(MAKE_OPTS)) \
		M="$(PKG_BUILD_DIR)" \
		EXTRA_CFLAGS="$(EXTRA_CFLAGS)" \
		SoC="$(subtarget)" \
		modules
endef

$(eval $(call KernelPackage,qca-nss-debug))
