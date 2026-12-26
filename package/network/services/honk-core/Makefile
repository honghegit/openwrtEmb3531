# SPDX-License-Identifier: GPL-2.0-only

include $(TOPDIR)/rules.mk

PKG_NAME:=honk-core
PKG_VERSION:=0.1.0-beta.7
PKG_RELEASE:=1

PKG_SOURCE:=honk-core-v$(PKG_VERSION)-aarch64-unknown-linux-musl-full.tar.gz
PKG_SOURCE_URL:=https://github.com/daeuniverse/honk/releases/download/v$(PKG_VERSION)/
PKG_HASH:=27f7ec240766f0147f309dcd46393bb8a20c7661140523a202574d89309e398d

PKG_LICENSE:=GPL-3.0-or-later
PKG_MAINTAINER:=honghegit

include $(INCLUDE_DIR)/package.mk

define Package/honk-core
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Web Servers/Proxies
  TITLE:=honk-core eBPF transparent proxy
  DEPENDS:=@aarch64
  URL:=https://github.com/daeuniverse/honk
endef

define Package/honk-core/description
 honk-core is a dae-like transparent proxy that attaches eBPF/TC programs.
 Runtime requirements (all included by the [proxy] build group):
   - CONFIG_KERNEL_DEBUG_INFO_BTF (/sys/kernel/btf/vmlinux)
   - kmod-sched-core (sch_ingress / clsact) and kmod-sched-bpf (cls_bpf / act_bpf)
   - kmod-tun, cgroup2 + bpffs
 The configuration file is /etc/honk/config.dae (not shipped; copy your own).
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	gzip -dc $(DL_DIR)/$(PKG_SOURCE) | tar -xf - -C $(PKG_BUILD_DIR) --strip-components=1
endef

define Build/Configure
endef

define Build/Compile
endef

define Package/honk-core/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/honk-core $(1)/usr/bin/honk-core
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/honk-core.init $(1)/etc/init.d/honk-core
endef

$(eval $(call BuildPackage,honk-core))
