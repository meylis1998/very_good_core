# Using Icon Composer for App Icons

This project uses traditional asset catalog icons by default (`Assets.xcassets/AppIcon.appiconset`). If you're using **Xcode 26 or later**, you can optionally migrate to Apple's new **Icon Composer** workflow for modern Liquid Glass app icons.

## Requirements

- macOS Sequoia 15.3 or later
- Xcode 26 or later

## Migration Steps

### 1. Create Icon Composer Files

Open Icon Composer (included with Xcode 26) and create your app icons:

- **Production**: Save as `AppIcon.icon`
- **Development**: Save as `AppIcon-dev.icon`
- **Staging**: Save as `AppIcon-stg.icon`

### 2. Add to Project

Place your `.icon` files in this directory (`ios/Runner/`), at the same level as `Assets.xcassets`.

```
ios/Runner/
├── AppIcon.icon          # Production (add this)
├── AppIcon-dev.icon      # Development flavor (add this)
├── AppIcon-stg.icon      # Staging flavor (add this)
├── Assets.xcassets/      # Existing asset catalog
└── ...
```

### 3. Configure Xcode

1. In Xcode, drag your `.icon` files into the project navigator
2. For each build configuration, update **App Icon Set Name** (`ASSETCATALOG_COMPILER_APPICON_NAME`) to reference your `.icon` file (without the extension)

### 4. (Optional) Remove Legacy Icons

Once you've verified Icon Composer icons work correctly, you can optionally remove the legacy `AppIcon*.appiconset` folders from `Assets.xcassets`.

## Backward Compatibility

Icon Composer icons back-deploy to older iOS versions. However, some visual effects (like backgrounds and glass effects) may not render on iOS 16.x and earlier. Consider keeping the legacy asset catalog icons if your app supports older iOS versions.

## Learn More

- [Icon Composer](https://developer.apple.com/icon-composer/)
- [Creating your app icon using Icon Composer](https://developer.apple.com/documentation/xcode/creating-your-app-icon-using-icon-composer)
- [iOS App Icons Guidelines](https://developer.apple.com/design/human-interface-guidelines/app-icons)
