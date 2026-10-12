#
# Copyright (C) 2026 CZ.NIC z.s.p.o. (http://www.nic.cz/)
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=qca-nss-fw-eip
PKG_VERSION:=3.3
PKG_RELEASE:=1

include $(INCLUDE_DIR)/package.mk

define Package/qca-nss-fw-eip-al
  SECTION:=firmware
  CATEGORY:=Firmware
  DEPENDS:=@TARGET_ipq95xx
  TITLE:=EIP197 firmware binaries - al
  PROVIDES:=qca-nss-fw-eip
endef

define Package/qca-nss-fw-eip-al/description
This package contains the NSS EIP197 firmwares (al) for QCA chipset
endef

define Build/Compile
endef

define Package/qca-nss-fw-eip-al/install
	$(INSTALL_DIR) $(1)/lib/firmware
	$(INSTALL_DATA) \
		./files/ifpp.bin \
		./files/ipue.bin \
		./files/ofpp.bin \
		./files/opue.bin \
		$(1)/lib/firmware/
endef

$(eval $(call BuildPackage,qca-nss-fw-eip-al))
