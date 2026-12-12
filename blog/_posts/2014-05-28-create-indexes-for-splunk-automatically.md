---
title: "Create indexes for Splunk automatically."
date: 2014-05-28 08:21:00 -0400
categories: [Archive, G Machine]
tags: [shell, splunk, bash, gmachine-archive]
authors: [stengel]
hidden: true
description: "Our Splunk environment uses nearly a thousand indexes per region or cluster with many more being added daily."
---

> Originally published on gmachine.net on May 28, 2014. Preserved here as part of the archive.
{: .prompt-info }

Our Splunk environment uses nearly a thousand indexes per region or cluster with many more being added daily. Why so many indexes, well it’s all about administration. Let us say you have 5 separate websites or apps and each of the sites are managed by a separate team. Maybe each of these sites has a test and production instance, so for each site there is an index for test and an index for production. This means we have 10 indexes now for these 5 sites and those indexes can be specifically assigned to individual teams. Now imagine our environment with hundreds of sites with different environments and most of these managed by different teams. That is how we have such a large number of indexes with more being added every day. So the standard process of adding indexes just doesn’t make sense for our needs. So, I created some bash scripts that are run by cron jobs to automate the process.

Whenever a new site is added to our environment we use puppet to automagically install and configure the Splunk Forwarder. Using some predefined arguments the forwarder gets configured to send data to a new index named using our own naming scheme.

Deciding when a new index would need to be added is obviously the most important part. When data is sent to the indexers to be consumed it’s sent to a specified index. If the index doesn’t exist then the indexer complains about it in the splunkd.log with something like “05-23-2014 23:31:41.550 +0000 WARN  IndexProcessor - received event for unconfigured/disabled/deleted index='INDEX_NAME' …”. So I created a script that grabs these types of events creates a list and sends it over to a script on the CM.

```bash
#!/bin/bash

# autoIndex.sh
# Greg Stengel <greg@gmachine.net>

# Creates indexes automatically based on missing indexes in the splunkd.log

### Changelog

## 2014.05.28 Greg Stengel <greg@gmachine.net>
# - Initial release

### Configuration

# Path to splunk binary
SPLUNK="/opt/splunk/bin/splunk"

# Path to splunkd.log
SPLUNKD_LOG="/opt/splunk/var/log/splunk/splunkd.log"

# Path to the indexes.conf file
INDEXES_CONF="/opt/splunk/etc/apps/search/local/indexes.conf"

# Path of the indexes.conf
INDEXES_PATH="/opt/splunk/etc/apps/search/local"

# Create some temp list files
touch miaindexes.TEMPLIST
touch miaindexessorted.TEMPLIST
touch liveindexes.TEMPLIST

# Create a format check for site indexes
# This is to keep index names in check
SITE_FORMAT="[0-9][0-9][0-9][0-9][0-9]-[a-z]*"

# Splunk Index Master
INDEX_MASTER="splunk-index-master.$REGION"

# updateBundle.sh path
UPDATE_BUNDLE="/opt/ko/scripts/splunk/updateBundle.sh"

### Process

# Check for logged missing indexes in splunkd.log
for i in `grep "unconfigured/disabled/deleted" $SPLUNKD_LOG | awk '{print $11}' | cut -d"'" -f2`; do
  echo $i >> miaindexes.TEMPLIST
done

for i in `cat miaindexes.TEMPLIST`; do
  if [ "$i" == "-" ]; then
    sed -i "s/^$i//;/^$/d" miaindexes.TEMPLIST
  fi
done

# Remove duplicate entries from miaindexes.TEMPLIST
sort miaindexes.TEMPLIST | uniq >> miaindexessorted.TEMPLIST

# Create a list of indexes already live from the sorted list
for i in `cat miaindexessorted.TEMPLIST`; do
  grep "\[$i\]" ${INDEXES_CONF} | cut -d "[" -f 2 | cut -d "]" -f 1 >> liveindexes.TEMPLIST
done

# Remove indexes already live from our list (if any)
for i in `cat liveindexes.TEMPLIST`; do
  sed -i "s/$i//;/^$/d" miaindexessorted.TEMPLIST &> /dev/null
done

# Remove invalid index names from our list
if [ -f "/opt/splunk/var/invalid_index.list" ]; then
  for i in `cat /opt/splunk/var/invalid_index.list`; do
    sed -i "s/$i//;/^$/d" miaindexessorted.TEMPLIST &> /dev/null
  done
fi

# Finally, send to the Master
for i in `cat miaindexessorted.TEMPLIST`; do
  if [[ "$i" = $SITE_FORMAT ]]; then
    ssh $INDEX_MASTER "sudo $UPDATE_BUNDLE $i" &> /dev/null
  else
    critical "$i fails to follow the index naming standard and will not be created." &> /dev/null
    echo $i >> /opt/splunk/var/invalid_index.list
  fi
done

# Now lets remove all those temp files
rm -f *.TEMPLIST
```
{: file="autoIndex.sh" }

The CM receives these index names and runs them through a script sure that the index doesn’t exist in the CM indexes.conf and then adds it to a temp file.

```bash
#!/bin/bash

# checkIndexes.sh
# Greg Stengel <greg@gmachine.net>

# Checks agains the CM indexes.conf to be sure the don't exist

### Changelog

## 2014.05.28 Greg Stengel <greg@gmachine.net>
# - Initial release

### Configuration

# indexes.conf path
INDEXES_CONF="/opt/splunk/etc/master-apps/_cluster/local/indexes.conf"

# indexes.temp path
INDEXES_TEMP="/opt/splunk/var/indexes.temp"

# Site ID and environment passed from the indexers
INDEX_NAME="$1"

### Process

# Check for a single argument passed from the indexer
if [ $# -ne 1 ]; then
  exit 1
fi

# Check if the index / site already exists in conf
PRE_CHECK=`grep $INDEX_NAME $INDEXES_CONF`
if [ ! -z "$PRE_CHECK" ]; then
  exit 1
fi

# Check if the index / site exists in temp index
if [ -f "$INDEXES_TEMP" ]; then
  TEMP_CHECK=`grep $INDEX_NAME $INDEXES_TEMP`
  if [ ! -z "$TEMP_CHECK" ]; then
    exit 1
  fi
fi

# Add the index name to the indexes.temp
echo "$INDEX_NAME" >> $INDEXES_TEMP
```
{: file="checkIndexes.sh" }

Now that we know there are new indexes to be added, the CM needs to add them. I created another script that reads these lists and appends the new index stanzas to the indexes.conf and issues the ‘*&lt;SPLUNK_HOME&gt;/splunk apply cluster-bundle*’ command to update all of the peers within the cluster with the new indexes.

```bash
#!/bin/bash

# updatePeers.sh
# Greg Stengel <greg@gmachine.net>

# Generates the new stanzas, appends them to the indexes.conf
# then applys the new bundle

### Changelog

## 2014.05.28 Greg Stengel <greg@gmachine.net>
# - Initial release

### Configuration

# indexes.conf path
INDEXES_CONF="/opt/splunk/etc/master-apps/_cluster/local/indexes.conf"

# indexes.temp path
INDEXES_TEMP="/opt/splunk/var/indexes.temp"

# pre-built bundle
BUNDLE_TEMP="/opt/splunk/var/bundle.temp"

# splunk bin path
SPLUNK_BIN="/opt/splunk/bin/splunk"

# Apply bundle command
APPLY_BUNDLE="apply cluster-bundle --answer-yes"

### Process

# Check if there is currently an update in process
IN_PROCESS=`/opt/splunk/bin/splunk show cluster-bundle-status -auth admin:changeme | grep Restarting`
if [ ! -z "$IN_PROCESS" ]; then
  exit 1
fi

if [ ! -f "$BUNDLE_TEMP" ]; then
  touch $BUNDLE_TEMP
fi

if [ -f "$INDEXES_TEMP" ]; then
  for i in `cat $INDEXES_TEMP`; do
    TEMP_CHECK=`grep $i $BUNDLE_TEMP`
    if [ -z "$TEMP_CHECK" ]; then
      echo "[$i]" >> $BUNDLE_TEMP
      echo "coldPath = \$SPLUNK_DB/$i/colddb" >> $BUNDLE_TEMP
      echo "homePath = \$SPLUNK_DB/$i/db" >> $BUNDLE_TEMP
      echo "thawedPath = \$SPLUNK_DB/$i/thaweddb" >> $BUNDLE_TEMP
      echo "coldToFrozenDir = \$SPLUNK_DB/$i/frozendb/" >> $BUNDLE_TEMP
      echo "repFactor = auto" >> $BUNDLE_TEMP
      echo >> $BUNDLE_TEMP
    fi
  done
fi

if [ -f "$BUNDLE_TEMP" ]; then
  cat $BUNDLE_TEMP >> $INDEXES_CONF
  /opt/splunk/bin/splunk apply cluster-bundle --answer-yes -auth admin:changme
  rm -f $INDEXES_TEMP
  rm -f $BUNDLE_TEMP
fi
```
{: file="updatePeers.sh" }

Ultimately whenever a new site is launched Puppet installs the forwarder and generates the index name. Data is sent over to the new index name on the peers and then scripts find related errors on the indexers and then auto-create the indexes needed. This solution has worked very well for us and has created thousands of indexes across several regions and datacenters.

**Note**: I have cut out most of the hostnames and environment specifics from these scripts. So, if you find these to be useful they will not work just copying and pasting them. You will need to configure them for your environment.
