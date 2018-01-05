### **Syntax**
```
TokenListToken Structure {
    align 1;
    PTR Next;
    BYTE Type;
    UINT64 Start;
    UINT64 Length;
}
```
### **Members**

**Next**

> Points to the next TokenListToken Structure

**Type**

> Type identifier

**Start**

> The beginning of the token

**Length**

> The length of the token