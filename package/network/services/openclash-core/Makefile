# SPDX-License-Identifier: GPL-2.0-only
#
# Tiny glue package: OpenClash 0.48 expects its core at /etc/openclash/core/clash_meta,
# while the mihomo package installs the binary at /usr/libexec/mihomo.
# On first boot (uci-defaults) link the two so OpenClash works out of the box.

include $(TOPDIR)/rules.mk

PKG_NAME:=openclash-core
PKG_VERSION:=1
PKG_RELEASE:=1

include $(INCLUDE_DIR)/package.mk

define Package/openclash-core
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Web Servers/Proxies
  TITLE:=Link mihomo core into OpenClash
  DEPENDS:=+luci-app-openclash +mihomo
endef

define Package/openclash-core/description
 Links /usr/libexec/mihomo (from the mihomo package) to /etc/openclash/core/clash_meta on first boot.
endef

define Build/Configure
endef

define Build/Compile
endef

define Package/openclash-core/install
	$(INSTALL_DIR) $(1)/etc/uci-defaults
	$(INSTALL_BIN) ./files/99-openclash-core $(1)/etc/uci-defaults/99-openclash-core
endef

$(eval $(call BuildPackage,openclash-core))
