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

| Segment Register | `address_space` | Test Macro | Attribute Macro |
| --- | --- | --- | --- |
| GS | `__attribute__((address_space(256)))` | `__SEG_GS` | `__seg_gs` |
| FS | `__attribute__((address_space(257)))` | `__SEG_FS` | `__seg_fs` |
| SS | `__attribute__((address_space(258)))` |  |  |

Pointers with these attributes will be relative to the corresponding segment register. The attribute macros expand to the corresponding `__attribute__((address_space(X)))` attribute and the test macro indicates support, this is for GCC compatibility.