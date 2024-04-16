Systemet I skal bygge, er en streamingtjeneste. Essentielt handler det om at analysere et problemdomæne og derefter designe et objektorienteret system, som er både overskueligt og genbrugeligt. I kommer også til at skulle indlæse data, præsentere dem for brugeren og gemme data igen. Man kalder denne type system en CRUD-applikation: Create, Read, Update, Delete. De fleste operationer i den slags applikationer, handler om at gøre netop det med systemets data. 

Før I går igang med at kode, skal I foretage objektorienteret analyse og design af systemet, fuldstændig som vi har gjort med Matador projektet. Designet skal godkendes, før I går gang med at kode:

Køreplan:

1. Læs [de funktionelle krav](https://cphbusiness.mrooms.net/mod/assign/view.php?id=662562) og noter eventuelle spørgmål til kunden (jeres underviser)
2. Foretag en objektanalyse af de funktionelle krav til systemet og tegn en domænemodel (hvilke entiteter er i spil?) Brug metoden med at understrege navneord og udsagnsord og tag stilling til hvad der skal være klasser og hvad der skal være attributter i klasser. 
3. Brug PlantUML til at tegne et klassediagram (tilføj attributter og metoder (husk access modifiers, parametre og returtyper)
4. Få godkendt klassediagram - vi giver også gerne feedback på use cases her.
5. Implementer koden



Verdens 100 bedste film (iflg. én imdb-liste) er gemt i filen film.txt. De står på hver sin linje i formatet: titel; årstal; kategori1, kategori2, ..; rating
Kategorierne er: Crime, Drama, Biography, Sport, History, Romance, War, Mystery, Adventure, Family, Fantasy, Thriller, Horror, Film-Noir, Action, Sci-fi, Comedy , Musical, Western og Music.

Hvis I vil lave grafisk brugergrænseflade, kan I bruge de tilhørende filmplakater, som ligger i filen filmplakater.zip. De enkelte billeder er navngivet efter filmen.  
Billederne kan være (og er sikkert) beskyttet af copyright, så lad dem blive indenfor vores lukkede kreds :-)

Verdens 100 bedste serier (igen iflg. en anden imdb-liste) er gemt i filen serier.txt. De står på hver sin linje i formatet: titel; årtalFra-årstalTil; kategori1, kategori2, ..; rating; sæsonnummer-antalEpisoder, sæsonnummer-antalEpisoder...; 
Hvis serien stadig kører (eller gjorde det, da listen blev lavet) er der et årstalFra og en bindestreg, men intet årstalTil. Hvis serien kun kørte i ét år, er der et årstalFra, men ingen bindestreg. 
Kategorierne er: Talk-show, Documentary, Crime, Drama, Action, Adventure, Drama, Comedy, Fantasy, Animation, Horror, Sci-fi, War, Thriller, Mystery, Biography, History, Family, Western, Romance og Sport.
