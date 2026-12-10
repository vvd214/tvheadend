include $(TOPDIR)/rules.mk

PKG_NAME:=tvheadend
PKG_VERSION:=2026-09-24
PKG_RELEASE:=8
PKG_LICENSE:=GPL-3.0
PKG_LICENSE_FILES:=LICENSE.md
PKG_BUILD_PARALLEL:=1
PKG_BUILD_FLAGS:=no-mips16
PKG_USE_MIPS16:=0

include $(INCLUDE_DIR)/package.mk
# GNU iconv is required for upstream filename handling. The 19.07
# libiconv-full has no transliteration tables, so do not abort on the
# iconv self-test (patch 090).
# Do not use the musl iconv stub on this older SDK.
ICONV_FULL_PREFIX:=$(STAGING_DIR)/usr/lib/libiconv-full
TARGET_CPPFLAGS += -I$(ICONV_FULL_PREFIX)/include
TARGET_CFLAGS += -I$(ICONV_FULL_PREFIX)/include
TARGET_LDFLAGS += -L$(ICONV_FULL_PREFIX)/lib -Wl,-rpath-link=$(ICONV_FULL_PREFIX)/lib

define Package/tvheadend
  SECTION:=multimedia
  CATEGORY:=Multimedia
  TITLE:=Tvheadend IPTV + DVB-T2 Lite (Buffalo / OpenWrt 19.07.9)
  URL:=https://github.com/vvd214/tvheadend
  USERID:=tvheadend:dvb
  DEPENDS:=+librt +libopenssl +libpcre2 +libffi +libiconv-full +zlib +curl +ca-bundle
endef

define Package/tvheadend/description
  USB LinuxDVB (DVB-T/T2), IPTV, M3U, HTTP streaming, HTSP, classic WebUI and XMLTV.
  OpenWrt upstream package snapshot pinned to 547f8bfaec9307d3ba59370159df792295593f59.
endef

TARGET_CFLAGS := $(filter-out -O%,$(TARGET_CFLAGS)) -Os -ffunction-sections -fdata-sections
TARGET_LDFLAGS += -Wl,--gc-sections
MAKE_FLAGS += OS=Linux LANGUAGES=en_US LANGUAGES-DOC=en_US
CONFIGURE_VARS += PLATFORM=linux
CONFIGURE_ARGS += \
	--platform=linux --arch=$(ARCH) --python=python3 \
	--disable-ccache --enable-iptv --enable-bundle --enable-zlib \
	--enable-pcre2 --disable-pcre --enable-linuxdvb --disable-dvbscan \
	--disable-ddci --disable-satip_server --disable-satip_client \
	--disable-hdhomerun_client --disable-hdhomerun_server --disable-hdhomerun_static \
	--disable-timeshift --disable-cardclient \
	--disable-cwc --disable-cccam --disable-capmt --disable-constcw \
	--disable-tvhcsa --disable-dvbcsa --disable-avahi --disable-trace \
	--disable-dbus_1 --disable-libsystemd_daemon \
	--disable-libav --disable-ffmpeg_static --disable-libx264 --disable-libx264_static \
	--disable-libx265 --disable-libx265_static --disable-libvpx --disable-libvpx_static \
	--disable-libtheora --disable-libtheora_static --disable-libvorbis --disable-libvorbis_static \
	--disable-libfdkaac --disable-libfdkaac_static --disable-libopus --disable-libopus_static \
	--disable-vaapi --disable-nvenc --disable-pcloud_cache \
	--disable-vue_build --disable-vue_cache --disable-execinfo --disable-uriparser --nowerror

ifeq ($(CONFIG_PKG_ASLR_PIE_NONE),y)
CONFIGURE_ARGS += --disable-pie
endif

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	git -C "$(TVH_LEGACY_SOURCE)" archive 547f8bfaec9307d3ba59370159df792295593f59 | tar -xf - -C $(PKG_BUILD_DIR)
	$(call Build/Patch)
	echo 'Tvheadend 4.3~20260924-openwrt6' > $(PKG_BUILD_DIR)/debian/changelog
	rm -rf $(PKG_BUILD_DIR)/src/webui/static/img/doc
	sed -i -e '/^CFLAGS[[:space:]]*+=[[:space:]]*-g/ s/-g//' -e 's/-O2 -D_FORTIFY_SOURCE=2/-Os/' $(PKG_BUILD_DIR)/Makefile
endef

define Package/tvheadend/conffiles
/etc/config/tvheadend
/etc/tvheadend
endef

define Package/tvheadend/install
	$(INSTALL_DIR) $(1)/usr/bin $(1)/etc/init.d $(1)/etc/config $(1)/etc/hotplug.d/dvb
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/build.linux/tvheadend $(1)/usr/bin/
	$(INSTALL_BIN) ./files/tv_grab_file $(1)/usr/bin/
	$(INSTALL_BIN) ./files/tvheadend.init $(1)/etc/init.d/tvheadend
	$(INSTALL_CONF) ./files/tvheadend.config $(1)/etc/config/tvheadend
	$(INSTALL_BIN) ./files/dvb.hotplug $(1)/etc/hotplug.d/dvb/50-tvheadend
endef

$(eval $(call BuildPackage,tvheadend))
