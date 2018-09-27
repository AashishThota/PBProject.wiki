**HADOOP :-**

***
 
1. Wrote code to get tweets from twitter using "tweepy" API. The code is stored in twitterdata1.py file.
2. Stored the retrieved tweets in twitter_data.json
3. Extracted Hashtags and URLs from the tweets using "jq" command :- it is a command liine JSON processor.

**jq .entitites.hashtags[].text twitter_data.JSON > Hashtags.txt**

**jq .entities.urls[].url twitter_data.JSON > urls.txt**

4. stored the extracted hashtags and urls in hadoop directory 
5. Ran WordCount Problem using available jar file, which has Java file which has code for wordcount program.
6. The output is stored in a file
7. Collected log files (syslog1,syslog2,syslog3)

**SPARK  :-**

***
1. The extracted hashtags and urls are moved to the spark hadoop folder
2. Then we ran the wordcount problem on those files and stored them in a output files (sparkhash and sparkurls)

**GitHub link :-**

***
This is the link where all the log and output files where stored.

[CODE AND OUTPUT](https://github.com/AashishThota/PBProject/tree/master/PbPhase1)