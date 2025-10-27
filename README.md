# Setup

```bash
npm ci
```

```bash
cd ios && bundle install && cd ..
```

```bash
cd ios && RCT_NEW_ARCH_ENABLED=1 bundle exec pod repo update && cd ..
```

```bash
cd ios && RCT_NEW_ARCH_ENABLED=1 bundle exec pod install && cd ..
```

# Run

> **IMPORTANT!** Don't run `react-native run-android`!

1. Open Android Studio
2. Click "Sync Project with Gradle Files"
3. Error:

```
CMake Error in CMakeLists.txt:
Imported target "react-native-nitro-modules::NitroModules" includes
non-existent path
```

After running `react-native run-android`, the error doesn't reproduce. However, other errors appear.
