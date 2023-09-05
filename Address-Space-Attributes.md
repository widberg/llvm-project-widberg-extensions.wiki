## Pointer Size Address Space Attributes

[`-fms-extensions`](https://clang.llvm.org/docs/MSVCCompatibility.html)

[`__ptr32`](https://clang.llvm.org/docs/AttributeReference.html#ptr32)  
[`__ptr64`](https://clang.llvm.org/docs/AttributeReference.html#ptr64)  
[`__sptr`](https://clang.llvm.org/docs/AttributeReference.html#sptr)  
[`__uptr`](https://clang.llvm.org/docs/AttributeReference.html#uptr)  

## Segment Register Relative Pointer Attributes

[Memory references to specified segments](https://clang.llvm.org/docs/LanguageExtensions.html#memory-references-to-specified-segments)  
[Remove address space builtin function](https://clang.llvm.org/docs/LanguageExtensions.html#remove-address-space-builtin-function)  
[address-space](https://clang.llvm.org/docs/AttributeReference.html#address-space)  

| Segment Register | Test Macro | Attribute Macro | `address_space` |
| --- | --- | --- | --- |
| GS | `__SEG_GS` | `__seg_gs` | `__attribute__((address_space(256)))` |
| FS | `__SEG_FS` | `__seg_fs` | `__attribute__((address_space(257)))` |
| SS |  |  | `__attribute__((address_space(258)))` |