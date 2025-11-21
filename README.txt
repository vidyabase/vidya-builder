Vidya Library Generator
========================

This script parses a library.txt file and creates a hierarchical Vidyabase package file
(.vidya file) with parent-child relationships for books, chapters, verses, and records.

There is an example library.txt file in the input directory. It shows the basic structure and format that the input file should follow.

REQUIREMENTS
------------
- Python 3.10 or higher (required for match/case statements)
- All dependencies are from Python's standard library (no external packages needed)

HOW TO RUN
----------
Basic usage:
    python generate-vidya.py

With custom config file:
    python generate-vidya.py -c my-config.conf

With custom library file:
    python generate-vidya.py -l ./path/to/library.txt

With both custom config and library file:
    python generate-vidya.py -c my-config.conf -l ./path/to/library.txt

COMMAND-LINE ARGUMENTS
----------------------
-c, --config PATH
    Path to config file (default: generate-vidya.conf)
    If not specified, the script looks for generate-vidya.conf in the current directory.

-l, --library PATH
    Path to library.txt file (overrides config file setting)
    This allows you to override the library_file setting from the config file.

CONFIGURATION FILE
------------------
The script reads settings from a config file (default: generate-vidya.conf).
The config file uses a simple key=value format (no section headers required).

Available settings:
    output_filename    Output database filename (e.g., library.vidya)
    package_name       Name of the library
    package_version    Version number (e.g., 1.0)
    language_code      Language code (e.g., en, hi)
    language_name      Language name (e.g., English, Hindi)
    library_file       Path to input library.txt file

Example config file (generate-vidya.conf):
    # Database output filename
    output_filename = library.vidya

    # Package metadata
    package_name = Name of the library
    package_version = 1.0

    # Language settings
    language_code = en
    language_name = English

    # Input library file path
    library_file = ./input/library.txt

Note: Comments start with # and blank lines are ignored.

LIBRARY.TXT FORMAT
------------------
The library.txt file should contain HTML div elements with class attributes
that define the hierarchy and content structure.

Hierarchy Levels (0 = top level):
    - book (level 0)
    - canto (level 1)
    - chapter (level 2)
    - verse (level 3)

Attribute Types (add properties to parent, don't create new records):
    - code: adds 'code' property to parent
    - code-full: adds 'code' property (extracts last part after '/')
    - cover: adds 'cover' property to parent 
    - chapter-title: adds 'chapter_title' property to parent
    - move-up: decreases current level to parent level (no record created)

All other types create content records as children of the current parent.

COVER IMAGES
------------
Cover images should be placed in the same directory as the library.txt file.
The script will automatically look for cover images in:
    1. The same directory as library.txt (first priority)
    2. Current directory
    3. output/ directory
    4. images/ directory
    5. covers/ directory

If a cover image is not found, the script will exit with an error.

OUTPUT
------
The script generates a Vidyabase file (.vidya) ready to use in Vidyabase app.

EXAMPLES
--------
Example 1: Using default config file
    python generate-vidya.py

Example 2: Using a different config file
    python generate-vidya.py -c production.conf

Example 3: Override library file path
    python generate-vidya.py -l ./data/my-library.txt

Example 4: Custom config and library file
    python generate-vidya.py -c custom.conf -l ./input/custom-library.txt

TROUBLESHOOTING
---------------
- If you get "Cover image not found" error:
  Make sure cover images are in the same directory as library.txt

- If you get Python version errors:
  Make sure you're using Python 3.10 or higher.

