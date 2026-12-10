include $(TOPDIR)/rules.mk

PKG_NAME:=tvheadend
PKG_VERSION:=$(TVH_LITE_VERSION)
PKG_RELEASE:=2
PKG_LICENSE:=GPL-3.0-or-later
PKG_LICENSE_FILES:=LICENSE.md
PKG_BUILD_PARALLEL:=1
PKG_BUILD_FLAGS:=no-mips16

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/nls.mk

define Package/tvheadend
  SECTION:=multimedia
  CATEGORY:=Multimedia
  TITLE:=Tvheadend IPTV + DVB-T2 Lite for XY-C5
  URL:=https://github.com/vvd214/tvheadend
  USERID:=tvheadend:dvb
  DEPENDS:=+librt +libopenssl +zlib +libpcre2 +curl +ca-bundle $(ICONV_DEPENDS)
endef

define Package/tvheadend/description
  USB LinuxDVB (DVB-T/T2), IPTV HTTP/UDP, M3U networks, HTTP streaming, HTSP,
  XMLTV and classic WebUI. No transcoding, SAT-IP, HDHomeRun, timeshift or SoftCAM.
endef

TARGET_CFLAGS := $(filter-out -O%,$(TARGET_CFLAGS)) -Os -ffunction-sections -fdata-sections
TARGET_LDFLAGS += -Wl,--gc-sections
MAKE_FLAGS += OS=Linux LANGUAGES=en_US
CONFIGURE_VARS += PLATFORM=linux
CONFIGURE_ARGS += \
	--platform=linux --arch=$(ARCH) --python=python3 \
	--disable-ccache --enable-iptv --enable-bundle --enable-zlib \
	--enable-pcre2 --disable-pcre --enable-linuxdvb --disable-dvbscan \
	--disable-ddci --disable-satip_server --disable-satip_client \
	--disable-hdhomerun_client --disable-hdhomerun_server --disable-hdhomerun_static \
	--disable-timeshift --disable-tsfile --disable-cardclient \
	--disable-cwc --disable-cccam --disable-capmt --disable-constcw --disable-tvhcsa \
	--disable-avahi --disable-trace --disable-dbus_1 --disable-libsystemd_daemon \
	--disable-libav --disable-ffmpeg_static --disable-libx264 --disable-libx264_static \
	--disable-libx265 --disable-libx265_static --disable-libvpx --disable-libvpx_static \
	--disable-libtheora --disable-libtheora_static --disable-libvorbis --disable-libvorbis_static \
	--disable-libfdkaac --disable-libfdkaac_static --disable-libopus --disable-libopus_static \
	--disable-vaapi --disable-nvenc --disable-vue_build --disable-vue_cache \
	--disable-pcloud_cache --disable-execinfo --disable-uriparser --nowerror

ifeq ($(CONFIG_PKG_ASLR_PIE_NONE),y)
CONFIGURE_ARGS += --disable-pie
endif

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	git -C "$(TVH_LITE_SOURCE)" archive $(TVH_LITE_SOURCE_SHA) | tar -xf - -C $(PKG_BUILD_DIR)
	echo 'Tvheadend $(TVH_LITE_VERSION)' > $(PKG_BUILD_DIR)/debian/changelog
	rm -rf $(PKG_BUILD_DIR)/src/webui/static/img/doc
	# MIPS32 lacks native 64-bit __sync operations; use upstream mutex fallback.
	# musl time_t is also 64-bit on this target.
	sed -i -e 's/^#if ENABLE_ATOMIC64/#if 0/' -e 's/^#if ENABLE_ATOMIC_TIME_T/#if 0/' $(PKG_BUILD_DIR)/src/atomic.h
	# Keep SDK optimization and hardening flags instead of upstream debug/-O2.
	sed -i -e '/^CFLAGS[[:space:]]*+=[[:space:]]*-g/d' -e 's/-O2 -D_FORTIFY_SOURCE=2//' $(PKG_BUILD_DIR)/Makefile
endef

define Package/tvheadend/conffiles
/etc/config/tvheadend
/etc/tvheadend
endef

define Package/tvheadend/install
	$(INSTALL_DIR) $(1)/usr/bin $(1)/etc/init.d $(1)/etc/config $(1)/etc/hotplug.d/dvb
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/build.linux/tvheadend $(1)/usr/bin/
	$(INSTALL_BIN) ./files/tv_grab_file $(1)/usr/bin/tv_grab_file
	$(INSTALL_BIN) ./files/tvheadend.init $(1)/etc/init.d/tvheadend
	$(INSTALL_CONF) ./files/tvheadend.config $(1)/etc/config/tvheadend
	$(INSTALL_BIN) ./files/dvb.hotplug $(1)/etc/hotplug.d/dvb/50-tvheadend
endef

$(eval $(call BuildPackage,tvheadend))
