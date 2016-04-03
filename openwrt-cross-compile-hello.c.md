openwrt cross compile hello.c

- write hello.c : vim hello.c
```c
#include <stdio.h>
    
int main()
{
    printf("hello openwrt~!\n");
    return 0;
}
```
- compile : /openwrt/staging_dir/toolchain-i386_i486_gcc-4.8-linaro_uClibc-0.9.33.2/bin/./i486-openwrt-linux-gcc -o hello hello.c

- copy to target : sudo scp hello 192.168.1.3:/root

- run : ./hello
