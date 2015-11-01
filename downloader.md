# Module Downloader
author: @michallicko

Provider functionality suitable for file fetch from psp.cz data repository. Extract operation will be performed once the zip file is downloaded. Old data will be overwritten without any prompt.

Script contains logging, which will be realized through MultiIOLogger module. Output will be saved to default log directory and sent to STOUT as well.

Sample script usage:

`ruby downloaded.rb`

or edit your cron file to run periodically (files on the web are updated once per day)

`00 00 * * * ruby downloader.rb`  
