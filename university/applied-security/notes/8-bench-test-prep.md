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

(i) No, the passphrase is never stored to disk and further, undeleting would require the derived decryption key to access the filesystem in the first place. 
(ii) Yes, RIPA 2000 (Part III, s.49) can compel the suspect to reveal it.

i) Undeleting requires the raw file-system, in this case we wouldn't have it
ii) RIPA allows for compelling of passkeys

## IoT & Forensics

### Question 1
(i) You can easily obtain a legal order for the video footage from the cloud provider. 
-> *Unknown company, limited diplomatic contact*, probably not easy

(ii) The SD card must be imaged through a write blocker to avoid modifications. 
-> Yeah

(iii) Even if video files on the SD card have been deleted, it might be possible to recover them from stale filesystem blocks. 
-> It might be yes

(iv) If the SD card is corrupted, you can likely recover the video from network logs retained by the camera owner’s internet service provider. 
-> not likely, wont retain a full traffic dump

(v) Before imaging the SD card, it is good practice to dump the camera’s firmware physically, e.g. via JTAG, UART shell, or by reading the flash chip directly.
-> *Before*, taking the camera apart isnt the first think you should do

### Question 2
