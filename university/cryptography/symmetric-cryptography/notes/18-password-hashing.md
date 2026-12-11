# NOT IN EXAM

![[password_hashing_lecture_15.pdf]]

Want to verify passwords without storing them. So, store a hash and compare when logging in. Prove you know your password without actually handing it over.
# Naive Approach
Store user IDs and hashed passwords. The issue is that passwords are not random! 10% of users choose a password from the top 25.

**Dictionary Attack:** Try every password from a list of common passwords. Even if we implement rate limiting, attacker could use a botnet with multiple IPs.
If they get their hands on the table, they could do an offline attack and find the password without burning through limited login attempts.
# Preprocessing Attacks
Attacker can precompute a hash table before a server breach, take the brunt of the space/time complexity before the "change your password asap" time limit!

1. Dictionary of likely passwords
2. Attacker has S space and can make T queries
3. Probability of finding preimage: 
$$
Adv_{H}^{\text{preimage}(S,T)} \leq \frac{ST}{|D|} + \frac{T}{|D|}
$$
# Salt
Add a random string to each password.
- Generate random salt when registering password.
- Everyone gets a fresh, random salt.
- Hash password with salt, and store them alongside eachother.

Now, preprocessing attacks must cover every possible salt x every possible password. Now barely (if at all) feasible to compute a dictionary. Need to see the salts alongside the hashes.
$$
Adv_{H}^{\text{preimage}(S,T)} \leq \frac{ST}{|S|\cdot|D|} + \frac{T}{|D|}
$$

