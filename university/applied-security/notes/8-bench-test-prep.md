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
### Notes
1. Might as to write it in
## Forensics
***You are called to a crime scene to carry out a forensics investigation in the UK. Assume that you find a fully-patched Windows 11 laptop fully powered down. Bitlocker full-disk encryption is configured to use a passphrase to unlock the device. Can you (i) (assuming the passphrase is sufficiently complex) use the “undelete” function to recover the passphrase and (ii) is there a legal way to gain access?***

(i) No, the passphrase is never stored to disk and further, undeleting would require the derived decryption key to access the filesystem in the first place. 
(ii) Yes, RIPA 2000 (Part III, s.49) can compel the suspect to reveal it.

i) Undeleting requires the raw file-system, in this case we wouldn't have it
ii) RIPA allows for compelling of 