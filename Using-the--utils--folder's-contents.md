# The /utils/ folder
The `utils` folder contains a few scripts by [vyznev](http://www.bay12forums.com/smf/index.php?action=profile;u=21867) to ease the edition of both RAWs and data files. These are Perl scripts, and as such, you will need Perl to run them.

Further, you must be familiar with the command prompt (Windows) or the terminal (Mac, Linux) to run them, as they do not run from a graphical interface.
Besides that, the pieces of code to run the scripts are the same on all operating systems.

## check_raws.pl
Allows you to check a file or an entire folder of RAWs for duplicated objects, missing or incorrect [OBJECT:] tags, and missing creature and caste names.

To run, first navigate to the main folder of Dwarf Fortress. You can achieve this with the `cd` command. `cd df_linux` would move you into the game's main folder on Linux. `cd ..` would move you up one folder.
Then, type `perl`, then the '.pl' file's name, location included, then the file you want to check, location included.

As an example, if you were to check the entirety of RAWs on Linux, you would do this as such:

    cd df_linux
    perl utils/check_raws.pl raw/objects/*.txt

Remember, the `*` means everything that is in the `objects` folder and ends with `.txt`.

## stone_colors_to_html.pl
This script renders the tile symbols and colours of stones and other inorganic materials as a HTML table. Useful to check to see if the world does not look too "weird", or to check to see if every Modder correctly typed the COLOR codes.
You may use the `-c` command to change where it reads the list of colours from.

Example usage:

    perl utils/stone_colors_to_html.pl raw/objects/material_template_whatever.txt > here.html
    perl utils/stone_colors_to_html.pl -c data/init/colors.txt raw/objects/material_template_whatever.txt > here.html

## text_to_data.pl
Decodes DATA files found in the `/data` folder, and can encode the newly modified files back. Useful for changing, for example, what the elves (or their equivalent) would say during trade and such.
A `--basedir=` switch is required to function. This is the game's executable's folder, generally `df_linux` on Linux machines.
A `--reverse` switch is used for DECODING. The script, as its name suggests, encodes first and foremost. It will output the decoded files into a new folder called `/data_scr`.

Example usage:

    perl utils/text_to_data.pl --basedir=. --reverse

This would decode every DATA file in the `/data` folder and its subfolders, and put them into `/data_scr`, with the folder tree intact. After this, you may modify your files in the `/data_scr` folder to your liking. Encode them back with:

    perl utils/text_to_data.pl --basedir=.

Please note that `--basedir=.` means that "consider the base directory where I am right now". Since in the examples, we typed "utils/..." to run our scripts, and the `D4FS` folder has an `util` subfolder, we are most likely in the game's executable's folder. So it would look for a `data` subfolder from were are we right now.

Please also consider that this project's main folder is not `df_linux` or anything else, but `D4FS`.