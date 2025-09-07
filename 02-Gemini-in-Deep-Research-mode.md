_What event hook should a Moodle plugin use in order to capture referral ids even before login?_

For this query, in "Deep Research" mode, Gemini returned this 13-page essay - 

https://docs.google.com/document/d/1Iy3X-ABCJru_MhgT2MDIVhym-m7wJ51oPSVpIPaYLfg/edit?usp=sharing

_Once referral id is set with_

```

if (!empty($_GET['referralid'])) {

            $SESSION->referralid = trim($_GET['referralid']);

        }
```
_will it be overwritten if the user logs in, and then enrols in a course?_

That depends entirely on your code. The logic you've provided sets the referral ID in the user's session ($SESSION->referralid). Unless there is other code that explicitly overwrites or unsets this session variable, it will persist.

_Then I started a fresh chat -_

_Unfortunately, the logs show that the session variable is getting overwritten.... (and I copy-pasted the logs)_

The "Deep Research" on this was queued, but never finished.

_Then I started a new chat. Again in "Deep Research" mode._

_I would like to capture referral ids passed in a GET call to moodle. The id captured should be temporarily stored, and should be stored into the database when the user enrols into a course. This should work whether the user initially was logged in or not. This is made complicated by the fact that Moodle creates a new session when the user logs in, so please take that into account._

The result was this 20 page essay - 

https://docs.google.com/document/d/1h6-xIvpEsCRF0UiSyH4863oOE1laAQAWw2T3OpugRio/edit?usp=sharing

The main takeaway was to store the data in a cookie instead of $SESSION, since Moodle creates a new session when the user logs in. 

There were other chats to solve specific queries, but this was the main gist.



