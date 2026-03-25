[IDA Help: Set function/item type](https://www.hex-rays.com/products/ida/support/idadoc/1361.shtml)  
[Igor’s tip of the week #51: Custom calling conventions](https://hex-rays.com/blog/igors-tip-of-the-week-51-custom-calling-conventions/)  

Scattered argument locations are not supported at this time.

| Calling Convention        | `__usercall` | `__userpurge` |
|---------------------------|--------------|---------------|
| Cleanup                   | Caller       | Callee        |
| Function Epilogue         | `ret`        | `ret N`       |
| Caller Stack Adjustment   | `add esp, N` | ` `           |
| Standard Analogue         | `__cdecl`    | `__stdcall`   |
| Allows Variadic Arguments | `true`       | `false`       |