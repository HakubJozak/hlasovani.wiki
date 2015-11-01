# Module MultiIOLogger

Multiple output logging can be realized through this module. See example for further explanation. 

```ruby
#Load logger to your script
require './multiIOLogger'

#Initialize outputs you wish to use for logging
log_file = File.open('../logs/downloader.log', 'a') 

#Initialize main logger. You can use STDOUT for logging as well, 
#but it is not required. Number of logger outputs is not limited, 
#so that many other outputs can be used as well.
$LOG = Logger.new MultiIOLogger.new(STDOUT, log_file)

#Perform logg operation with some example message
$LOG.info("Downloading file " + filename + " completed successfully.")
$LOG.debug("Processing file " + filename + " line #3 .")
$LOG.warn("File " + filename + " is empty.")
$LOG.error("Could not open file " + filename)

```