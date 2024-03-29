### Welcome to Neel's NJIT-IS601-midtermproj wiki!
Author: Neel Patel
ID: nap48

***

## Project Description

This project is a Midterm project for the IS601 class and focuses on building an advanced calculator app in python. 
It is designed to highlight industry level coding practicies and flow, including design patterns, modular code, logging, environment variable configuration and more. 

### Feature set and Accomplishments
* REPL interface
* Colorized output
* ENV Variable Configuration
* Readline!! (my favourite) 
  * Pressing UP arrow on your keyboard pulls out your last entered command during runtime!
* Plugin modules
  * menu
  * hello
  * exit
  * calc
    * add / subtract / multiply / divide 
  * history - _using Pandas library into CSV file_
    * show / clear / last / dummy / add / save / delete / reloadfile
* Logging comprehensively with csv storage of logs
* Stable Architecture for design patterns
  * Facade Pattern
    * using Pandas to manipulate dataframes for CRUD implementation, including resetting row indexes for Usability
  * Command Pattern
    * used REPL interface to combine commands with command-parameters 
  * Factory methods
  * Singletons for history dataframe
  * Strategy patterns for scalability like adding more plugins
* Coding patterns
  *  "Look Before You Leap" (LBYL) 
      * Check for error causing conditions before running rest of the function
  *  "Easier to Ask for Forgiveness than Permission" (EAFP)
     *  try catch

