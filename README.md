# 🎵 Lab 17: `Song` Class


## 📋 Objective
Design and implement a `Song` class that stores information about a music track and tracks how many times it has been played. Then, create a separate driver class (`SongTester`) to instantiate multiple `Song` objects and verify that your constructors, getters, setters, and behavior methods work properly.

---
## 📐 UML Class Diagram

| `Song` |
| :--- |
| **Instance Variables (Attributes)**<br>`- title : String`<br>`- artist : String`<br>`- durationSeconds : int`<br>`- playCount : int` |
| **Constructors & Methods (Behaviors)**<br>`+ Song()`<br>`+ Song(songTitle : String, songArtist : String, seconds : int)`<br>`+ getTitle() : String`<br>`+ getArtist() : String`<br>`+ getDurationSeconds() : int`<br>`+ getPlayCount() : int`<br>`+ setTitle(newTitle : String) : void`<br>`+ setArtist(newArtist : String) : void`<br>`+ setDurationSeconds(newSeconds : int) : void`<br>`+ play() : void`<br>`+ toString() : String`<br>`+ getFormattedDuration() : String`<br>`+ isLongTrack() : boolean` |

> **UML Syntax Reminder:** `-` indicates `private` visibility, and `+` indicates `public` visibility.

---
## 🛠️ Part 1: Implement the `Song` Class
Create a file named `Song.java` and implement the class according to the specifications below.

### 0. Documentation Requirement (Javadoc)
* Include proper **Javadoc comments (`/** ... */`)** above the class header and **above every constructor and method—including all getters and setters**.
* Every Javadoc block must include a brief description of what the method/constructor does, including all preconditions (parameters) and post conditions (return values).


### 1. Instance Variables (All `private`)
* `title` (`String`) — The name of the song.
* `artist` (`String`) — The performer or band name.
* `durationSeconds` (`int`) — The total length of the song in seconds.
* `playCount` (`int`) — The number of times the song has been played.

### 2. Constructors (All `public`)
* **Default Constructor:** `public Song()`
  * Sets `title` to `"Untitled"`, `artist` to `"Unknown"`, `durationSeconds` to `0`, and `playCount` to `0`.
* **Parameterized Constructor:** `public Song(String songTitle, String songArtist, int seconds)`
  * Initializes `title`, `artist`, and `durationSeconds` using the parameter values, and sets `playCount` to `0`.

### 3. Getter & Setter Methods (All `public`)
* **Getters (Accessors):**
  * `public String getTitle()` — Returns the song's title.
  * `public String getArtist()` — Returns the song's artist.
  * `public int getDurationSeconds()` — Returns the duration in seconds.
  * `public int getPlayCount()` — Returns the current play count.
* **Setters (Mutators):**
  * `public void setTitle(String newTitle)` — Updates the song's title.
  * `public void setArtist(String newArtist)` — Updates the song's artist.
  * `public void setDurationSeconds(int newSeconds)` — Updates the duration in seconds (only if `newSeconds >= 0`).

### 4. Behavior Methods & `toString()` (All `public`)
* `public void play()`
  * Increases `playCount` by `1` and prints: `"Now playing: [title] by [artist]"`
* `public String toString()`
  * Returns a formatted summary of the `Song` object's current state (do **not** print inside `toString()`—return the `String`!).
  * **Format:** `"[title]" by [artist] ([formattedDuration]) - Plays: [playCount]`
  * *Example:* `"\"Blinding Lights\" by The Weeknd (3:20) - Plays: 2"`
* `public String getFormattedDuration()`
  * Converts `durationSeconds` into a `"minutes:seconds"` string (for example, `215` seconds returns `"3:35"`).
  * *Hint:* Use integer division (`/ 60`) for minutes and modulo (`% 60`) for remaining seconds. *(Bonus: Add a leading `"0"` if remaining seconds are less than 10, like `"3:05"`!)*
* `public boolean isLongTrack()`
  * Returns `true` if `durationSeconds` is greater than `240` (4 minutes), and `false` otherwise.

---

## 🧪 Part 2: Test Your Class (`SongTester.java`)
Create a second file named `SongTester.java` containing a `main` method. Complete the steps below and print clear labels to the console to verify your output:

1. **Instantiate Objects:**
   * Create `song1` using the **default constructor**.
   * Create `song2` using the **3-parameter constructor** with a real song of your choice (e.g., `"Blinding Lights"`, `"The Weeknd"`, `200`).
   * Create `song3` using the **3-parameter constructor** with a song longer than 4 minutes (e.g., `"Bohemian Rhapsody"`, `"Queen"`, `354`).
2. **Test Setters & Getters:**
   * Use setter methods to update `song1` with a real title, artist, and duration.
   * Print `song1`'s updated details using its getter methods.
3. **Simulate Playing & Check Methods:**
   * Call `play()` twice on `song2` and once on `song3`.
   * Print the `playCount` of all three songs to confirm each object tracks its own state independently.
   * Print the formatted duration (`getFormattedDuration()`) and whether each song is a long track (`isLongTrack()`) for `song2` and `song3`.
4. **Test `toString()`:**
   * Print `song1`, `song2`, and `song3` directly using `System.out.println(song1);` (etc.) to verify that Java automatically calls your `toString()` method instead of printing a memory address.

### Sample Output Format
```text
Song 1: Levitating by Dua Lipa
Now playing: Blinding Lights by The Weeknd
Now playing: Blinding Lights by The Weeknd
Now playing: Bohemian Rhapsody by Queen
Levitating plays: 0
Blinding Lights plays: 2
Bohemian Rhapsody plays: 1
Blinding Lights length: 3:20 | Long? false
Bohemian Rhapsody length: 5:54 | Long? true
"Levitating" by Dua Lipa (3:23) - Plays: 0
"Blinding Lights" by The Weeknd (3:20) - Plays: 2
"Bohemian Rhapsody" by Queen (5:54) - Plays: 1
