This wiki page describes planned changes for `cbr_db` package structure.

## Current structure

    settings.cfg
    cbr_db
        __init__.py          # empty
        bankform.py          # command line API
        cli_dates.py         # datetime utils
        config_folders.py    # settings (constants) + folders creation
                             # + get_folder functions
        conn.py              # MySQL connection/cursor/execute wrappers
        database.py          # mysqldump/mysqlimport wrappers + some MySQL wrappers
                             # + create_final_dataset_in_raw_database
                             # + import_dbf_generic
                             # + get_import_dbf_path
        date_engine.py       # datetime utils
        docopt.py            # third-party module for arguments parsing
        download.py          # urllib wrapper + save to file + caching
        global_ini.py        # DB credentials + dbf data description
        make_csv.py          # DBF reading + making filenames
                             # + dbf2csv
                             # + list_csv_filepaths_by_date
        make_url.py          # file downloading + get_ziprar_filename
                             # + get_extension
        make_xlsx.py         # xlsx writing
        private_form_txt.py  # convert_txt_directory_to_csv
        terminal.py          # thin wrapper around subprocess.call
        unpack.py            # zip and rar utils
        wrapper.py           # script to run everything in a batch

## New structure

    cbr_db
        __init__.py          # Empty
        bankform.py          # Leave command line API unchanged for now
        commands.py          # API commands
                             # all high-level logic will be moved here
        cbr_datasource.py    # Abstracts url fetching and archive unpacking
        csvtools.py          # Everything related to csv reading and writing
        database             # Everything related to MySQL
            __inir__.py      # 
            api.py           # Database API (high-level functions)
            connection.py    # Wrappers (conn.py)
            process.py       # MySQL tools (mysqldump, mysqlimport)
        dbftools             # Everything related to dbf reading
            __init__.py      # Empty
            reader.py        # DBF reader (format-independent)
            formats.py       # Formats from global_ini.py
        docopt.py            #
        filesystem.py        # This module is responsible for directory structure
                             # get_folder functions, etc.
        settings.py          # settings from config_folders.py
        utils                # Simple utility functions
            __init__.py      # empty
            dates.py         # Date-related stuff from cli_dates.py
            unpack.py        # zip and rar support
        wrapper.py           # 
        export               # Exporting files for the end user
            __init__.py      # Empty
            xlsx.py          # Excel-related functions

## Implementation details

1. `settings.cfg`

    1.1. Move settings to `settings.py`

    1.2. Password should not be stored in text file

    1.3. Remove settings.cfg completely OR move persistent settings to per-user file, not in git.

2. `cli_dates.py`

    2.1. Move `get_date_range_from_command_line` and `get_date_endpoints` to `commands.py`

    2.2. Move general-purpose datetime functions to `utils.dates`

    2.3. Rename `test_cli_dates.py` -> `test_utils_dates.py`

3. `config_folders.py`

    3.1. Move settings to `settings.py`

    3.2. Move folders creation to the modules which use those folders

    3.3. Move get_folder functionality to `filesystem.py`

4. `conn.py` - move to `database.connection`

5. `database.py`

    5.1. Move mysqldump/mysqlimport wrappers to `database.tools`

    5.2. Move MySQL wrappers to `database.connection`

    5.3. Migrate `create_final_dataset_in_raw_database` to `commands.py`

    5.4. Migrate `import_plan` and `import_bank` to `commands.py`

6. `date_engine.py`

    6.1. Move `isodate2timestamp` and `date2timestamp` to `dbftools`

    6.2. Move general-purpose datetime functions to `utils.dates`

7. `download.py` - move downloading and caching logic to `cbr_datasource`


8. `global_ini.py`

    8.1. Move default DB credentials to `settings`

    8.2. Move data formats to `dbftools.formats`

9. `make_csv.py`

    9.1. Move DBF reading to `dbftools.reader`

    9.2. Move `dbf2csv` to `csvtools.py`

    9.3. Move `list_csv_filepaths_by_date` to `filesystem.py` and rename it `get_csv_files`

10. `make_url.py`

    10.1. Move file downloading to `cbr_datasource`

    10.2. Move `get_ziprar_filename` and `get_extension` logic to `cbr_datasource`

11.  `make_xlsx.py` - move to `xlsx`

12. `private_form_txt.py` - move to `commands.py`

13. `terminal.py` - move to `database.process`

14. `unpack.py` - move to `utils.unpack`