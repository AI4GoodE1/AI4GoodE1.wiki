## Problem
* how much money is lost to fraud
* how many people become victims of fraud (ex. 1 in every X people...)

## Solution
* not only detect fraud but also educate people on how to detect it themselves

## Market
* potential user groups include seniors, people receiving messages in non-native language/recently immigrating to new country, etc.

## Competition
* there are already lots of spam detection algorithms employed as part of existing services (ex. gmail), but they are black boxes (from the user's perspective).
* existing services often automatically send the spam messages to separate locations not always seen by the user. This can cause the user to miss important messages when they are incorrectly classified (ex. Twitch streamers missing DMCA warning emails, then having their accounts locked because they did not comply).

## Business Model (or Impact Model if not monetizing)
### We are not currently looking to monetize this software, so we are going with an Impact Model here:
* start by detecting fraud in the case of one message for that individual user, use that message to educate them on why/why not it is fraud thereby helping them future proof themselves against fraud in the longer term. 
* also encourage users to be data sponsors to help detect new scams (this can then be turned into notifications/warnings for others), thereby helping more of their fellow users.
* overall create a more educated and vigilant community on fraud.

## Traction
* we have successfully trained a Naive Bayesian Classification model using TFIDF and a distilBERT Sequence Classification model using Transformers on a dataset of emails. The Bayesian Classification model has an accuracy of 86-90% and the distilBERT model has an accuracy of 99%. (We can mention all the other metrics here too)
* have performed sensitivity analysis for both models to determine which components of the emails distinguish it as fraudulent or not. 
* adjusted the sensitivity analysis output to be more informative and accessible to the broader user base (non-expert users). 
* produced a mobile UI prototype. 

## Timeline
* Add feature to check if an email has already been submitted/processed (if so return that output rather than processing again). 
* Add notification service to warn users when a certain email is being seen more often within a certain period of time. 
* Either add additional models or retrain existing model to support SMS and voicemail.
* Add web browser support.
* Add URL storage/analysis capabilities. 

## Team Promotion
* Have witnessed many family members become victims of fraud, or have been victims ourselves.
* applicable bio for each team member.

## Closing Statement
### How would the world change if every human (aliens are also welcome) used your product?
* Imagine a world where no one falls for existing scams, and people have the skills and knowledge to detect new scams as they evolve.