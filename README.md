
## AIM:
To Implement Diffie Hellman Key Exchange Algorithm 

## Algorithm:

1. Diffie-Hellman Key Exchange is used for securely sharing a secret key between two parties over an insecure channel.

2. Initialization: Agree on a large prime number \( p \) and a primitive root \( g \) modulo \( p \) (both are public values).

3. Key Exchange Process: 
   - Each party selects a private key and calculates their public key using the formula \( g^{\text{private key}} \mod p \).
   - Each party then shares their public key with the other.

4. Secret Key Computation: 
   - Each party computes the shared secret key using the received public key and their own private key.

5. Security: The difficulty of computing discrete logarithms ensures that the shared key remains secure even if public values are intercepted.

## Program:
```
#include <stdio.h>
long long power(long long a, long long b, long long P){
long long result = 1;
for (int i = 0; i < b; i++)
result = (result * a) % P;
return result;}
int main(){
long long P, G, x, y, ka, kb;
long long a = 4, b = 3;
printf("\n***** Diffie-Hellman Key Exchange Algorithm *****\n");
printf("\nEnter the value of P: ");
scanf("%lld", &P);
printf("The value of P: %lld\n", P);
printf("Enter the value of G: ");
scanf("%lld", &G);
printf("The value of G: %lld\n", G);
printf("\nPrivate Key Generation:\n");
printf("\nThe private key for User 1: %lld\n", a);
x = power(G, a, P);
printf("The private key for User 2: %lld\n", b);
y = power(G, b, P);
ka = power(y, a, P);
kb = power(x, b, P);
printf("\nSecret Key Generation:\n");
printf("\nSecret key for User 1 is: %lld\n", ka);
printf("Secret key for User 2 is: %lld\n", kb);
return 0;}
```


## Output:
<img width="1917" height="660" alt="Screenshot 2026-11-27 135316" src="https://github.com/user-attachments/assets/373c6b6b-fd15-4b16-bf03-9958b7350545" />




## Result:
The program is executed successfully

