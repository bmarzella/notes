![[week20-bench-test-prep.pdf]]

**Fuzzing *is a bit hard to test* probably wont show up in a major way**

# Practice Questions
## Exploitation Task
```c
void copyUserName (char userName []) { 
	char buffer [16]; 
	gets(buffer); 
	if(strcmp(buffer, userName)==0) {getPassword(userName );} } void loggedOn () { … }
```