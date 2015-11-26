# Ideas

***Corpus:*** sent e-mails (note not all of the 150 users have sent e-mails)

***Time descriptions of interest:***

1. calendar date
2. day of week (+ weekend vs. weekday)
3. hour of day

***Topic descriptions of interest:*** fun vs. work (subjective)

***Analysis:***

1. Times e-mails are sent, by user
2. Topic content of e-mails sent, by user
3. Content of all e-mails sent, by time, 
4. Content of e-mails sent, by user, by time

***Network of who sends to who*** (...?)

## Grouping

1. Clustering from how many mails people send to each other – also, try to predict groups of people who you want to send the email to (same as Gmail suggestions)
  1. Google's 'Did you mean?' feature -- Given that you're user X, if you're emailing user Y, what are the other user Z's that should likely be CC'ed
1. Trying to identify friendly employees (using the content of their mail and number of friends) – notice automatic or same-format mails.
1. People who write to their bosses write differently than the other way around
  1. Do people's writing styles vary according to the person they're corresponding with? If there are different numbers of recipients?
  1. Trying to infer rank/seniority/passivity (i.e. who pushes who around) in the relationship graph.
1. Trying to infer ripple effects -- X emails Y, then figuring out that Y's email to Z was a direct result of X's email to Y. Then seeing how fast a message from one end of the company arrives at some other end/spoke in the company.
  1. Watch how e-mail ripple moves through company -- up, down, same-level seniority, etc.
1. Identifying employees who network a lot, people who are crucial for connections between teams.
1. Author analysis - guess male/female; rank in company (or "rank" in the email graph)
1. Do people with a 'sophisticated' writing style have higher rank, i.e. CEO's send out well-scripted emails
1. Facebook "your relationship" feature -- given emails exchanged between X-Y , what can be said about their relationship?


## Productivity

1. Estimating productivity and commitment of employees by studying their emails - times, spam, length of messages/conversations... (4 up)
1. Identify working hours and productivity hours by content of mails (4 up)
1. Identify unusual email behavior during some time periods and try to understand what influenced them. (3 down, 1 up)
1. Use calendar information for all of the above (4 down)
1. Estimate how much of a person's time is wasted reading, writing emails.
1. Average response time to emails. What does that say about a person...


1. Analysis of times emails are sent. Are different types (CEO, female, etc) of people more likely to send at different times?
1. Are you more likely to send mass emails during the week, individual emails during weekend? 
1. Do emails addressed to individuals have shorter/longer response times than emails addressed to masses? What's the tipping point? Email to 2 people? 15 people? 
1. Length of responses to emails - do people send longer/shorter emails during different times of day. Do people respond longer/shorter depending on characteristics of who sent it? How many people were CC'ed?

## More...

1. Extracting events from emails and automatically adding them to your Calendar


## Rejected ##

1. ~~try to identify fraud by key words and writing style / sending pattern~~
1. ~~Using Enron data set as a basis for testing email classification schemes -- ML for classifying emails into folders/labels/tags 'Friends', 'Fun', 'Family', 'Work', etc.~~