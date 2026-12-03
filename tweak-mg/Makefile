PACKAGE_VERSION = 0.5.12-beta
ARCHS = arm64 arm64e
TARGET := iphone:clang:16.5:15.0

include $(THEOS)/makefiles/common.mk

TWEAK_NAME = ChangeInfoIosMG
ChangeInfoIosMG_FILES = Tweak.xm fishhook.c
ChangeInfoIosMG_CFLAGS = -fobjc-arc -Wno-error -Wno-deprecated-declarations
ChangeInfoIosMG_FRAMEWORKS = Foundation CoreFoundation UIKit IOKit SystemConfiguration CoreLocation WebKit AdSupport Security AVFoundation CoreMedia CoreVideo CoreImage CoreMotion
ChangeInfoIosMG_WEAK_FRAMEWORKS = CoreTelephony DeviceCheck AppTrackingTransparency PushKit Photos

include $(THEOS_MAKE_PATH)/tweak.mk
