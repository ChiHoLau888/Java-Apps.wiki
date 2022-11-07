# CW1 Assessment: Testing by Chi Ho Lau

## Introduction
This page will contain evidence of testing the program I have created. This will involve descriptions, screenshot, testing results in addition to an evaluation.

## Song List App
This is a basic console application that will emulate the main features of a music streaming service such as Spotify or Apple Music. The basic application is able to store a list of song objects. Each song object can store the artist’s name, the song title and the current number of times the song has been played.  
  
## Main Features
The application has the following features:
1. Add a new song to the list of songs
2. Remove a new song from the list of songs
3. Print a list of all the songs stored
4. Print a list of songs over a given number of plays

## Testing
Here are screenshots to illustrate that all the features work.

### Main Menu
![Main Menu Screenshot](https://github.com/ChiHoLau888/Java-Apps/blob/main/images/Programming%20Concepts%20(CW1)%20Screenshots/Main%20Menu.jpg)

### Main Menu Print All Songs
![Print All Songs Screenshot](https://github.com/ChiHoLau888/Java-Apps/blob/main/images/Programming%20Concepts%20(CW1)%20Screenshots/Main%20Menu%20Print%20All%20Songs.jpg)

### Add Song
![Add Song Screenshot](https://github.com/ChiHoLau888/Java-Apps/blob/main/images/Programming%20Concepts%20(CW1)%20Screenshots/Add%20Song.jpg)

### Delete Song
![Delete Song Screenshot](https://github.com/ChiHoLau888/Java-Apps/blob/main/images/Programming%20Concepts%20(CW1)%20Screenshots/Delete%20Song.jpg)

### Print Top Songs
![Print Top Songs Screenshot](https://github.com/ChiHoLau888/Java-Apps/blob/main/images/Programming%20Concepts%20(CW1)%20Screenshots/Print%20Top%20Songs.jpg)

### Black Box Tests on Menu Choice

| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Menu Choice | choice = 1 | Add Song Called | Add Song Called | Valid |
| Menu Choice | choice = 2 | Delete Song Called | Delete Song Called | Valid |
| Menu Choice | choice = 3 | Print All Songs Called | Print All Songs Called | Valid |
| Menu Choice | choice = 4 | Print Top Songs Called | Print Top Songs Pops Called | Valid |
| Menu Choice | choice = 5 | Quit App | Quit App | Valid |
| Menu Choice | choice = 0 | Invalid | Shows Menu Choose Option Again | Invalid |
| Menu Choice | choice = 6 | Invalid | Shows Menu and Choose Option Again | Invalid |
| Menu Choice | choice = "one" | Invalid | Message "That is not a valid integer number!" | Invalid |

### Black Box Tests on Add Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Add Song | title = "Radioactive"<br/>artist = "Imagine Dragons"<br/>plays = 625456321 | Song Added | Song Added to List | Valid |

### Black Box Tests on Remove Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Remove Song | "Yummy" | "Yummy" Removed | "Yummy" Removed from List | Valid |
| Remove Song | "111" | Invalid as not a song name listed | Shows Menu and Choose Option Again | Invalid |

### Black Box Tests on Print Songs
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Print All Songs | choice = 3 | All Songs Printed | All Songs Printed | Valid |
| Print Top Songs | plays = 10,000,000 | All Songs above 10,000,000 Plays Printed | All Songs above 10,000,000 Plays Printed | Valid |
| Print Top Songs | plays = 0 | All Songs with at least 1 Play Printed | All Songs with at least 1 Play Printed | Valid |
| Print Top Songs | plays = 8,000,000,000 | No Songs Printed | No Songs Printed | There are No Songs above this Play Count |

## Evaluation
After thorough testing of the program, everything works as expected. The application is able to:
1. Add a new song to the list of songs
2. Remove a new song from the list of songs
3. Print a list of all the songs stored
4. Print a list of songs over a given number of plays

Things I would change or add to improve the program:  
1. An improvement would be to add commas to the number of times played. This would make the figure easier to read for the user.
2. A limitation to the program is that the data of the number of times played does not update live (this is not realistic and could be changed).
3. Add the ability to sort songs by different categories. For example, "by artist".
4. An additional choice on the main menu to print top 3 songs in the list. 
5. An improvement could be a feature to enable the user to sort the list of songs in a specific order. For example, "by play count".
