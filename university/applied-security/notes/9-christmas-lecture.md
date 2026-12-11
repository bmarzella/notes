https://kasper-oswald.de/gb/
# Remote Keyless Entry
1. Fixed codes can be sniffed and replayed
	- Garage doors, simple christmas lights
2. Rolling codes
	- Every time we press remote control, counter is incremented, encrypted and sent, prevents replay attacks (don't accept the same counter twice)
	- Two attacks: Attack key management or cipher
		- Eavesdrop and decode key signal
		- Reverse engineer engine control unit yields universal secret for car manufacturer
		- Alternatively, crack a weak cipher
	- Poor crypto is bad, but poor key management is worse!
# Electronic Locking Systems
### Lock + Hardware Token
1. Could install a magnet in the actual board, looks perfectly fine but enables a backdoor
2. Could capture signal between token and lock, as well as obtaining microcontrollers rom doors that are always unlocked (so no one noticed they were gone)
	1. Microcontrollers vulnerable to UV attack
	2. Reverse engineer yields installation-wide key - attacking one lock yields all doors of institution!
3. Alternatively, break cryptography
	1. Initiate some unsuccessful runs
	2. Capturing data allows computation of key
### RFID Cards
1. Reader sends message asking for unique identifier to card first, card responds with UID
2. Reader asks for a challenge from card, card generates a random number, reader encrypts challenge and sends its own
3. Card decrypts response and encrypts reader challenge and sends it back to reader
4. Basically, public key encryption. No obvious vulns.
#### Vulnerability
- Once again, an installation-wide key, with a default value. $\approx 2\%$ of institutions ever changed it!