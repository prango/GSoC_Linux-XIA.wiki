> ######NOTE : Will be Updating very frequently.  

These references and macros lists are for my understanding and will help me convert my code to kernel space. If there  a problem in some definations or Do let me know. :) 

## References:
1. https://www.kernel.org/doc/Documentation/CodingStyle



## MACROS
These are some documented MACROS used in LINUX-XIA source code.

####_be32 
```c
typedef __u32 __bitwise __be32;
```

####likely(x)
```c
#define likely(x)       __builtin_expect((x),1)
#define unlikely(x)     __builtin_expect((x),0)

```
These are macros that give hints to the compiler about which way a branch may go. The macros expand to GCC specific extensions, if they're available.GCC uses these to to optimize for branch prediction.
