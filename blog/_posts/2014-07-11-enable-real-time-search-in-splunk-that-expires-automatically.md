---
title: "Enable Real-time Search in Splunk that expires automatically."
date: 2014-07-11 13:04:57 -0400
categories: [Archive, G Machine]
tags: [splunk, bash, api, real-time, search, rtsearch, gmachine-archive]
authors: [stengel]
hidden: true
description: "Here I wrote a script that allows you to enable real time search for a role and set a timer for it to disable again automatically."
---

> Originally published on gmachine.net on July 11, 2014. Preserved here as part of the archive.
{: .prompt-info }

Here I wrote a script that allows you to enable real-time search for a role and set a timer for it to disable again automatically. I came up with the idea because we wanted the ability for people to use real-time search, but without the fear of them abusing it. I used a Splunk API and a little Bash Shell scripting to make this work. It works like this, you kick off the script on the SH passing it the role and the time (in minutes) that you want it to be enabled for. The script uses an API call to add the rtsearch capability to the role and the removes it again when the timer expires. I designed this script so that it will collect the current role capabilities before anything is changed  so that after the timer expires it can restore the capabilities back to what they were without rtsearch. This script could easily be converted to accept any capability as another argument and allow you to add anything you want other than rtsearch.

Script after the break..

```bash
#!/bin/bash

### updateCap.sh
# Greg Stengel <greg@gmachine.net>

# Updates a specifed roles capabilities by adding real time seach (rtsearch)
# for a specifed number of minutes and the removes it again.

### Changelog

## 2014.07.08 Greg Stengel <greg@gmachine.net>
# - Initial release

### Checks

# Requires 2 args, role and time
if [ $# -ne 2 ]; then
  exit 1
fi

### Configuration

# Set the capability var. This is here so that it could be set by
# an arg in the future if used for other capabilities.
# I would suggest creating a check against all avail capabilities if
# this is used for multiple capabilities.
CAP="rtsearch"

# Set the role from first arg
ROLE=$1
# Set the timer from the second arg
TIMER=$2
# Set a tmp file to use role's xml
ROLE_XML="/tmp/role.xml"
# Set a tmp file to use after getting just capabilities
CAP_LIST="/tmp/cap.list"
# Grab the current EPOC
CURRENTSECS=`date +%s`
# Set stats.run file path
STATSRUN="/tmp/stats.run"

# Create the stats.run file
if (touch /tmp/stats.run); then
  echo
else
  exit 1
fi

# Grab the run file EPOC
RUNFILESECS=`stat -c %Y ${STATSRUN}`
# Get the difference
DIFFSECS=$(($CURRENTSECS - $RUNFILESECS))
# Set the finish line
FINISHSECS=$(($TIMER * 60))

### Functions

# Our kitchen timer
timeclock() {
  RUNFILESECS=`stat -c %Y ${STATSRUN}`
  CURRENTSECS=`date +%s`
  DIFFSECS=$(($CURRENTSECS - $RUNFILESECS))
}

# Gather the current capabilities
current_cap() {
  curl  -k -u admin:changeme "https://localhost:8089/services/authorization/roles/${ROLE}" -o "$ROLE_XML" &> /dev/null
  sed -n -e '/name="capabilities/,/key\>/p' ${ROLE_XML} | grep item | cut -d">" -f2 | cut -d"<" -f1 > $CAP_LIST

  for i in `cat $CAP_LIST`; do
    CAP_STRING="$CAP_STRING -d capabilities=$i"
  done
}

# Gather the current capabilities excluding $CAP
current_cap_exclude() {
  curl  -k -u admin:changeme "https://localhost:8089/services/authorization/roles/${ROLE}" -o "$ROLE_XML" &> /dev/null
  sed -n -e '/name="capabilities/,/key/p' ${ROLE_XML} | grep item | cut -d">" -f2 | cut -d"<" -f1 | grep -v $CAP > $CAP_LIST

  for i in `cat $CAP_LIST`; do
    CAP_STRING="$CAP_STRING -d capabilities=$i"
  done
}

# Add to the capabilities
add_cap() {
  current_cap
  CAP_EXISTS=$(echo $CAP_STRING | grep $CAP)
  if [ ! -z "$CAP_EXISTS" ]; then
    echo "The capability: $CAP, already exists."
    exit 1
  else
    curl -k -u admin:changeme -d capabilities=$CAP $CAP_STRING \
      "https://localhost:8089/services/authorization/roles/${ROLE}" &> /dev/null
  fi
}

# Remove from the capabilities
remove_cap() {
  current_cap_exclude
  curl -k -u admin:changeme -d capabilities= $CAP_STRING \
    "https://localhost:8089/services/authorization/roles/${ROLE}" &> /dev/null
}

# Clean up our tmp files file
cleanup_tmp() {
 rm -f $STATSRUN
 rm -f $ROLE_XML
 rm -f $CAP_LIST
}

### Process

# Enable capability
add_cap
# Start timer
while [ $FINISHSECS -gt $DIFFSECS ]; do
  timeclock
done

# Disable capability
remove_cap
# Clean up
cleanup_tmp
# Exit happily
exit 0
```
