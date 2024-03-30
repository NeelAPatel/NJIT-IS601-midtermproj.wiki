# Coding practicies, architecture, examples: 
The entire codebase is designed with following coding principles in mind. Below are some examples of the coding practices used  in the code: 

***



## EAFP / LBYL 

plugin/history/__init__.py
![image](https://github.com/NeelAPatel/NJIT-IS601-midtermproj/assets/8960854/43636736-0a76-4b96-ab83-5b519d40ad18)

Here is one example where I used both in the same fucntion, under the history plugin. 
I take care of the base cases with the if condition so that I am checking for bad arguments or empty table before I take action on anything else. 
Since its a preventable check, I am making use of LBYL practice. 

On the otherhand EAFP is conducted with numerous try-catch methods everywhere in the program, to catch any stray errors. 

## Pandas for creating/manipulating dataframe: 

app/__init__.py
![image](https://github.com/NeelAPatel/NJIT-IS601-midtermproj/assets/8960854/4293fe76-70a1-42eb-a205-9b431b750c5d)

plugins/history/__init__.py
![image](https://github.com/NeelAPatel/NJIT-IS601-midtermproj/assets/8960854/6a3cefba-95ac-474e-a203-fc2e83f0e19a)


## Singleton used for history dataframe fetch
![image](https://github.com/NeelAPatel/NJIT-IS601-midtermproj/assets/8960854/2900b03e-bdfd-4c9e-8ef5-8d61625fc518)

## Plugins
![image](https://github.com/NeelAPatel/NJIT-IS601-midtermproj/assets/8960854/30d03aa5-7a4b-455b-8493-6dd04f0e30ac)

