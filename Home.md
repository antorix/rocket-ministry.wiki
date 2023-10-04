# Features

✅ Track date and time of calls, placements, videos, return visits, and service time automatically.

✅ Real contact book: all interested persons from all territories in one place sorted by name, address, phone, or note.

✅ Call contacts directly from the app.

✅ Create two types of territories: regular and condominium (apartment buildings) with unique per-floor "grid" view mode.

✅ Add new houses/addresses using a simple comma-separated list of names.

✅ Any amount of apartments on any floor of an apartment building.

✅ Search contacts by any field.

✅ Indication of territory work progress in percent.

✅ Indication of overdue territories (older than 4 months).

✅ Turn in your monthly report right from the application via messengers.

✅ Transfer extra minutes of the report to the next month.

✅ Navigate to any territory or contact.

✅ Visualize different statuses of contacts/houses using six colors.

✅ For pioneers: monthly and yearly statistics with indication of hours behind/ahead of requirement, hourly credit.

✅ Feature to quickly enter a phone number without entering the apartment.

✅ Export all phone numbers in a territory to cloud/messenger.

✅ Versions for Android, Windows and Linux: see the official website of the project.

✅ Every report update is logged with a date and time stamp.

✅ Data backup in a simple text file.

✅ Transfer data between devices via Google Drive.

✅ Export and import of individual territories.

✅ High security: the app does not require access to the device's memory; instant wipe of all data; open source on GitHub.

✅ 9 interface themes.

# Installation and Settings

## Android

Download from the Google Play Store: **[play.google.com/store/apps/details?id=org.rocketministry](https://play.google.com/store/apps/details?id=org.rocketministry)**.

An alternative (and not recommended) way is using the [APK file](https://github.com/antorix/Rocket-Ministry/releases/tag/Android). If you install this file, you will have to track updates manually by visiting [this page](https://github.com/antorix/Rocket-Ministry/releases/tag/Android) from time to time.

## Windows

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhYllcIPeXIoJweLEvCH1iVYe7ZYHI6tS_bhWJKhQRdNrMvajskQisC5tbP4klgcDuRpBJwITo8toIAveZXQwtdhdL_ne-52pt-qtrqgp9TV-y8KHW42ncW4rFhqLbnFhU1aBoWK6Pr2L3y5I0CsI0rDupZ2Da7wy_GvTe9Oi-H3edzMdONZBzQdopKrA/s802/win.png)

*PC version of Rocket Ministry looks almost exactly the same as the mobile one thanks to the Kivy framework.*

There are two installation methods, choose the one that suits you best:

### Method number 1, simplified

1. Download the ZIP archive: **[rocket_ministry_win_install.zip](https://github.com/antorix/Rocket-Ministry/releases/download/Windows/rocket_ministry_win_install.zip)**.
2. Move the *Rocket Ministry* folder somewhere, for example desktop.
3. Run the file *Install Rocket Ministry*.
4. Run the file *Rocket Ministry*.

### Method number 2, classic

1. Install Python from the official website ([direct link](https://www.python.org/ftp/python/3.10.8/python-3.10.8-amd64.exe)). Use the recommended installation settings (“Install Now”).
2. Download and run the web installer **[rm_install.py](https://github.com/antorix/Rocket-Ministry/releases/download/Python/rm_install.py)** and follow its prompts.
3. Launch the program using the desktop icon.

### Possible Issues with Installing on Windows

A few tips in case both of the above methods failed in your case. Before installation, make sure the *Rocket Ministry* folder is unzipped and placed in a path where it will be convenient for you to keep. Best is the Desktop folder or Documents. Do not run the installation inside the archive, which may not work. Even if it works, the program will end up in a temporary folder (usually `AppData\Local\Temp\_tc\`) where it will be difficult for you to find it.

Then make sure Python is installed on the system. This can be checked by the presence of its icons in the programs list (*Python 3.10*, *IDLE*, etc.). If Python is installed, then a simple click on *Rocket Ministry.py* file will launch the application in any case. This will happen either immediately or after a few seconds if you need to download the program files. The *Rocket Ministry.py* file determines if the program files are available, and if not, it downloads the installer for their download (Internet connection is needed) and then launches the application. If nothing needs to be downloaded, it just launches the application.

Before the first launch of the program, two icons are automatically created: on the desktop and in the programs list. Afterwards, Rocket Ministry can be launched using any of these icons.

If you decide to move the *Rocket Ministry* folder to another location, run *create_shortcuts.vbs* file to recreate the icons on the desktop and in the program list.

## Linux

1. Install Python 3 if not installed. On Debian/Ubuntu/Mint, this is done with two commands:

`sudo apt-get install python3`

`sudo apt-get install python3-tk`

2. Download and run the web installer **[rm_install.py](https://github.com/antorix/Rocket-Ministry/releases/download/Python/rm_install.py)** and follow its prompts. A folder containing the Rocket Ministry files will appear in the location you selected.

3. Open a terminal in the application folder and type:

`python3 main.py`

You can also assign python3 to launch `.py` files and create a desktop icon for quick launch.

## Mac

1. Download the web installer **[rm_install.py](https://github.com/antorix/Rocket-Ministry/releases/download/Python/rm_install.py)**.
2. Install Python 3.9.7 for Mac from [python.org](https://www.python.org/downloads/release/python-397/).
3. Open IDLE shell and run the downloaded installer (*Open* → *Run Module*) through it. Follow the installer's prompts.
4. When the installation is complete, run the `main.py` file in the same way.

Unfortunately, due to a lack of testing on Mac, launching the program is currently only possible through IDLE, and the program interface is not the most optimal, but yet quite functional.

## Condominiums and Floor Shrinking

In Rocket Ministry, you can create two types of territories: a condominium (apartment building) and a regular territory. The difference is that a condominium has per-floor "grid" visualisation of apartments, but their numbers require only numerical values. Also, in a condominium you cannot rename or delete apartment or create new ones randomly. You can only re-arrange the number range and/or amount of floors on the "Apartments" screen. This is because the algorithm is based on the calculation of numbers.

The app allows you to make any number of apartments on any floor. To do this, go to the details of **any apartment on the floor** and click on the "Shrink floor" button. This function allows to decrease the number of apartments on a floor to any amount, even zero. After each such decrease, the numbers in the whole unit are recalculated. However, only non-visited flats are recalculated. If a flat contains any visit information, its number and data remain unchanged, but visually it is shifted to the right (and may even move a floor up). However, if the last apartment has any visit data, then it will not be possible to shrink floors anymore in this unit, because otherwise this apartment would disappear which is inacceptable. But this only means that there are now exactly as many apartments as you requested.

**Example**. You have a 5-storey apartment block with only 2 apartments on the ground floor, and 4 on the rest, for a total of 18 (not 20, as would be the case with a uniform distribution 4x5). Add an entrance and specify the range: 1–18 apartments, 5 floors. The program creates two "extra" apartments 19 and 20 because it does not "know" where exactly they need to be removed. So, now click "Shrink floor" in any apartment of the ground floor two times. Now there are only 2 apartments left here. The numbers are recalculated, and the visited apartments will simply move to the right (this is why numeration is so crucial in the algorithm). That is it, our unit looks like it should:

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEic7Zoga9sBM9h0U7gBkQlbwmb5MgVqDtJyTCZNfbSB9ZntOKeeZoRP0RRIJ-7UdVBYHADmWK-2W5_3M5QSPCJ_xIFSMjkdFBHBwVg-BCMcNJS65hjJAXeyQUE3h38I6Nsqi3-AW2OvFTiXHPADAoAKJ7AXj9SZJMHI45oLXWfjBrjgbkOrDwD84DpFOg/s336/shrink-floors.png)

This approach allows to have a completely arbitrary number of apartments per floor, and Rocket Ministry is the only ministry application where this is done quickly and conveniently. When adding an entrance, the program simply creates "extra" apartments which you manually delete on those floors where they actually do not exist.

# Loading Territory via List of Addresses

Rocket Ministry allows you to load a territory using a simple comma-separated list of addresses. To do this:

1. Add a new regular (non-condominium) territory and give it some general name, such as "Territory #1".
2. Add a single section with any name (although you can create several sections, and they will have separate lists).
3. Click *Add houses*.
4. Click *List*.
5. Enter a list of addresses separated by commas or paste it from the clipboard.
6. Click *Add*.

Now you have a list of your addresses which can be both apartments and private houses.

# Data Synchronization and Backup

Rocket Ministry implements data transfer without downloading to the device - using only Google Drive. When exporting data, specify Google Drive, and your data will be uploaded to the cloud.

To import (on the same or another device):

1. Open Google Drive and click on the data file you want to upload (by default it is named *Rocket Ministry Data*).

3. Click *Manage access* → *Change* → *Restricted* → *Anyone with the link*.

4. Click on the paperclip icon:

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhGnN6HqYkAXPDYUspxZStF1A5zRaR1Uj6TWXFmB7-fk7hoqZ9oynlbV2wIbAqW1WF2aaR0MrJ05la1YbxfrK0FI6kXsjVaEWmQ00SSi_3cf5wX9VgnEyFeONrwp-_7PguPGKvnY9vFWRE-vLL2VRs_DRAu83bOuEUls981xXtrAKJJhvNnavV8b5UQsA/s504/google-drive-share.png)

(Make sure it says "Anyone on the internet with this link can view" below.)

5. Click *Settings* → *Import* in Rocket Ministry.

The data will be downloaded from the link copied to the clipboard. You can import a file on PC in exactly the same way, just the above buttons will have slightly different names in the web browser.

In this way, you can easily create backups for yourself, transfer them to other devices, and synchronize data between your phone and computer.

>### Tips for advanced users
>
>**Alternative import method**. There is a second way to import data using the clipboard: open the data file in any browser or text editor (it is a plain text file), copy all its content to the clipboard (make sure that the whole text is copied) and then again click on the *Import* button. In this way you can, for example, email a file to yourself, then open it in an editor and import it. The application automatically detects what is on the clipboard – a link to Google Drive or the actual contents of the file, and downloads what it needs. Import via clipboard can be more convenient when sharing data with other users.
>
>**Share the file with yourself via a messenger**. If you have exported the data file on your computer, you can now send it to yourself via Telegram or any other messenger and open it on your phone. Then just import the data using the method described in the previous paragraph.
>
>**Install Google Drive on your computer**. In the program folder, the database is located in the *data.jsn* file. If you install the Google Drive client on your computer and place Rocket Ministry folder in a path that syncs with Google Drive, this file will be constantly synced to the cloud. So now, on your phone you will have access to the up-to-date version of the file at any time. You can import the *data.jsn* file directly into the program, not the exported copy.
>
>**File sync.ini**. If you create a file named *sync.ini* in the program folder on your computer and write in it the absolute path to a file (for example, *c:\Users\john\Desktop\mydata.txt*), then the application will automatically export data to this file every time on exit. This file will always contain an up-to-date copy of your data, which can be put in a path that is synchronized with Google Drive or any other cloud service. Moreover, if you specify the extension of this file as .doc or .docx, the export will be performed to an MS Office file. This can be handy when syncing via MS OneDrive.

# Sharing individual territories between users

You can export and import not only the entire database, but also individual territories. This way, you can back up a territory for yourself, but a more popular scenario in this case is sharing it with another user. To do this, select a territory (just enter it), then select *Settings* → *Export* and click *Territory* on the dialog box. This will create a datafile with the same name as the selected territory.

If you need to share the territory with another user, it is convenient to do this using e-mail. Therefore, when exporting, select not Google Drive, but Gmail. Enter the recipient's email address and send the message. Then your recipient must open the received email – it will contain a large number of unreadable characters – and perform three actions:

1. "Select all" (on the email's content).

2. "Copy".

3. In Rocket Ministry, import data in the usual way (*Settings* → *Import*).

The new territory will be added to the application from the clipboard. When importing such a file, all your data is not overwritten, but the loaded territory is simply added to the already existing territories.

# FAQ

## What does the dark gray color of the apartment mean and how do I set it?

An apartment becomes dark gray when it contains any information (even a note or a phone number), but you have not assigned any color status to it. It is like a temporary color until you set a normal, full-fledged status. For this reason, it cannot be assigned explicitly. But if you still want to do it, it is technically possible if you 1) reset the apartment to unvisited status (by choosing a light gray color), 2) create any entry, and 3) press *Save* without selecting any color.

## Why can't I delete the apartment?

In condominiums (apartment buildings), apartments are not removed, but only shifted by shrinking. Instead of deleting an apartment, there is an option to shrink floors, which allows you to move apartments from left to right on a floor and reduce their number. Moreover, this option is available only in the per-floor and absent in the list mode. For more information about condominiums, see [here](https://github.com/antorix/Rocket-Ministry/wiki#condominiums). A regular (non-condominium) territory is more flexible, here you can freely delete and rename houses.

## I accidentally shrank a floor and the apartment I need disappeared. Is it possible to return it back?

Yes, just recreate the original apartment number range in the *Apartments* window. All content of all apartments will be preserved.

## I forgot to turn off the timer, and more time was recorded.

Just adjust your report time manually by entering the desired number in the time counter on the *Report* page. You can enter any number up to zero. If you do not know exactly how many hours you have at the moment, open *Report* → *Log*, where all report updates are tracked. For example, you will see there at which time you last started the timer.

## What does the percentage in brackets next to the territory mean?

This is the work progress indicator. It represents the percentage of apartments with any of the six color statuses (except gray) to the total number of apartments in the territory.

## There was some kind of failure, and I lost some of the data (or all of it), what should I do?

Open *Settings* → *Data* and click *Recover*. This way you can restore the backup copy that the program creates automatically. If the recovery did not lead to the desired result, stop working with the program, do not make any changes and contact support. There is another alternative way to recover data even after multiple changes.

## Is it possible to export data to a file in the device memory?

For security purposes, Rocket Ministry does not request access to your device memory, so you cannot directly export to it. We also believe that it's easier for the user to export to the cloud and import via a hyperlink than working with local files on the device. But this is still possible by at least two methods:

1. Via Google Drive. Simply export your data to Google Drive and then download the file from there to your device.

2. By installing the app [Total Commander](https://play.google.com/store/apps/details?id=com.ghisler.android.TotalCommander). It allows you to do a regular export and specify any folder on your device as a target path. This is where the file will be saved.

If you now need to import data from such a file in your device memory, use the [alternative import method](https://github.com/antorix/Rocket-Ministry/wiki#tips-for-advanced-users).

## Why rocket? 🚀

Firstly, do not take the name too seriously 😅 Secondly, users from certain countries will appreciate the absence of religious terminology both in the app itself and in its name. But the rocket also reflects speed - the main idea underlying the program. Three pillars of Rocket Ministry: speed, simplicity and ergonomics. We are in the ministry to talk to people, not to fill out forms and reports like in a tax office. Therefore, all operations and the entire app interface were designed having in mind the minimum possible number of clicks and even finger movements along the screen. This is one of the few (if not the only one) ministry application where the developers have seriously thought about ergonomics, for example one-handed work. This is the only mobile app known to the developers where all the first call details are filled in on one page without any jumps, confirmations, or extra dialogs. This is perhaps the most optimized ministry app in terms of usability.

# Support

If nothing in this documentation solves your problem or question, support is available in one of two ways:

1. Email: [inoblogger@gmail.com](inoblogger@gmail.com).

2. [Feedback form](https://github.com/antorix/Rocket-Ministry/issues/new) (create an issue).

You may write in Russian or English.