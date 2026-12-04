![[week20-bench-test-prep.pdf]]

**Fuzzing *is a bit hard to test* probably wont show up in a major way**

# Practice Questions
## Exploitation

```c
void copyUserName (char userName []) { 
	char buffer [16]; 
	gets(buffer); 
	if(strcmp(buffer, userName)==0) {getPassword(userName );} 
} 
void loggedOn () { … }
```

*The code is run on 64-bit Linux, without stack canaries or ASLR. The stack, just before the call to gets, looks like this:*

```stack
buffer (byte 0 … 7) 
buffer (byte 8 … 15) 
Old RBP of function calling copyUserName 
Old RIP of function calling copyUserName
```

Assume you wanted to make the program directly execute loggedOn() (which is at address ‘LOGMEIN!’ = 0x4C4F474D45494E21) bypassing the password check. Ignore endianness (bytes are stored in the order written) and assume this system accepts all 64-bit addresses, including non-canonical ones. What ASCII input would you give the program?

### Answer
- Ignore endianness, so address goes last, rules out A
- Buffer is 16 bytes, so need to fill that out first of all
- Need to fill out the RBP too, 
- So, `AAAAAAAABBBBBBBB` -> buffer bytes, `DONTCARE` -> RBP bytes, `LOGMEIN!` -> RIP

## Forensics