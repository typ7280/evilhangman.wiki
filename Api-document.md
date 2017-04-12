![classdiagram](https://github.com/typ7280/evilhangman/blob/master/17758113_1317869881623624_11194508_n.png)    
***
**Player**  
       	-inputLength --> player input number of word length into system for let system order word_temp to find words that length of word match to the number that has been input.  
	-guess --> let player input letter into the system.  
***
**System**  
        -main --> driver class.  
        -checkDuplicate --> check letter that player choose duplicate or not.  
        -checkLetterMatch --> check letter that player choose match to the word that system pick or not.    
        -changeWord --> System will change word when player guess letter that match in the word.  
        -decreaseLetter --> decrease letter when player choose that letter.   
        -quit --> ask player after finish the game that player want to play another game or not.    
***
**Word_temp**  
       -findWord --> find the word from dictionary that length of word equal to the number that player input.       