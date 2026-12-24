#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#
# zigbee-rs-hub itself is MIT OR Apache-2.0. The package installs the
# project's signed release binary (static, musl, armv7 hard-float) as
# published: it needs Rust 1.97 or later, newer than the Rust of the
# OpenWrt 24.10 and 25.12 feeds, so it is not built here.

include $(TOPDIR)/rules.mk

PKG_NAME:=zigbee-rs-hub
PKG_VERSION:=0.7.5
PKG_RELEASE:=1

PKG_SOURCE:=zigbee-rs-hub-$(PKG_VERSION)-linux-armv7
PKG_SOURCE_URL:=https://github.com/faronov/zigbee-rs-hub/releases/download/hub-v$(PKG_VERSION)/
# the release's SHA256SUMS and its signed statement in image-signatures.json
PKG_HASH:=c3c09c7035834a0210938a1ffd7409f11bad47469767a228c712e624dcd9b414

PKG_MAINTAINER:=faronov <faronov@gmail.com>
PKG_LICENSE:=MIT Apache-2.0

include $(INCLUDE_DIR)/package.mk

# the release binary is installed byte for byte (its SHA-256 stays checkable)
STRIP:=:
RSTRIP:=:

define Package/zigbee-rs-hub
  SECTION:=openlumi
  CATEGORY:=OpenLumi
  SUBMENU:=Apps
  TITLE:=zigbee-rs hub: Zigbee coordinator with web UI and API
  URL:=https://github.com/faronov/zigbee-rs-hub
  DEPENDS:=@(arm_v7&&HAS_FPU)
endef

define Package/zigbee-rs-hub/description
  The zigbee-rs hub: device engine, web UI, WebSocket API, MQTT bridge,
  automations and backups, with the gateway's JN5169 radio (the zigate
  backend needs the Hub NCP firmware image on the radio) or another
  supported coordinator. Off until enabled in /etc/config/zigbee-rs-hub;
  it refuses to start while zigbee2mqtt or zesp32 use the same radio.
endef

define Package/zigbee-rs-hub/conffiles
/etc/config/zigbee-rs-hub
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	$(CP) $(DL_DIR)/$(PKG_SOURCE) $(PKG_BUILD_DIR)/zigbee-rs-hub
endef

define Build/Compile
endef

define Package/zigbee-rs-hub/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/zigbee-rs-hub $(1)/usr/bin/zigbee-rs-hub
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/zigbee-rs-hub.init $(1)/etc/init.d/zigbee-rs-hub
	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) ./files/zigbee-rs-hub.config $(1)/etc/config/zigbee-rs-hub
	$(INSTALL_DIR) $(1)/lib/upgrade/keep.d
	$(INSTALL_DATA) ./files/zigbee-rs-hub.keep $(1)/lib/upgrade/keep.d/zigbee-rs-hub
endef

$(eval $(call BuildPackage,zigbee-rs-hub))
