## What it is
A simple utility to download bots from a Stack Exchange question, typically [CGCC](https://codegolf.stackexchange.com/) (formerly PPCG). Saves the file in a directory of choice.
## Requirements
Python 3.5+ and [requests](https://pypi.org/project/requests). Probably OS independent but not tested.
## How it works
1. Downloads the page from the URL provided.
2. Parse it as XML.
3. For each `dev` element with class `answer`:
   1. Attempt to get the first h1 element and first code element.
   2. If either is not found, move on to the next answer.
   3. Write the contents of the code element to a file named `{folder}/{name}`, where `{folder}` is the folder provided and `{name}` is the contents of the h1 element.
   4. Make the file executable.
4. Return a list of files.
## How an answer should look
For an answer to be scraped by the script, it should look like this:

    # Name
    ```
    #! /usr/bin/python3

    ...
    ```
Replace `/usr/bin/python3` with an appropriate shebang for the language. In fact, as long as the answer contains at least one `h1` header and at least one code block, it will work. Depending how it is later run, the shebang may be important.