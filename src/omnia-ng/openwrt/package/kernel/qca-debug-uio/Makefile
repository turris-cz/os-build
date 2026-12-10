include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/kernel.mk

PKG_NAME:=qca-debug-uio
PKG_RELEASE:=1
PKG_VERSION:=1.0.r40

PKG_SOURCE_URL:=https://git.codelinaro.org/clo/qsdk/oss/lklm/qca-debug-uio.git
PKG_SOURCE_PROTO:=git
PKG_SOURCE_VERSION:=e32b69cc41c11c46b03f0f4c3f5ea9fc90f2d6f4
PKG_MIRROR_HASH:=dc48e9270a586f1874ef022415b71ee84c6c81a875b28fb98289c504c1246801

include $(INCLUDE_DIR)/package.mk

define KernelPackage/$(PKG_NAME)
  SECTION:=kernel
  CATEGORY:=Kernel modules
  SUBMENU:=Network Support
  TITLE:=UIO debug driver
  DEPENDS:=
  FILES:=$(PKG_BUILD_DIR)/debug_uio.ko
  AUTOLOAD:=$(call AutoLoad,08,debug_uio)
endef

define KernelPackage/$(PKG_NAME)/Description
  UIO debug driver providing per-subsystem shared-memory debug channels
  to userspace.  Each registered subsystem gets a /dev/uioN device backed
  by an interrupt ring buffer (map 0) and a data ring buffer (map 1).
endef

define KernelPackage/$(PKG_NAME)/install
  $(INSTALL_DIR) $(1)/usr/bin
endef

define Build/Compile
	$(MAKE) -C "$(LINUX_DIR)" \
		CROSS_COMPILE="$(TARGET_CROSS)" \
		ARCH="$(LINUX_KARCH)" \
		M="$(PKG_BUILD_DIR)" \
		modules
endef

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include/qca-debug-uio
	$(CP) $(PKG_BUILD_DIR)/exports/debug_uio_public.h \
		$(1)/usr/include/qca-debug-uio/
endef

$(eval $(call KernelPackage,$(PKG_NAME)))
