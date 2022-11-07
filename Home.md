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

You need to test all the valid choices in the menu such as 1 to 5 and a values < 1 and > 5, and
a value that is not a valid integer.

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
| Add Song | title="Title"<br/>artist="Artist"<br/>plays=99999 | Song added |  |  |

### Black Box Tests on Remove Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Remove Song | id = 3 | Song 3 removed |  |  |
| Remove Song | id = 33 | Error Message |  |  |

### Black Box Tests on Print Songs
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Print All | choice=3 | 10 Songs Printed |   |   |
| Print Top Songs | plays = 1,000,000 | 2 Songs Printed |   |   |
| Print Top Songs | plays = 0 | 10 Songs Printed |   |   |
| Print Top Songs | plays = 1,000,000,000 | 0 Songs Printed |   |   |

## Evaluation
The student should add five limitations or useful extensions that could be added to the application

1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation

