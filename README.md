# Palladium Prebuilts for BenzeneOS

This repo contains prebuilt Palladium APKs for integration into BenzeneOS.

## Building APKs

1. Clone and build Palladium:
```bash
git clone https://github.com/BenzeneOS/Palladium.git
cd Palladium
# Follow build instructions in Palladium README
```

2. Sign APKs with your release key:
```bash
apksigner sign --ks /path/to/release.keystore --out signed/TrichromeLibrary.apk out/palladium/apks/TrichromeLibrary64.apk
apksigner sign --ks /path/to/release.keystore --out signed/TrichromeChrome.apk out/palladium/apks/TrichromeChrome64.apk
apksigner sign --ks /path/to/release.keystore --out signed/TrichromeWebView.apk out/palladium/apks/TrichromeWebView64.apk
apksigner sign --ks /path/to/release.keystore --out signed/PalladiumConfig.apk out/palladium/apks/VanadiumConfig.apk
```

3. Copy to this repo:
```bash
cp signed/TrichromeLibrary.apk prebuilt/arm64/
cp signed/TrichromeChrome.apk prebuilt/arm64/
cp signed/TrichromeWebView.apk prebuilt/arm64/
cp signed/PalladiumConfig.apk prebuilt/
```

## Integration

Add to your BenzeneOS device makefile:
```makefile
PRODUCT_PACKAGES += \
    TrichromeLibrary \
    TrichromeChrome \
    TrichromeWebView \
    PalladiumConfig
```
