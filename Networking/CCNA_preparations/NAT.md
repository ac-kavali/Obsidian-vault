## Static Nat Configuration
How to configure one-to-one static nat:
1. `int g0/1`
2. `ip nat inside`
3. `int g0/0`
4. `ip nat outside`
5. `exit`
6. `ip nat inside source static 192.162.0.167 100.0.0.1`
7. `ip nat inside source static 192.168.0.168 100.0.0.2`
8. `show ip nat translation`
9. `clear ip nat translation`
10. 
![[nat.png]]

![[Pasted image 20261219090938.png]]

![[Static One-to-One NAT Address Guide.png|708]]



use **at** to distinguish like 
inside local -> inside at local -> means the address of inside from perspective of inside 

## Dynamic 
define `inside` and outside `interfaces`
1. `int g0/1`
2. `ip nat inside`
3. `int g0/0`
4. `ip nat outside`
5. `exit`
6. Create access-list : `ip access-list 1 permit 192.168.0.0 0.0.0.255`
7. create pool : `ip nat pool POOL1 100.0.0.1 100.0.0.255 prefix-length 24` (prefix-lenght of the subnet )
8. setup the ip nat dynamic translation for the pool and access list created:
   `ip nat source list 1 pool POOL1`


### PAT (NAT overloaded)
just add one word to the previous dynamic configuration at the last command : 
`ip nat source list 1 pool POOL1 overload`