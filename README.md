# CTF
# PIN CTF 

So I will share the methodology I followed to get the flag, the post will be a bit long, but no proble ;) .. 

But, before U check the writeup, do ur own effort, the most important is to learn through ur mistakes.

So the first I did, is file rev1, to get a general idea of the file I'll be working on, and as u see it 's 64-bit LSB executable (little-endian)

<img width="939" height="89" alt="1" src="https://github.com/user-attachments/assets/f74dba4f-d728-4ff7-bc6f-3fea0f3d91e9" />

Then I wanna get some strings, run  : strings rev1


<img width="573" height="172" alt="2" src="https://github.com/user-attachments/assets/09d8e420-1fa5-4cbe-b008-06ed8f56beaa" />

I found PIN benar, PIN salah ,Ok good , this one is noted

Now we wanna execute the file, change the permissions to exec, chmod +x rev1

./rev1 
<img width="739" height="146" alt="3" src="https://github.com/user-attachments/assets/b73a0873-096e-4131-81fa-dce22316dd27" />

First I thought what do they mean by SALAH, I said , may be we should enter a username ,like salah , john ... 
But!!!! it means wrong PIN, my bad 
<img width="1061" height="113" alt="4" src="https://github.com/user-attachments/assets/1193a7ea-66bb-4eff-8cdd-ecc78d8f9bf3" />
I keept guessing, but nothing special , let's dive deeper

I use Ghidra and gdb for my analysis , it's a great combo till now.

<img width="402" height="345" alt="5" src="https://github.com/user-attachments/assets/8fd99904-b825-4604-b4f5-4ce2f44061d8" />

<img width="667" height="430" alt="6" src="https://github.com/user-attachments/assets/ddc46978-ba06-40b9-a482-47348e5be73c" />

in the main, the cek function caught my attention so I should check it .

DOUBLE CLICK on cek,and u are in 

<img width="503" height="215" alt="7" src="https://github.com/user-attachments/assets/78c5343a-fd69-4fac-921e-2459ee328060" />

the function take an int as integer, then compare it to a value somewhere, as u see the global variable
After that, another Double click on 'valid' and here is what I got : 

<img width="841" height="94" alt="8" src="https://github.com/user-attachments/assets/7aa79473-6d23-4260-b8de-952b7ca6051b" />

the h ,so let's use python to see that value on hex


<img width="778" height="317" alt="9" src="https://github.com/user-attachments/assets/7e48b841-e9a1-4b2f-92e8-b455d5ea861f" />

so it's 0X51615 which gives : 333333
That's it : PIN benar -> PIN is correct
<img width="688" height="305" alt="11" src="https://github.com/user-attachments/assets/e77b6067-3def-4eab-8db3-dabe7105ca9f" />

Now let's see the gdb:

gdb -q rev1 -> quite mode 
info func -> check functions in the exec
<img width="714" height="578" alt="12" src="https://github.com/user-attachments/assets/271e3f61-9991-4082-84e1-d4760e235033" />


I checked all the adresses using x/s 0x.... , in case something is hidden
<img width="1190" height="789" alt="13" src="https://github.com/user-attachments/assets/9256aec0-23fc-4cb3-805d-b1c3dfa94181" />

I was setting some breakpoints usinf b main , as an example.

Hope you like this Writeup, if u have anuy suggestions or comments, I'm here to learn.
so during this CTF I was switching between Ghidra and GDB, and analysing the important files, and trying to understand the logic



