Welcome to the pyPassGen wiki!

This program is a small cli program for generating random passwords.

**Usage:**

main.py -c <chars> -w <words> -l <length>

The <chars> are the characters included in the password.
Options for <chars>:
all:      A-Z, 0-9, special characters (such as: !, &, %, etc) [DEFAULT]
az:       A-Z only
09:       0-9 only
sp:       Special characters only
az09:     A-Z and 0-9
azsp:     A-Z and special characters
09sp:     0-9 and special characters
none:     No chars (outside of words).

The <words> option is the option if words are included or not.Options for <words>:
-yes:      Include words in password. The chars setting doesn't effect this option,
            so if you set your <chars> to 09 the words will still use A-Z characters).
-no:       No words included
The default is no words

The <length> is a value that is the length of the password. If 0 is set then the program will default to 15

Verbose usage: foo.py -c <chars> -w <words> -l <length> --verbose
Verbose gives you more info then needed. Usually verbose tells you much more then you need, 
it's mainly used for debugging. If you want to report a issue, putting verbose will help the developers.
**Other Info**
Example usage: main.py -c all -w n -l 13
Recommended password length is 20+ characters, if you can't remember a password that long then use a password manager.

**Why you should use pyPassGen**

Using a random password generator is great, it generates a password with no real pattern
and usually are better than human generated passwords.

pyPassGen is good because that I know there is no good cli password generator.

For me this is a learning project but I hope you can usage.

**Dependencies**

Currently it only uses termcolor, termcolor is kind of useless if you don't want colors in this program.
Termcolor is used for displaying color in the terminal.
https://pypi.org/project/termcolor/

**Installation**

The installation is simple. Download this repo and then download termcolor (see dependencies).