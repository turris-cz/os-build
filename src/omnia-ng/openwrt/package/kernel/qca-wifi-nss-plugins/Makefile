include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/kernel.mk

PKG_NAME:=qca-wifi-nss-plugins
PKG_LICENSE:=ISC
PKG_RELEASE:=1
PKG_VERSION:=1.0.r40

# TODO: make common source package for this and mac80211
PKG_SOURCE_URL:=https://git.codelinaro.org/clo/qsdk/oss/src/qca-extns/wlan-open-extns.git
PKG_SOURCE_PROTO:=git
PKG_SOURCE_VERSION:=bed945092aef5c9799fcf946593620a751c902be
PKG_MIRROR_HASH:=7d20a6372f7098a9555ee483afdc96973e89b8cf1cac28e7802c10108a925f55

PKG_BUILD_DEPENDS :=
MAKE_OPTS:=

include $(INCLUDE_DIR)/package.mk

PLUGIN_DIR:=$(PKG_BUILD_DIR)/ath/plugin/qca-wifi-nss-plugins

define KernelPackage/qca-wifi-nss-plugins
 SECTION:=kernel
 CATEGORY:=Kernel modules
 SUBMENU:=Network Devices
 TITLE:=Wifi Plugin module
 DEPENDS:=+kmod-qca-nss-ecm +kmod-qca-nss-ppe \
	  +PACKAGE_kmod-ath12k:kmod-ath12k
 FILES:=$(PLUGIN_DIR)/qca-wifi-nss-plugins.ko
 AUTOLOAD:=$(call AutoLoad,54,qca-wifi-nss-plugins)
endef

define KernelPackage/qca-wifi-nss-plugins/Description
Kernel module for wifi plugins.
endef

EXTRA_CFLAGS+= \
			  -I$(STAGING_DIR)/usr/include/qca-nss-ecm \
			  -I$(STAGING_DIR)/usr/include/qca-nss-ppe \
			  -I$(STAGING_DIR)/usr/include/mac80211/uapi/linux

ifneq ($(CONFIG_PACKAGE_kmod-ath),)
MAKE_OPTS+=QCA_WIFI_NSS_PLUGINS_OPEN_PROFILE_ENABLE=y
endif

MAKE_OPTS+=QCA_WIFI_NSS_PLUGINS_ECM_FSE=y
MAKE_OPTS+=QCA_WIFI_NSS_PLUGINS_ECM_NL=y
MAKE_OPTS+=QCA_WIFI_NSS_PLUGINS_ECM_WIFI_CLASSIFIER=y
MAKE_OPTS+=QCA_WIFI_NSS_PLUGINS_MSCS=y
MAKE_OPTS+=QCA_WIFI_NSS_PLUGINS_PPE=y
MAKE_OPTS+=QCA_WIFI_NSS_PLUGINS_PPEDS=y
EXTRA_CFLAGS+= -Wall -Werror

define Build/Compile
	$(KERNEL_MAKE) $(strip $(MAKE_OPTS)) \
		M="$(PLUGIN_DIR)" \
		EXTRA_CFLAGS="$(EXTRA_CFLAGS)" \
		modules
endef

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include/qca-wifi-nss-plugins
endef

$(eval $(call KernelPackage,qca-wifi-nss-plugins))
