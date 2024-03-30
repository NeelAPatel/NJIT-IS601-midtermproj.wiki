## The entire codebase is designed with coding principles in mind. 
## Below are some examples of the coding practices used  in the code: 

***

## EAFP / LBYL 
![image](https://github.com/NeelAPatel/NJIT-IS601-midtermproj/assets/8960854/43636736-0a76-4b96-ab83-5b519d40ad18)

Here is one example where I used both in the same fucntion, under the history plugin. 
I take care of the base cases with the if condition so that I am checking for bad arguments or empty table before I take action on anything else. 
Since its a preventable check, I am making use of LBYL practice. 

On the otherhand EAFP is conducted with numerous try-catch methods everywhere in the program, to catch any stray errors. 

