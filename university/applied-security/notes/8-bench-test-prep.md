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
(i) Check the manufacturer’s website for firmware updates to extract the key from. 
-> If we can find the key externally , there's no risk of altering the evidence YES

(ii) Buy a second, identical camera. Monitor its network traffic to check whether it downloads firmware updates over HTTP/FTP, from which the key can be extracted. 
-> Again, externally, wouldn't alter evidence YES

(iii) Take the camera from the crime scene apart and extract its firmware e.g. through UART, JTAG, or by reading a flash memory chip. Then search for the AES key in the binary.
-> If you do this carefully? Should be done last if at all. NO

(iv) Buy a second, identical camera and extract its firmware e.g. through UART, JTAG, or by reading a flash memory chip. Then search for the AES key in the binary.
-> If you do this, don't do iii, so this is probably fine. YES

(v) Start a GPU-backed search over all possible 128-bit keys to decrypt the videos.
-> Bad idea, takes awhile, might have rate limiting? NO $2^{127}$ expected keys 

## Side Channel

![[Pasted image 20261204134324.png]]

Add uses more than double

Looks like low, high, low, high..., so DADADADDDA

## Fault Injection & Memory Safety

```c
void sign_value(char *value, unsigned short size) { 
1 char *local = malloc(1024); 
2 if(size > 1042) { free(local); return; } 
3 memcpy(local, value, size); 
4 // call CRT-RSA signature function, signature stored in-place 
5 // in local. key is already internally loaded. 
6 rsa_crt_sign(local); 
7 // output signature via serial port 
8 send(local); 
9 free(local); 
}
```

if(size > 10**42**), malloc(10**24**)
so 3
Double free? -> 9, idk he didnt say

i involves knowing a prime factor

- **LEARN THESE FORMULAE**

