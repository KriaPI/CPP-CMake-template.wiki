* Introduction
* Enabling sanitizers
* notes

This template supports the use of _AddressSanitizer_, _UndefinedBehaviorSanitizer_ and _ThreadSanitizer_. These can be enabled by changing the Cmake cache variables `ENABLE_ASAN`, `ENABLE_UBSAN` and `ENABLE_TSAN` to `ON`. Note that MSVC only supports AddressSanitizer.