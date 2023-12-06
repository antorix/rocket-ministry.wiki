# Features

✅ Track date and time of calls, placements, videos, return visits, and service time automatically.

✅ Real contact book: all interested persons from all territories in one place sorted by name, address, and the last visit date.

✅ Call contacts directly from the app.

✅ Create two types of territories: regular and condominium (apartment buildings) with per-floor "grid" view mode.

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

✅ Quickly enter a phone number without entering the apartment.

✅ Export all phone numbers in a territory to cloud/messenger.

✅ PC version (Windows, Linux, Mac).

✅ Every report update is logged with a date and time stamp.

✅ Automatic data backup.

✅ Easy transfer of data between devices in a simple text file.

✅ Export and import of individual territories.

✅ High security: instant wipe of all data; the app does not require access to the Internet; open source on GitHub.

✅ 8 interface themes.

# Installation and Settings

## Android

Download from the Google Play Store: [play.google.com/store/apps/details?id=org.rocketministry](https://play.google.com/store/apps/details?id=org.rocketministry).

An alternative (and not recommended) way is using the [APK file](https://github.com/antorix/Rocket-Ministry/releases/tag/Android). If you install this file, you will have to track updates manually by visiting [this page](https://github.com/antorix/Rocket-Ministry/releases/tag/Android) from time to time.

## Windows

![PC Version](https://github.com/antorix/Rocket-Ministry/assets/9825468/90cbfd19-b892-4404-8899-cffe9b353834)

### Installation steps

1. Download and unpack a ZIP archive: [rocket_ministry_win_install.zip](https://github.com/antorix/Rocket-Ministry/releases/download/Windows/rocket_ministry_win_install.zip).
2. Move the *Rocket Ministry* folder somewhere, for example the desktop.
3. Run the file `Install Rocket Ministry.exe` and follow its prompts.

The program will launch on its own. An application icon will also appear on your desktop.

> If necessary, you can install the Python version you need from the official website python.org. In this case, to install Rocket Ministry, download and run the web installer [rm_install.py](https://github.com/antorix/Rocket-Ministry/releases/download/Python/rm_install.py). Follow its prompts: it will download Rocket Ministry on its own and create the desktop icon.

### Possible Issues with Installing on Windows

A few tips in case of issues. Before installation, make sure the *Rocket Ministry* folder is unzipped and placed in a path where it will be convenient for you to keep. Best is the Desktop folder or Documents. Do not run the installation inside the archive, which may not work. Even if it works, the program will end up in a temporary folder (usually `AppData\Local\Temp\_tc\`) where it will be difficult for you to find it.

Then make sure Python is installed on the system. This can be checked by the presence of its icons in the programs list (*Python 3.10*, *IDLE*, etc.). (If you have installed Python on your own, it is important to note that the Kivy library that Rocket Ministry is based upon may not support the latest version of Python. In this case you will have to either downgrade your Python installation or install an older version side by side. You can find the supported version number at official website kivy.org. Python 3.10.8 was tested and works perfectly.)

If Python of the proper version is installed, then a simple click on `Rocket Ministry.py` file will launch the application in any case. This will happen either immediately or after a few seconds if you need to download the program files. The `Rocket Ministry.py` file determines if the program files are available, and if not, it downloads the installer for their download (Internet connection is needed) and then launches the application. If nothing needs to be downloaded, it just launches the application.

Before the first launch of the program, two icons are automatically created: on the desktop and in the programs list. Afterwards, Rocket Ministry can be launched using any of these icons.

If you decide to move the *Rocket Ministry* folder to another location, run `create_shortcuts.vbs` file to recreate the icons on the desktop and in the program list.

## Linux

1. Install Python 3.10, if not already installed (you can try another version, but the program was tested on Python 3.10; newer versions run the risk of not being supported by the Kivy library).

On Debian/Ubuntu/Mint, this is done with two commands:

`sudo apt-get install python3.10`

`sudo apt-get install python3.10-tk`

2. Download and run the web installer [rm_install.py](https://github.com/antorix/Rocket-Ministry/releases/download/Python/rm_install.py) and follow its prompts. A folder containing the Rocket Ministry files will appear in the location you selected.

3. Open a terminal in the application folder and type:

`python3.10 main.py`

You can also assign python3 to launch `.py` files and create a desktop icon for quick launch, a PNG icon file is included.

## Mac

1. Install Python 3.9.7 for Mac from [python.org](https://www.python.org/downloads/release/python-397/).
2. Download the web installer [rm_install.py](https://github.com/antorix/Rocket-Ministry/releases/download/Python/rm_install.py).
3. Open IDLE shell and run the installer (*Open* → *Run Module*) through it. Follow the installer's prompts.
4. When the installation is complete, run `main.py` file in the same way.

Unfortunately, due to a lack of testing on Mac, launching the program is currently only possible through IDLE, and the program interface is not the most optimal, but yet quite functional.

# Condominiums and Reducing Floors

In Rocket Ministry, you can create two types of territories: a condominium (apartment building) and a regular territory. The difference is that a condominium has per-floor "grid" visualisation of apartments. In this mode, you cannot delete or rename an apartment, but you can reduce the total number of apartments on a floor.

To do this, click on the scissor icon on the apartment’s pop-up window. This function allows to reduce the number of apartments on a floor to any amount, even zero. After each such reduce, the numbers in the whole unit are recalculated. If a flat contains any visit information, its number and data remain unchanged, but visually it is shifted to the right (and may even move a floor up). However, if the last apartment has any visit data, then it will not be possible to shrink floors anymore in this unit, because otherwise this apartment would disappear which is inacceptable. But this only means that there are now exactly as many apartments as you requested.

**Example**. You have a 5-storey apartment block with only 2 apartments on the ground floor, and 4 on the rest, for a total of 18 (not 20, as would be the case with a uniform distribution 4x5). Add an entrance and specify the range: 1–18 apartments, 5 floors. The program creates two "extra" apartments 19 and 20 because it does not "know" where exactly they need to be removed. So, now click on the scissors button in any apartment of the ground floor two times. Now there are only 2 apartments left here. The numbers are recalculated, and the visited apartments will simply move to the right (this is why numeration is so crucial in the algorithm). That is it, our unit looks like it should:

![Reducing floors](https://github.com/antorix/Rocket-Ministry/assets/9825468/5e56b751-7bfa-4b03-a843-fc45e7e864e0)

This approach allows to have a completely arbitrary number of apartments per floor, and Rocket Ministry is the only ministry application where this is done quickly and conveniently. When adding an entrance, the program simply creates "extra" apartments which you manually delete on those floors where they actually do not exist.

# Loading Territory via List of Addresses

Rocket Ministry allows you to load a territory using a simple comma-separated list of addresses. To do this:

1. Add a new regular (non-condominium) territory and give it some general name, such as "Territory #1".
2. Add a single section with any name (you can create several sections too, and they will have their own separate lists).
3. Click *Add houses*.
4. Click *Add addresses as a list*.
5. Enter a list of addresses separated by commas or line breaks or paste them from the clipboard.
6. Click *Add*.

Now you have a list of your addresses which can be either apartments or standalone houses, as needed.

# Data Synchronization and Transfer

Rocket Ministry data can be exported and imported in a plain text file, which will be called `Rocket Ministry Data.txt`. On a mobile device, this file is saved to the *Documents* folder on your device. On a PC, you can select the folder yourself. To save data, open program settings (three bars in the top-right corner) → *Data* → *Save*. The saved file can be uploaded to the cloud, sent to someone via messenger, etc. To load data from a file, select *Download* and locate the required file in your device memory or a cloud service. 

>### Two tips for advanced PC users
>
>**Install Google Drive on your computer**. In the program folder, the database is located in the `data.jsn` file. If you install the Google Drive client on your computer and place Rocket Ministry folder in a path that syncs with Google Drive, this file will be constantly synced to the cloud. So now, on your phone you will have access to the up-to-date version of the file at any time.
>
>**Create file `sync.ini`**. If you create a file named `sync.ini` in the program folder on your computer and write in it the absolute path to a file (for example, `c:\Users\john\Desktop\mydata.txt`), then the application will automatically export data to this file every time on exit. This file will always contain an up-to-date copy of your data, which can be put in a path that is synchronized with Google Drive or any other cloud service.

# FAQ

## What does the dark gray color of the apartment mean and how do I set it?

An apartment becomes dark gray when it contains any information (even a note or a phone number), but you have not assigned any color status to it. This can happen if on your first call you did not click on the color button, but simply quit using the *Back* button. It is like a temporary color until you set a normal, full-fledged status. For this reason, it cannot be assigned explicitly. But if you still want to do it, it is technically possible if you 1) reset the apartment to unvisited status (by choosing a light gray color), 2) create any entry, and 3) press the *Back* button.

## Why can't I delete or rename an apartment in an entrance?

In the grid view, apartments can only be moved. To delete or rename an apartment, switch to the list view (button in the lower-right corner of the screen). In this case, the grid view will be reset, and in order to return to it you will need to set the number of floors once again.

## How do I create an apartment with a letter in the number?

Click on the *Add numbers with non-numeric characters* link on the *Apartments* screen. Now you can enter any apartment names separated by commas or in a column. But keep in mind that after this operation, the entrance will take the form of a simple list, because non-numeric characters are not allowed in the grid view.

## I accidentally shrank a floor and the apartment I need disappeared. Is it possible to return it back?

Yes, just recreate the original apartment number range in the *Apartments* window. All content of all apartments will be preserved.

## I forgot to turn off the timer, and more time was recorded.

Just adjust your report time manually by entering the desired number in the time counter on the *Report* page. You can enter any number up to zero. If you do not know exactly how many hours you have at the moment, open *Report* → *Log*, where all report updates are tracked. For example, you will see there at which time you last started the timer.

## There was some kind of failure, and I lost some of the data (or all of it), what should I do?

Open *Settings* → *Data* and click *Recover*. Choose a backup copy you want to recover. If the recovery did not lead to the desired result, stop working with the program, do not make any changes, and contact support.

## Why rocket? 🚀

Firstly, do not take the name too seriously 😅 Secondly, users from certain countries will appreciate the absence of religious terminology both in the app itself and in its name. But the rocket also reflects speed - the main idea underlying the program. Three pillars of Rocket Ministry: speed, simplicity and ergonomics. We are in the ministry to talk to people, not to fill out forms and reports like in a tax office. Therefore, all operations and the entire app interface were designed having in mind the minimum possible number of clicks and even finger movements along the screen. This is one of the few (if not the only one) ministry application where the developers have seriously thought about ergonomics, for example one-handed work. This is the only mobile app known to the developers where all the first call details are filled in on one page without any jumps, confirmations, or extra dialogs. This is perhaps the most optimized ministry app in terms of usability.

# Support

If nothing in this documentation solves your problem or question, support is available in one of two ways:

1. Email: [inoblogger@gmail.com](inoblogger@gmail.com).

2. [Feedback form](https://github.com/antorix/Rocket-Ministry/issues/new) (create an issue).

You may write in Russian or English.