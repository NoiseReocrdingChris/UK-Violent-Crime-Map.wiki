Welcome to the UK-Violent-Crime-Map wiki!

Please Follow link for working example of MAX MSP patch 

https://youtu.be/mWSftZKQN9s

MU009- UK violent crime tracker using sonification 

Intro
This patch has been created using Max MSP on a Windows machine. Its design was originally created to use sonification (displaying data and information through the medium of visual or sonic and still understand the context of the information) to show the level of violent crime over the last six years within the UK and which regions within the UK. The map works by displaying a map of the UK with the regions of the UK highlighted in assorted colours. When a region is selected a song that was written by a band or performer from that area will begin to play and the timer for the data will begin. The higher pitched the song becomes the more violent that area is. 
Equipment List 
For this patch, you will need;
-	Laptop or desktop computer
-	Max MSP installed on your machine
-	Access to crime statistic (provided within git hub)
-	A selection of music to play (Also provided in git hub)
Development Diary/Instructions 
The premise and construction of this patch is very simple the size of the patch is only due to the number of songs being played with need to be manipulated. So in essence, most items within this patch have been copy and pasted ten times. 
The first step in this patch was to find the JPEG of the map and the songs that would be played for each region all of which can be found in the repository. Once these items had been found online I downloaded a ready made MAX MPS audio player and load the tracks into them. I then used the zones object and placed a zone over each region of the map of the UK.  This can be seen in the image below. 




https://scontent.flhr3-1.fna.fbcdn.net/v/t1.0-9/18622546_10203478471557958_6221507465308382300_n.jpg?oh=9b36708240177ad5fdf355085e765227&oe=59AFDB3A






I then used the information that is outputted from the zones object to trigger the player using a number of IF objects to trigger the specific song from the area selected from the map. A delay was of 100 milliseconds was added before the information hit the player to stop the player from becoming over loaded with information.  This can be seen in the image below.









https://scontent.flhr3-1.fna.fbcdn.net/v/t1.0-9/18622583_10203478471397954_2079990113861045710_n.jpg?oh=302b4db95545e82b00d7b437a99f67e0&oe=59AE6D5B











Within the player sub-patch is a number of objects that are used to change the music being outputted form the player. The first image below shows the pitch shifter objects which are responsibly for changing the pitch of the music. The second image shows objects that can change the speed of the music being played. This is not used for this patch at this time but has been included for future developments in the patch. The third picture show objects that simply loop the music if the patch is running for an extended time. The upper section of the first picture also shows the incoming information from the text readers. The changing numbers coming in from the text readers is what changes the pitch of the outputted music. 


https://scontent.flhr3-1.fna.fbcdn.net/v/t1.0-9/18620412_10203478472077971_8322451855620879318_n.jpg?oh=88e28853ee4fac2e05bda256f01bdd9b&oe=59B41DAB

https://scontent.flhr3-1.fna.fbcdn.net/v/t1.0-9/18671314_10203478472717987_7525704715872441558_n.jpg?oh=28bba7986ce674ca65b989029da9089d&oe=59C07A0D

https://scontent.flhr3-1.fna.fbcdn.net/v/t1.0-9/18664139_10203478475438055_7351259221381504471_n.jpg?oh=1b8bbf551be63f4d035d7779aadfd4c2&oe=59BF03A3





























This next image below show the player for the patch.





https://scontent.flhr3-1.fna.fbcdn.net/v/t1.0-9/18622147_10203478472637985_8130752179184263126_n.jpg?oh=0d17c691b7bfe52bc92cb345f906f93c&oe=59B2C9B3









The last section of this patch is the text reading objects which can be seen in the picture below. They work by reading text files which were originally spreadsheet that were found online at a government website for statistics. When saving as on the spreadsheet there is an option available to save the files as a text file. 

This information is then pushed into the pitch shifter object along with a bang to activate the object. At the bottom of the picture is another text reader object which is reading from a text file that consists of the years displayed in number form just to be used as a visual guide for the patch whilst in presentation mode.  


https://scontent.flhr3-1.fna.fbcdn.net/v/t1.0-9/18622485_10203478473438005_2427732690466122749_n.jpg?oh=3936fd01286968a0780c97a3bdc6cbb1&oe=599FF06B

https://scontent.flhr3-1.fna.fbcdn.net/v/t1.0-9/18622505_10203478472917992_440535751150816434_n.jpg?oh=01e45ec8e5c67dff0b7a3ddfa2a6a9a5&oe=59B281BD


	

https://scontent.flhr3-1.fna.fbcdn.net/v/t1.0-9/18582310_10203478477558108_7723355816865853931_n.jpg?oh=7629f508ab3e4e838731734398f23a31&oe=599BD8C7



Expansion 
I believe this patch as a concept has a great deal of potential. I would like to use this same idea of violent crime spread over a much larger time scale so the effect could be heard over a greater span of data. This Patch could be used with a great number of different data entry points for example the local economy of a specific area or could even be fed live data from a weather station.






