# Features

✅ Track date and time of visits, placements, videos, return visits, and service time automatically.

✅ Emphasis on the speed of work: entering "not interested" and "not at home" with two clicks, very fast entering of the first visit on one page, all operations are performed in a minimum number of clicks.

✅ Full contact book: all interested persons from all territories in one place sorted by name, address, phone, or note.

✅ Call contacts directly from the app.

✅ Two types of territories: standard and condominium.

✅ Visualization and scaling of the apartment block with setting any number of apartments on one floor.

✅ Search and sort territories, apartments, and contacts.

✅ Indication of work progress of territories in percent.

✅ Indication of overdue territories.

✅ Turn in your monthly report right from the application via messengers.

✅ Reminder to submit a report at the end of the month.

✅ Transferring extra minutes of the report to the next month.

✅ Navigate to any territory and contact.

✅ Six apartment/contact status colors, "not interested" color may be changed.

✅ For pioneers: monthly and yearly statistics with indication of hours behind/ahead of norm, hourly credit.

✅ Versions for Android, Windows and Linux: see the official website of the project.

✅ English and Russian languages supported.

✅ Option for quick entering of phone numbers with one click.

✅ Every report update is logged with a date and time stamp.

✅ Data backup in a simple text file.

✅ Synchronization of data between devices via Google Drive.

✅ High security: the app does not require access to the device's memory; instant wipe of all data; no religious terminology in the program; open source on GitHub.

✅ 4 interface themes.

# Installation and Settings

## Android

Download from the Google Play Store: **[play.google.com/store/apps/details?id=org.rocketministry](https://play.google.com/store/apps/details?id=org.rocketministry)**.

## Windows

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEikZp6FXPSu9XV6kJLLwxv3hw6OWQThtdAzojpAmBxOd-0BU0vkuNTjfOMUB4BbIYBUwFQRDzmtcr-KY_HNkrHbHQg8II7IRFWGbPAFbHCvaRxyMf5uLr2xkESy6hD6a5O1wp6n4oTgHy7eQFOGy73z93GucB3ryXRvm1Hz3l4US_dVK1tIAu6a5NpIQQ/s685/windows.png)

**PC version of Rocket Ministry looks almost exactly the same as the mobile one thanks to Kivy framework.**

There are two method to install, choose the one that suits you best:

### Method number 1, simplified

1. Download the ZIP archive: **[rocket_ministry_win_install.zip](https://github.com/antorix/Rocket-Ministry/releases/download/Windows/rocket_ministry_win_install.zip)**.
2. Move the *Rocket Ministry* folder somewhere, for example desktop.
3. Run the file * Install Rocket Ministry *.
4. Run the file *Rocket Ministry*.

### Method number 2, classic

1. Install Python from the official website ([direct link](https://www.python.org/ftp/python/3.10.8/python-3.10.8-amd64.exe)). Use the recommended installation settings (“Install Now”).
2. Download and run the web installer **[rm_install.py](https://github.com/antorix/Rocket-Ministry/releases/download/Python/rm_install.py)** and follow its prompts.
3. Launch the program using the desktop icon.

## Linux

1. Install Python 3 if not installed. On Debian/Ubuntu/Mint, this is done with two commands:

`sudo apt-get install python3`

`sudo apt-get install python3-tk`

2. Download and run the web installer **[rm_install.py](https://github.com/antorix/Rocket-Ministry/releases/download/Python/rm_install.py)** and follow its prompts. A folder containing the Rocket Ministry files will appear in the location you selected.

3. Open a terminal in the application folder and type:

`python3 main.py`

You can also assign python3 to launch `.py` files and create a desktop icon for quick launch.

## Condominiums

In Rocket Ministry, you can create two types of territories: a condominium and a regular territory. The difference is that a condominium has per-floor "grid" visualisation of apartment blocks, but apartment numbers require only numerical values. Also, in a condominium, you cannot rename or delete an apartment or create a new one. If you need to change anything in apartment numbers, set the apartment range and/or number of floors again on the "Apartments" screen.

The application also allows you to make any number of apartments on any floor. To do this, go to the details of the apartment and click on the "Shrink floor" button. As a result, the number of apartments on this floor will decrease by 1, and the numbers in the entire block will be recalculated. The floors get shrunk from left to right. However, the numbers of visited apartments and all their content remain unchanged, they are only shifted. But if the last apartment of the block has any content, then it will not be possible to shrink floors anymore (because otherwise this apartment will disappear). But this only means that there are exactly as many apartments in the block as you requested.

This algorithm allows you to create a completely arbitrary number of apartments per floor, and Rocket Ministry is the only ministry application where this is done quickly and conveniently. When creating an entrance, the program simply creates "extra" apartments, and then you delete them on those floors where they actually do not exist.

# Data Synchronization and Backup

Rocket Ministry implements data transfer without downloading to the device - using only Google Drive. When exporting data, specify Google Drive, and your data will be uploaded to the cloud.

To import (on the same or another device):

1. Open Google Drive and click on the data file you want to upload (by default it is named *Rocket Ministry Data*).

3. Click *Manage access* → *Change* → *Restricted* → *Anyone with the link*.

4. Click on the paperclip icon:

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhGnN6HqYkAXPDYUspxZStF1A5zRaR1Uj6TWXFmB7-fk7hoqZ9oynlbV2wIbAqW1WF2aaR0MrJ05la1YbxfrK0FI6kXsjVaEWmQ00SSi_3cf5wX9VgnEyFeONrwp-_7PguPGKvnY9vFWRE-vLL2VRs_DRAu83bOuEUls981xXtrAKJJhvNnavV8b5UQsA/s504/google-drive-share.png)

(Make sure it says "Anyone on the internet with this link can view" below.)

5. Click on the *Import* button in Rocket Ministry.

The data will be downloaded from the link copied to the clipboard. Similarly, you can download the file on your computer, only the above names of the items in the browser will be slightly different.

In this way, you can easily create backups for yourself, transfer them to other devices, and synchronize data between your phone and computer.

# FAQ

## What does the dark gray color of the apartment mean and how do I set it?

An apartment becomes dark gray when it contains any information (even a note or a phone number), but you have not assigned any color status to it. It is like a temporary color until you set a normal, full-fledged status. For this reason, it cannot be assigned explicitly. But if you still want to do it, it is technically possible if you 1) reset the apartment to unvisited status (by choosing a light gray color), 2) create any entry, and 3) press *Save* without selecting any color.

## Why can't I delete the apartment?

In condominiums, apartments are not removed, but only shifted by shrinking. Instead of deleting an apartment, there is an option to shrink floors, which allows you to move apartments from left to right on a floor and reduce their number. Moreover, this option is available only in the per-floor and absent in the list mode. For more information about condominiums, see [here](https://github.com/antorix/Rocket-Ministry/wiki#condominiums). A regular (non-condominium) territory is more flexible, here you can freely delete and rename houses.

## I accidentally shrank a floor and the apartment I need disappeared. Is it possible to return it back?

Yes, just recreate the original apartment number range in the *Apartments* window. All content of all apartments will be preserved.

## I forgot to turn off the timer, and more time was recorded.

Just adjust your report time manually by entering the desired number in the time counter on the *Report* page. You can enter any number up to zero. If you do not know exactly how many hours you have at the moment, open *Report* – *Log*, where all report updates are tracked. For example, you will see there at which time you last started the timer.

## What does the percentage in brackets next to the territory mean?

This is the work progress indicator. It represents the percentage of apartments with any of the six color statuses (except gray) to the total number of apartments in the territory.

## There was some kind of failure, and I lost some of the data (or all of it), what should I do?

Open *Settings* – *Data* and click *Recover*. This way you can restore the backup copy that the program creates automatically.

# Support

If nothing in this documentation solves your problem or question, support is available in one of two ways:

1. [Feedback form](https://github.com/antorix/Rocket-Ministry/issues/new) (create an issue).

2. Via Telegram: either in the official chat of the project ([RocketMinistryChat](https://t.me/RocketMinistryChat)), or in personal messages ([rocketminister](https://t.me/rocketminister)).

You may write in Russian or English.