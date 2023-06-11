Welcome to the rtn-centered-text-swift-lib wiki!

Process:

1. After getting the module working in fabric looks like this:
   
   ![image](https://github.com/mfazekas/rtn-centered-text-swift-lib/assets/52435/fdf994e5-902c-4f59-91cd-50a9ea735f06)

   Xcode: 14.3.1, commit: 78e3f330eef4dcb068abfa7cbaa6df90e07a8ac7

2. Adding a swift file:

   Just added a simple .swift file.


   ```sh
   RCT_NEW_ARCH_ENABLED=1 pod install
   ```

   But then running I'm getting this error
  
   ```
   ...
   [!] The following Swift pods cannot yet be integrated as static libraries:

   The Swift pod `rtn-centered-text-swift-lib` depends upon `React-Fabric`, `React-graphics`, `React-utils`, and `React-debug`, which do not    define modules. To opt into those targets generating module maps (which is necessary to import them from Swift when building as static libraries), you may set `use_modular_headers!` globally in your Podfile, or specify `:modular_headers => true` for particular dependencies.
   ```