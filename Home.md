Some excerpts from the conversations with ChatGPT and Gemini in creating this plugin are presented below.

_We have a moodle instance with self enrollment. We would like to capture the referral id when users fill up the self enrollment form. Please tell me in detail how I can go about implementing this._

ChatGPT said:

Got it 👍 You have a Moodle instance with self-enrollment enabled, and you want to capture a referral ID (e.g., from a URL parameter or a field) when users self-enroll. Let me walk you through detailed approaches — from quick, low-code solutions to custom plugin-level ones.

......

👉 Question for you:
Do you want the referral ID to be entered manually by users (simple, no coding) or auto-captured from a referral link (requires a small plugin)?

_Auto captured from url, and it needs to be captured per course also and per user._

.......

✅ This setup gives you:

User-level referral tracking (first referral they came in with).

Course-level referral tracking (separate referral codes per enrollment).

Would you like me to draft a ready-to-install Moodle local plugin skeleton (local_referral) with these observers, DB install, and basic settings — so you can just drop it into local/ and test?

_No, when the user enrols on another course, we need to save that referral id also._

Got it 👍 — thanks for clarifying.
So the requirement is:

Every enrollment event should capture the referral ID from the URL.

A single user can have different referral IDs for different courses.

You still may want to keep the first referral ID at the user level, but most importantly, every course enrollment must store its referral.

That means the logic needs to be slightly different:

🔹 Final Design
1. Referral Per Enrollment

We will store one referral record per user_enrolment_created event.

Table: local_referral

Columns: userid, courseid, enrolid, referral, timecreated

Each row = one enrollment, one referral.

So if the same user joins 3 courses with 3 different links, you’ll see 3 rows with different referral codes.

2. Referral Per User (Optional)

You may still store the first referral (from the first signup) in a user profile field.

But for your requirement, the critical one is the per-course capture.

🔹 Implementation Details
Database Table

As before, in db/install.xml:
```
<TABLE NAME="local_referral" COMMENT="Stores referral codes per enrollment">
    <FIELD NAME="id" TYPE="int" LENGTH="10" NOTNULL="true" SEQUENCE="true"/>
    <FIELD NAME="userid" TYPE="int" LENGTH="10" NOTNULL="true"/>
    <FIELD NAME="courseid" TYPE="int" LENGTH="10" NOTNULL="true"/>
    <FIELD NAME="enrolid" TYPE="int" LENGTH="10" NOTNULL="true"/>
    <FIELD NAME="referral" TYPE="char" LENGTH="255" NOTNULL="false"/>
    <FIELD NAME="timecreated" TYPE="int" LENGTH="10" NOTNULL="true"/>
    <KEY NAME="primary" TYPE="primary" FIELDS="id"/>
</TABLE>
```

Event Observers

In db/events.php:

```
<?php
$observers = [
    [
        'eventname'   => '\core\event\user_enrolment_created',
        'callback'    => 'local_referral_observer::user_enrolment_created',
    ],
];
```

Observer Code

In classes/observer.php:

```

<?php
defined('MOODLE_INTERNAL') || die();

class local_referral_observer {

    // Capture referral whenever a user enrolls in a course.
    public static function user_enrolment_created(\core\event\user_enrolment_created $event) {
        global $DB;

        // Capture referral from URL parameter (if present).
        $referral = optional_param('ref', '', PARAM_ALPHANUMEXT);
        if (empty($referral)) {
            return; // no referral passed
        }

        // Prepare record for storage
        $data = new stdClass();
        $data->userid = $event->relateduserid;
        $data->courseid = $event->courseid;
        $data->enrolid = $event->objectid;
        $data->referral = $referral;
        $data->timecreated = time();

        $DB->insert_record('local_referral', $data);
    }
}

```

Example Workflow

```
User clicks https://yourmoodle.com/course/view.php?id=10&ref=ABC123
→ Enrolls in course 10 → local_referral stores ABC123.

Same user later clicks https://yourmoodle.com/course/view.php?id=22&ref=XYZ999
→ Enrolls in course 22 → local_referral stores XYZ999.

Your database now has:

userid	courseid	enrolid	referral	timecreated
5	10	101	ABC123	1693689100
5	22	203	XYZ999	1693692100

```

Reporting

You can query local_referral directly or expose it via Configurable Reports / Report Builder.

For example, show all users who enrolled in a given course via a particular referral code.

✅ This way, every enrollment saves the referral from the URL at that moment — so you meet the requirement of different referral IDs for the same user across multiple courses.

Would you like me to generate a ready-to-use plugin skeleton (local_referral) with installable files (install.xml, version.php, events.php, observer class, lang/en strings, etc.), so you can just drop it into Moodle’s local/ folder and test?

_Yes please. Also, please check if such a plugin already exists for moodle._
 

Great news — there's no known existing Moodle plugin that automatically captures and logs a referral ID (from a URL) for every course enrollment as you're describing. I looked through the [Moodle](https://moodle.org/plugins/auth_enrolkey?utm_source=chatgpt.com) plugin directory and GitHub resources—plugins like “Enrolment Key based self-registration,” “Invitation enrolment,” and others focus on simplifying enrollment workflows or sending invitations, but none of them record per-enrollment referral IDs via URL parameters 
 

So, your best bet is to implement a custom local plugin. I'll provide a ready-to-use skeleton below, complete with all core files necessary to drop into local/referral and install via Moodle’s plugin installer.

Plugin Skeleton: local_referral

1. Directory Structure

```

local/
└── referral/
    ├── version.php
    ├── db/
    │   ├── install.xml
    │   └── events.php
    ├── classes/
    │   └── observer.php
    └── lang/
        └── en/
            └── local_referral.php

```

2. version.php

```

<?php
defined('MOODLE_INTERNAL') || die();

$plugin->component = 'local_referral';
$plugin->version = 2025090200;
$plugin->requires = 2020110900; // Moodle 3.10+
$plugin->release = 'v1.0';
$plugin->maturity = MATURITY_STABLE;

```

3. db/install.xml

```
<?xml version="1.0" encoding="UTF-8"?>
<XMLDB PATH="local/referral/db" VERSION="2025090200" COMMENT="Referral tracking">
  <TABLE NAME="local_referral" COMMENT="Stores referral codes per enrollment">
    <FIELD NAME="id" TYPE="int" LENGTH="10" NOTNULL="true" SEQUENCE="true"/>
    <FIELD NAME="userid" TYPE="int" LENGTH="10" NOTNULL="true"/>
    <FIELD NAME="courseid" TYPE="int" LENGTH="10" NOTNULL="true"/>
    <FIELD NAME="enrolid" TYPE="int" LENGTH="10" NOTNULL="true"/>
    <FIELD NAME="referral" TYPE="char" LENGTH="255" NOTNULL="false"/>
    <FIELD NAME="timecreated" TYPE="int" LENGTH="10" NOTNULL="true"/>
    <KEY NAME="primary" TYPE="primary" FIELDS="id"/>
  </TABLE>
</XMLDB>

```

4. db/events.php

```
<?php
defined('MOODLE_INTERNAL') || die();

$observers = [
    [
        'eventname' => '\core\event\user_enrolment_created',
        'callback'  => 'local_referral_observer::user_enrolment_created',
    ],
];

```

5. classes/observer.php

```
<?php
namespace local_referral;

defined('MOODLE_INTERNAL') || die();

class observer {

    public static function user_enrolment_created(\core\event\user_enrolment_created $event) {
        global $DB;

        $referral = optional_param('ref', '', PARAM_ALPHANUMEXT);
        if (empty($referral)) {
            return; // No referral code present in URL
        }

        $record = new \stdClass();
        $record->userid = $event->relateduserid;
        $record->courseid = $event->courseid;
        $record->enrolid = $event->objectid;
        $record->referral = $referral;
        $record->timecreated = time();

        $DB->insert_record('local_referral', $record);
    }
}

```

6. lang/en/local_referral.php

```
<?php
$string['pluginname'] = 'Referral capture on self-enrolment';

```

Installation Steps

Place the referral folder in moodle_root/local/.

Visit Site administration → Notifications, and Moodle will install the plugin and create the table.

Test by visiting a course enrollment URL like: https://yourmoodle.com/course/view.php?id=10&ref=ABC123

Enroll via self-enrolment and verify that ABC123 is saved in the local_referral table.

Recap of What You Get

```
Feature	Description
Per-course referral tracking	Each self-enrollment event records the referral code from the URL.
Custom table	Stored in local_referral table tied to user, course, and enrollment instance.
Plugin-based	Non-invasive to core code—clean and maintainable customization.
Extensible	You can add admin settings, clean-up routines, reports, etc. later.
```


