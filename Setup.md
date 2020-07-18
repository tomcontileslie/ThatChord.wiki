# Setting up ThatChord

Depending on your intended use of ThatChord, you may wish to set it up in different ways. The `settings.py` file allows you to customise exactly how removed you want to be from the code of the program. For example, the `input_type` variable allows you to choose whether you will pass the algorithm's input:
- Directly from the file, i.e. you have to open and edit `thatchord.py` and then run it every time you want to find a chord diagram;
- From the Python console, i.e. you can run `thatchord.py` from your favourite terminal or Python interpreter and have a prompt ask you for the chord you want;
- As a command line parameter, i.e. you can run ThatChord from the command line by typing `python3 thatchord.py Cm7`. This approach is well-suited to automation via an alias in your `.bashrc` or `.zshrc`, for example.

Similar distinctions exist for the way in which ThatChord outputs, and potentially saves, the result. See the dedicated Settings wiki page for more information on changing the settings.

If you have little to no experience using git, python and the command line, there is a step by step guide [here](https://github.com/tomcontileslie/ThatChord/wiki/Beginners) to painlessly setting up ThatChord so you don't have to think about it again.

If you have more experience, the best approach may be to clone this repository and then tweak the settings to your liking. Although the paths can be updated manually, your best bet is to clone the repo into a subdirectory of your Documents folder:

```
cd ~/Documents
git clone https://github.com/tomcontileslie/ThatChord.git ThatChord
```