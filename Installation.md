# Installation

**[日本語版](Installation_JP)**

## Via Git URL (Recommended)

```
https://github.com/cushionA/ObjectDataContainer.git#package
```

1. Open **Window > Package Manager**
2. Click **+** > **Add package from git URL...**
3. Paste the URL above
4. Click **Add**

## Requirements

| Dependency | Minimum Version |
|------------|----------------|
| Unity | 6000.0+ |
| Burst | 1.8.23+ |
| Collections | 2.4.3+ |
| Mathematics | 1.3.2+ |

These dependencies are automatically resolved by the Package Manager.

## Verify Installation

After installation, check that:
1. No compilation errors in the Console
2. `ODC.Runtime` namespace is available in your scripts
3. `[ContainerSetting]` attribute is recognized (from `ODC.Attributes`)

## Updating

To update to the latest version, remove the package and re-add it from the git URL, or use the **Update** button in Package Manager.
